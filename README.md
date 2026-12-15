# tigr_noise

Noise Protocol Framework NN handshake core with X25519, ChaChaPoly and SHA256.

This release implements `Noise_NN_25519_ChaChaPoly_SHA256` as a sans-IO
two-message handshake. See [the documentation](noise/docs/README.md).

## Install

```sh
daomai install tigr_noise
```

## Import

```python
import noise
```

## Origin

mcginty/snow (MIT/Apache-2.0) and flynn/noise (MIT)

## Capabilities

- `NoiseHandshake`: two-message `Noise_NN_25519_ChaChaPoly_SHA256` state
  machine with caller-supplied ephemeral key, transcript hash and payloads.
- Explicit ordering, short-message and authentication failures.

Runtime: DaoMai/Tigr on Windows x64. Dependencies: `tigr_aead`, `tigr_hmac`,
`tigr_sha256` and `tigr_x25519`. It does not provide transport, key storage or
patterns other than NN.
