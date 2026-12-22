# Proving a credential backup actually restores

**Status: restore-decrypt drill PASS (2026-12-14).**

## The problem

Stored credentials are encrypted with a key. A backup is only useful if it restores something that can still decrypt them - and that had never been tested.

## What I built

A restore-decrypt drill with a strict order:

1. Restore the designated backup into an **isolated scratch container with no network**.
2. Compare the restored key's SHA-256 against the approved key's (compare hashes, **never print the key**).
3. Start the restored n8n service and ask it to decrypt every credential.
4. Count how many decrypt, and check none is empty.
5. Remove all scratch material; production untouched.

## How it was tested

Executed for real against the 2026-12-13 nightly backup:

- Restored key hash **matched** the approved key hash (values never printed).
- The restored service **decrypted every stored credential, none empty**.
- Production was not touched, and all scratch material was removed.

## What it showed

The backup really can restore **working** credentials, not just files. That is the only proof that matters for a key backup, and now it is tested instead of assumed.

## Tools

Proxmox VE and LXC, n8n, zstd-compressed backups, SHA-256, isolated (network-none) container.

## Limits

It is a point-in-time drill on one backup. Re-running it periodically - and after any key change - is the discipline; a single pass is a snapshot.

## Skills shown

Disaster recovery, credential safety, virtualization and isolation, verification discipline.
