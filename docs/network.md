# Network architecture

Tav Messenger combines a browser application, a client cryptographic engine, a service worker and a relay backend. The client handles cryptographic identity and message envelope operations. The relay supports communication between clients.

Relay-assisted delivery is distinct from a fully decentralized peer-to-peer network. Encryption of message contents does not imply that routing metadata is hidden from infrastructure.

This document describes the high-level architecture. Deployment configuration, internal endpoints and proprietary implementation details are outside its scope.
