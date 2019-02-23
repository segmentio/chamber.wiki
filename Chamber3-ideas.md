# Refactor lib
- Store.* doesn't really match the usage of the underlying APIs and we end up having to do a lot of contortions to make them fit. One method for speed/low detail/batch and and another for slow/high detail.
- The distinction between Secret and RawSecret is too subtle and feels like a leaky abstraction.
- SSM v1 (aka no paths) and SSM v2 should be 2 separate stores, or maybe SSM v1 should just be ripped out entirely.
- Smaller API (expose fewer things) so we don't have to do the expand-and-deprecate dance so often

# Better guarantees
- Support case sensitivity?