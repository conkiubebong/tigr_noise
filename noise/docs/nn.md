# NN handshake

The implemented pattern is `-> e; <- e, ee`. The first payload is plaintext
under Noise's empty cipher state. The response payload is encrypted after the
ephemeral X25519 DH and HKDF split. Messages must be delivered in order.
