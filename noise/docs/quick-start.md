# Quick start

Create one `NoiseHandshake(INITIATOR, private_key)` and one responder with a
different private key. Pass `write_message` output to the peer's
`read_message`, then pass the response back. Both sides expose the same final
handshake hash.
