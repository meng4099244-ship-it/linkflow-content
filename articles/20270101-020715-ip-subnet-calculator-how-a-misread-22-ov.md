# IP Subnet Calculator: How a Misread /22 Overlapped Our Production Range (Python 3.11 & Node 22)

Last quarter I spent a Friday evening chasing a VPC route that should not have existed. A teammate had opened a ticket to carve out a staging subnet and wrote `10.20.30.17/22` in the request, assuming the prefix only narrowed the last octet and would cover `10.20.30.0` through `10.20.30.255`.

Close, but wrong by four /24 blocks.

The real network for that CIDR is `10.20.28.0/22`, with a broadcast address of `10.20.31.255`. Our production database subnet was `10.20.29.0/24`. The staging route swallowed it whole. We caught it in a pre-merge check rather than in production, and only because I had added an overlap assertion to the review script.

I have since stopped trusting mental CIDR math. Here is how I check it now, in three ways.

## Method 1: Python 3.11.1 `ipaddress`

The standard library does the bit twiddling, and its strict mode refuses to silently accept a sloppy CIDR.

```python
# check_cidr.py (Python 3.11.1)
import ipaddress

staging = ipaddress.ip_network("10.20.30.17/22", strict=False)
production = ipaddress.ip_network("10.20.29.0/24")

hosts = list(staging.hosts())
print("network   :", staging.network_address)
print("mask      :", staging.netmask)
print("broadcast :", staging.broadcast_address)
print("usable    :", staging.num_addresses - 2)
print("first/last:", hosts[0], hosts[-1])
print("overlaps prod:", staging.overlaps(production))
```

Run it with `python3 check_cidr.py`:

```text
network   : 10.20.28.0
mask      : 255.255.252.0
broadcast : 10.20.31.255
usable    : 1022
first/last: 10.20.28.1 10.20.31.254
overlaps prod: True
```

`strict=False` is the interesting part. It takes the host IP you were given, applies the /22 mask, and snaps back to `10.20.28.0`. The `overlaps()` method is what I now put in every CIDR review script; it compares ranges, not strings, so `10.20.28.0/22` and `10.20.29.0/24` cannot hide behind different notations. The [official Python `ipaddress` documentation](https://docs.python.org/3/library/ipaddress.html) spells out the strict flag and the `hosts()` iterator if you want the full contract.

## Method 2: Node.js 22.22.3, no packages

Sometimes I am inside a Node tooling repo and do not want a Python dependency just to check a prefix. IPv4 fits in 32 bits, so unsigned shifts are enough.

```js
// subnet.mjs (Node.js 22.22.3, ESM, zero dependencies)
const toInt = (ip) => {
  const parts = ip.split(".").map(Number);
  if (parts.length !== 4 || parts.some(n => !Number.isInteger(n) || n < 0 || n > 255)) {
    throw new Error(`Invalid IPv4 address: ${ip}`);
  }
  return parts.reduce((acc, n) => (acc << 8) | n, 0) >>> 0;
};
const toIp = (n) => [24, 16, 8, 0].map(s => (n >>> s) & 255).join(".");

export function subnet(cidr) {
  const [ip, prefixStr] = cidr.split("/");
  const prefix = Number(prefixStr);
  if (!Number.isInteger(prefix) || prefix < 0 || prefix > 32) {
    throw new Error(`Invalid prefix length: ${prefixStr}`);
  }
  const mask = prefix === 0 ? 0 : (0xffffffff << (32 - prefix)) >>> 0;
  const network = (toInt(ip) & mask) >>> 0;
  const broadcast = (network | (~mask >>> 0)) >>> 0;
  return {
    network: toIp(network),
    mask: toIp(mask),
    broadcast: toIp(broadcast),
    first: toIp((network + 1) >>> 0),
    last: toIp((broadcast - 1) >>> 0),
    usable: prefix >= 31 ? 0 : broadcast - network - 1
  };
}
console.log(subnet("10.20.30.17/22"));
```

```text
{
  network: '10.20.28.0',
  mask: '255.255.252.0',
  broadcast: '10.20.31.255',
  first: '10.20.28.1',
  last: '10.20.31.254',
  usable: 1022
}
```

Two details here come from real bugs. The `prefix === 0` branch exists because JavaScript masks shift counts to five bits: `0xffffffff << 32` is really `<< 0`, giving `-1` (`255.255.255.255`) instead of `0.0.0.0`. The `>>> 0` keeps masks with the top bit set unsigned, so `broadcast - network - 1` does not mix signed and unsigned values.

## Method 3: Paste the CIDR into a browser tool

For a one-off sanity check during a design review, I use [a free online IP subnet calculator](https://utilvy.com/en/tools/ip-subnet-calculator/). It takes an IPv4 address and a prefix from 0 to 32, then returns the subnet mask, network address, broadcast, usable host range, and wildcard mask.

That last field is handy when I am writing OSPF or ACL rules and keep flipping the mask bits by mistake. For `/22`, the wildcard is `0.0.3.255`. Because [this browser-based CIDR tool](https://utilvy.com/en/tools/ip-subnet-calculator/) does the arithmetic locally, I can paste internal RFC 1918 ranges without sending them to a server. It beats opening a terminal when the question is just "what does `172.16.140.9/21` cover?"

## Three traps I keep seeing

**1. Passing a host address with `strict=True`.** Python defaults to strict mode, so this is the error you get when you paste a network-looking CIDR whose host bits are not zero:

```text
ValueError: 10.20.30.0/22 has host bits set
```

Use `strict=False` to derive the network, or pass `10.20.28.0/22` once you know it.

**2. The usable-host formula breaks at the small end.** `2 ** (32 - prefix) - 2` works from /0 to /30. A `/30` has four addresses and two usable hosts, which is what you want for a point-to-point link in most setups. At `/31`, [RFC 3021](https://www.rfc-editor.org/rfc/rfc3021) allows both addresses to be used, and Python 3.11.1 agrees:

```text
>>> list(ipaddress.ip_network("10.20.30.0/31").hosts())
[IPv4Address('10.20.30.0'), IPv4Address('10.20.30.1')]
```

Yet `num_addresses - 2` gives `0` for `/31` and `-1` for `/32`. [The IPv4 subnet calculator](https://utilvy.com/en/tools/ip-subnet-calculator/) takes the conservative route and reports 0 usable hosts for both. Pick one convention and document it before a script feeds those numbers into an IP allocator.

**3. Adding 255 instead of inverting the mask.** For `10.20.30.17/22`, `10.20.30.17 & 255.255.252.0` is `10.20.28.0`, not `10.20.30.0`. If you then guess the broadcast as network + 255, you get `10.20.28.255` and cut the block four times too small. The broadcast is `network | (~mask)`: `10.20.31.255`.

## Quick reference

| CIDR | Mask | Network | Broadcast | Usable hosts |
| --- | --- | --- | --- | --- |
| `10.20.30.17/22` | `255.255.252.0` | `10.20.28.0` | `10.20.31.255` | 1022 |
| `10.20.30.0/24` | `255.255.255.0` | `10.20.30.0` | `10.20.30.255` | 254 |
| `10.20.30.0/30` | `255.255.255.252` | `10.20.30.0` | `10.20.30.3` | 2 |

The fix for our ticket was one line: change `10.20.30.17/22` to `10.20.30.0/24`. Check the network address before you check the host IP.

More free browser-based utilities at utilvy.com