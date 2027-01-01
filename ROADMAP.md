# DHCP roadmap

## 0.1.0 target

- [ ] Define inputs, outputs and rejection rules in the [design](DESIGN.md).
- [ ] Implement the first bounded operation and the [acceptance case](HANDOFF.md) in an isolated test harness.
- [ ] Compare accepted results and rejection classes with an independent reference on identical inputs.
- [ ] Check the [first obligation](PROOFS.md) in AnTT. Record assumptions, a failing control and exact revisions.

## Later milestones

Add DHCPv6 message and relay decoding with explicit byte and nesting budgets. Verify forwarding metadata for each family independently. Defer lease allocation, persistent storage and host configuration.

- [ ] Validate traces before proposing a NOS integration.
- [ ] Publish a compatibility matrix and any gaps. Require separate review for release.
