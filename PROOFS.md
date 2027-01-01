# Proposed DHCP properties

**Open.** No AnTT proof or runtime result is available.

## First obligation

Every returned option range lies inside the validated message. The relay decoder consumes a finite nesting budget on each recursive step.

Specify the valid inputs and error cases from the [design](DESIGN.md). Model the transition with explicit inputs and no hidden effects. Show a failing negative control by changing one premise or expected result. Keep the original statement and checker output alongside the exact source revision.

## Limits

Lease uniqueness, server authorization and network interoperability remain outside this obligation. A successful replay would be test evidence only. An AnTT result for a model would still require a correspondence argument for the implementation.
