<!-- SPDX-License-Identifier: MIT OR Apache-2.0 -->
<!-- Copyright (c) 2026 TPT Solutions -->

# Firmware update for the edge device

Status: **design, provisional.** The schema is in `proto/tpt_hands.proto`
(`FirmwareImage`, and `ToolCommand.firmware`). The device side is not written.

This document is written for the tpt-hands maintainers. The signing side is in
tabba (`tpt-tabba-integration`, `hands.rs`); the signed-image format is the same
on both sides.

## Transport

A firmware image travels as the `firmware` variant of `ToolCommand`. The device
replies with a `CommandAck` that has the same `command_id`. `accepted = false`
and `reason` say why a refusal happened, for example `"digest mismatch"`.

It is only sent after the power handshake (`HandshakeHello`, `HandshakeChallenge`,
`HandshakeResponse`) succeeds. The update is not a separate, unauthenticated
channel.

No `rpc` is used. The compatibility checker (`docs/PROTO_COMPATIBILITY.md`)
does not read `service` or `rpc`, and the existing command path already carries
acknowledgements.

## Device checks, in order

A check that fails stops the update. Nothing is written to flash before check 5.

1. The handshake is complete for this session.
2. `target_device` names this device.
3. `version` is greater than the installed version. A lower version is a rollback and is refused.
4. `sha256(body)` equals `sha256_digest`.
5. `ed25519_signature` verifies over `"tpt-tabba/firmware/v1" || sha256_digest`,
   using a firmware public key provisioned into the bootloader. **This is not the
   token key.**
6. `capability_token` verifies against the tabba trust bundle, is unexpired, and
   is not on the revocation list. Its action must be `firmware:<digest>`.
   This needs the sibling verifier from tabba's D6 work. Until that exists, checks
   1 to 5 still prove that tabba signed this exact image.

## Writing and recovery

- Two slots (A and B). Write to the inactive slot, then repeat checks 4 and 5 on the bytes as written.
- Mark the new slot bootable only after both checks pass.
- The old slot stays bootable until the new image has booted and reported healthy. A failed boot or health check switches back, and the ack says so.
- A power loss during a write leaves the old slot active. The device must never be left with no bootable image.

## Keys

- The firmware key is provisioned at manufacture and is separate from the tabba token root key, so a leak of one cannot forge the other.
- The bootloader holds a set of firmware public keys. Rotation needs a signed key-set update, signed by a currently trusted key. Not designed yet.

## Acceptance tests

- A correctly signed image in the right slot is accepted.
- A body changed by one byte is refused at check 4.
- A valid signature over a different digest is refused at check 5.
- A signature from another key is refused at check 5.
- A lower `version` is refused at check 3.
- An image for another `target_device` is refused at check 2.
- A power cut during the write leaves the previous image bootable.
- A tabba-produced image passes checks 4 and 5 on the device verifier. This is the cross-language test: the device code runs on bytes that tabba's `FirmwareSigner` produced.

## Open questions

1. Does the target hardware have a bootloader with A/B slots, or must one be built first?
2. Where is the firmware public key provisioned, and who holds the private key at build time?
3. Does the handshake bind the session to a device identity that `target_device` can be checked against?
4. `version` is a monotonic integer here. Is that enough, or is a semantic version needed?
