# ODSP Node

The proposed software run by an independent ODSP delivery operator. A node is expected to advertise its service capabilities and make eligible media available to clients under the rules defined by the protocol.

## Intended responsibilities

- Serve authorized media segments and related resources.
- Report capabilities, availability, and pricing through the discovery layer.
- Support integrity checks and delivery records required by the protocol.
- Provide operational configuration, health signals, and safe failure behavior.

Discovery and coordination services belong in `odsp-relay`; media ingestion belongs in `odsp-origin`; settlement belongs in `odsp-payments`. These boundaries are proposed ecosystem responsibilities, not implemented features. This directory currently has no node code or deployment instructions.
