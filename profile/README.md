## PassKee

[PassKee](https://passkee.org/) is a free, open-source, zero-knowledge web password and secrets manager built with .NET 11 and Blazor WebAssembly. Your browser encrypts your vault on your device before syncing, and the full source code is in [PassKee-org/Main](https://github.com/PassKee-org/Main).

### What is included

- Your browser runs all vault cryptography with BouncyCastle: Argon2id derives your 256-bit Master Key locally, login sends an HMAC-SHA256 auth hash (hashed again on the server with Argon2id), Curve25519 (X25519) ephemeral ECDH wraps 256-bit Vault Keys, and AES-256-GCM encrypts items, folders, tags, and files. Sessions lock automatically after 15 minutes of inactivity and wipe private and vault keys from memory.
- Signing in on a new device requires your Master Password and a generated Emergency Secret Key (`PK-XXXX-...`). PassKee has no remote password reset and cannot recover a locked vault if you lose either key without an active session.
- Vaults store eight item types: Login, Secure Note, Card, Password, File, Database, SSH Key, and Server.
- Private share links expire after 1 hour, 1 day, 7 days, or 30 days, with an optional one-time view limit. The browser strips file attachments, encrypts the item with a fresh AES-256-GCM key, and puts that key in the URL `#` fragment so the server never sees it.
- You can [import](https://passkee.org/features/import-from-keepass) and export KeePass `.kdbx` files, and [import passwords from Google Chrome `.csv`](https://passkee.org/features/import-from-chrome).
- PassKee is free, with no paid tiers, no ads, and no data selling.

### Current scope

PassKee runs in desktop and mobile browsers, with no native mobile apps or browser autofill extensions yet. Active share links expire when their timer runs out or after a single view, and you cannot revoke a link manually.

### Links and maintainer

Created and maintained by Yuriy ([@lampego](https://github.com/lampego)) under the Apache 2.0 license.

- Website: https://passkee.org/
- Security overview: https://passkee.org/security
- Pricing: https://passkee.org/pricing
- Help and FAQ: https://passkee.org/help
- Source code: https://github.com/PassKee-org/Main
- Contact and security: support@passkee.org
