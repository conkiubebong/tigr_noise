# Module map

## Scope

The first release implements the Noise NN handshake with protocol hash,
MixHash, HKDF, X25519 `ee`, ChaChaPoly encryption and explicit message-order
state. Other Noise patterns are intentionally not claimed yet.

## Upstream references

- `mcginty/snow`, MIT/Apache-2.0: Noise state-machine and cipher-state model.
- `flynn/noise`, MIT: Go interoperability behavior and vector layout.
- Noise Protocol Framework revision 34 is normative.
