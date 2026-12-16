---
title: "BERStudio Key Agreement - Diffie-Hellman (DH) and ECDH Shared Secret"
description: "Generate DH parameters and key pairs, and compute DH or ECDH shared secrets with the BERStudio Key Agreement dialog."
---

# Key Agreement

The **Key Agreement** dialog calculates a shared secret with DH or ECDH. Open it from **Cryptography > Key Agreement**.

![BERStudio Key Agreement dialog with DH parameters and A/B key pairs](../images/key_agree_dlg.png)

*Figure 1. Key Agreement dialog.*

## What It Does

**Key agreement** lets two parties (A and B) create the same secret key over an open network without sending the key. Each party has a private key and a public key. A combines its private key with B's public key, and B combines its private key with A's public key. Both get the same **secret key**.

- **DH**: classic Diffie-Hellman with a prime `p` and a generator `g`.
- **ECDH**: the elliptic curve version. It uses shorter keys.

## Controls

| Control | Description |
| --- | --- |
| DH tab | **p value**, **g value**, and **Parameter Len**. **GenParam** creates parameters. **Import**/**Export** loads or saves them. |
| ECDH tab | Curve selection and key tools: **GenPubKey**, **CheckPubKey**, **CheckKeyPair**, **FindPriKey**, **GetFromCertMan**, **GetFromKeyPair**. |
| A / B PrivateKey, PublicKey | Keys of both parties. **GenPriKey** and **GenKeyPair** create them. |
| Edit Mode | Allows editing all key fields. |
| A Calculate / B Calculate | Calculates the secret as party A or B. |
| Run | Runs the calculation. |
| Display shared key Y value | Also shows the Y coordinate (ECDH). |
| Secret Key | Shared secret in Hex. |
| Clear All Data / Close | Clears all fields or closes the dialog. |

## How to Calculate

1. Select **DH** or **ECDH**.
2. Set the parameters or curve.
3. Generate or enter the key pairs for A and B.
4. Select **A Calculate** or **B Calculate** and **Run**.

A and B get the same **Secret Key** when they use the same parameters.

## Example

**Run ECDH between A and B**

1. Select **Cryptography > Key Agreement** and open the **ECDH** tab.
2. Select a curve, for example `prime256v1`.
3. Select **GenKeyPair** for A and for B.
4. Select **A Calculate** and **Run**. Note the **Secret Key**.
5. Select **B Calculate** and **Run**. The **Secret Key** is the same.

## Tips and Troubleshooting

- A and B must use the same DH parameters or the same curve.
- Use **CheckPubKey** to check a public key from the other party.
- The secret is usually passed to a KDF (see [Key Manage](KEY_MAN_DLG_EN.md)) to make an encryption key.

## Related Guides

- [Key Manage](KEY_MAN_DLG_EN.md)
- [KeyPair Manage](KEY_PAIR_MAN_DLG_EN.md)
