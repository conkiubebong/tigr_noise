# Module map

## Capabilities

| Capability | Public API | Verified target |
| --- | --- | --- |
| Noise NN handshake | `NoiseHandshake`, `INITIATOR`, `RESPONDER` | windows-x64 |
| Transcript and payload encryption | `handshake_hash`, `write_message`, `read_message` | windows-x64 |

Public import: `noise`; install with `daomai install tigr_noise`. Direct
dependencies: `tigr_aead`, `tigr_hmac`, `tigr_sha256`, `tigr_x25519`.

## Scope

The first release implements the Noise NN handshake with protocol hash,
MixHash, HKDF, X25519 `ee`, ChaChaPoly encryption and explicit message-order
state. Other Noise patterns are intentionally not claimed yet.

## Upstream references

- `mcginty/snow`, MIT/Apache-2.0: Noise state-machine and cipher-state model.
- `flynn/noise`, BSD-3-Clause: Go interoperability behavior and vector layout.
- Noise Protocol Framework revision 34 is normative.
