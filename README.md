# oculus-link

Code shared by oculus-family and oculus-pairing, as a shared library, `dependency('oculus-link-1')` (namespace `OculusLink`): Ed25519 signing and the replay guard, sealed envelopes and mailbox, `tailscale` status/whois, the HTTP client, and small helpers. Extracted from oculus-family/src; Family is unchanged in behaviour.

`meson test` runs its unit tests.
