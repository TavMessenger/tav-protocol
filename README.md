<div align="center">
  <img src="https://tavmessenger.net/assets/logo.svg" alt="Tav Messenger official logo" width="120" />
</div>

# Tav Protocol

**Cryptographic identity. Private communication.**

Official public technical documentation for the Tav Messenger communication architecture.

[Website](https://tavmessenger.net) · [Launch Tav Messenger](https://app.tavmessenger.net) · [GitHub profile](https://github.com/TavMessenger)

## Architecture

Tav Messenger uses cryptographic identities and public-key-derived addresses for communication without mandatory phone numbers or email addresses.

| Layer | Technology |
| --- | --- |
| Identity | Ed25519 and X25519 |
| Addressing | BLAKE2b, SHA-256 and Base32 |
| Key derivation | HKDF-SHA-256 |
| Message encryption | AES-256-GCM |
| Message authentication | Ed25519 signatures |

## Documentation

- [Identity architecture](docs/identity.md)
- [Encrypted communication](docs/communication.md)
- [Network architecture](docs/network.md)
- [Security and scope](SECURITY.md)
- [Documentation roadmap](ROADMAP.md)

These documents describe the v5.0.10 architecture at a public overview level. They are not a complete interoperability specification or independent security certification.

The application implementation is maintained privately. Publication of this documentation does not grant a license to proprietary application source code.

## Official releases

Visit the [Tav Messenger Release Center](https://github.com/TavMessenger/tav-releases) for version history, installation guidance and approved download information.
