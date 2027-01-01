<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/qedran-dark.svg">
  <img src="assets/qedran-light.svg" width="360" alt="QEDRAN — Quod Erat Demonstrandum.">
</picture>

# DHCPv4 and DHCPv6 packet codecs and relay behavior

One library can expose two distinct decoders without treating the IPv6 wire format as an extension of the IPv4 header.

**Planning stage.** This repository describes a proposed library for [Qedran](https://github.com/glebvmx/rattler). It has no executable, checked protocol proofs or release.

[Design](DESIGN.md) · [Roadmap](ROADMAP.md) · [Proof goals](PROOFS.md) · [RFC scope](docs/RFC.md) · [Next task](HANDOFF.md)

## First acceptance case

Pass 00 35 01 01 ff to the DHCPv4 option decoder in isolation. This fixture tests option framing only and makes no claim about a conforming full message. Expect Pad, DHCPDISCOVER and End. Truncate immediately after the option length. Reject it without reading beyond the input. A DHCPv6 relay message has a distinct envelope.

## Qedran

**Designed for AI. Verified by mathematics.**

AnTT checks individual properties against explicit models and assumptions. The language's positioning makes no claim of full compiler correctness or verification of this design.

[Apache-2.0](LICENSE) · [Brand guide](https://github.com/glebvmx/rattler/blob/main/BRAND.md)
