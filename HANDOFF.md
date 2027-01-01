# First DHCP task

Start with a deterministic fixture for the [initial boundary](DESIGN.md). No network access or privileged host operation is required for the fixture.

Pass 00 35 01 01 ff to the DHCPv4 option decoder in isolation. This fixture tests option framing only and makes no claim about a conforming full message. Expect Pad, DHCPDISCOVER and End. Truncate immediately after the option length. Reject it without reading beyond the input. A DHCPv6 relay message has a distinct envelope.

Write down the expected result and the first invalid input before implementing the operation. For each case record the input, expected and actual output or rejection, source revision and test command. Report [proof obligations](PROOFS.md) separately. Documentation CI does not run protocol tests.
