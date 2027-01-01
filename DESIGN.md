# DHCP design

## First boundary

Start with the DHCPv4 fixed fields, magic cookie and options. Handle Pad and End separately from length-bearing options. Retain repeated options in wire order. Report unsupported overload explicitly. Design a separate DHCPv6 decoder with 16-bit option codes and lengths.

## Host interface

The host provides UDP packets and ingress metadata. Only host policy can permit relaying a decoded request.

Represent each input explicitly and return a result or a classified error. Keep clocks, sockets and writes to the operating system outside the Qedran core. A malformed input must leave the caller's last accepted state intact.

## Integration

Add DHCPv6 message and relay decoding with explicit byte and nesting budgets. Verify forwarding metadata for each family independently. Defer lease allocation, persistent storage and host configuration.

The current Qedran NOS static router has no dependency on this proposal. Record replay results and live interoperability separately before considering integration. See the [standards matrix](docs/RFC.md).
