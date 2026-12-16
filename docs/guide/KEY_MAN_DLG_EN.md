---
title: "BERStudio Key Manage - PBKDF2, HKDF, Scrypt, AES Key Wrap, KEM"
description: "Derive keys with PBKDF2, HKDF, Scrypt, or ANS X9.63, wrap keys with AES KW/KWP, and run RSA, ECDSA, or ML-KEM key encapsulation in BERStudio."
---

# Key Manage

The **Key Manager** dialog derives keys, wraps keys, and runs key encapsulation (KEM). Open it from **Cryptography > Key Manage**.

![BERStudio Key Manager dialog on the KeyDerive tab with PBKDF2 settings](../images/key_man_dlg.png)

*Figure 1. Key Manager dialog.*

## What It Does

This dialog has three key tools:

- **Key derivation (KDF)** makes a key from a password or a shared secret. The same input always gives the same key. PBKDF2 and Scrypt are made for passwords; HKDF and ANS X9.63 are made for secrets from key agreement.
- **Key wrap** encrypts one key with another key (the **KEK**, key-encryption key) so you can store or send it safely. AES KW (RFC 3394) and KWP (RFC 5649) are standard methods.
- **KEM** (key encapsulation) creates a random shared key and encrypts it with a public key. Only the matching private key can recover it. ML-KEM is a post-quantum KEM.

## Tabs

| Tab | Purpose |
| --- | --- |
| KeyDerive | Derives a key with **PBKDF2**, **HKDF**, **ANS.X963**, or **Scrypt**. |
| KeyWrap | Wraps or unwraps a key with AES **KW** or **KWP**. |
| KEM | Encapsulates or decapsulates a shared key with RSA, ECDSA, or ML-KEM keys. |

## Derive a Key

1. Open **KeyDerive** and select a method.
2. Enter the **Password** (or secret), **Salt**, and **Info** as needed.
3. Set the **Hash**, **Iteration Count** (PBKDF2), or **N**, **r**, **p** (Scrypt).
4. Enter the **Derived Key Len** and select **Derive Key**.

## Wrap or Unwrap a Key

1. Open **KeyWrap** and select the **Method** (KW or KWP).
2. Select **Wrap** or **Unwrap**.
3. Enter the **Source key** or **Wrapped Key**.
4. Enter the **KEK**, or select **Gen KEK** to create one.
5. Select **Run**.

!!! note
    KW needs a source key of at least 16 bytes. Use KWP for other lengths.

## Encapsulate or Decapsulate

1. Open **KEM**.
2. Select a key: select **Use CertMan**, or choose a certificate/public key and a private key file.
3. Select **Encapsulate** and **Run** to create a shared key and **Wrapped Key**.
4. To recover it, paste the **Wrapped Key**, select **Decapsulate**, and select **Run**.

## Example

**Derive a 32-byte key from a password with PBKDF2**

1. Open **KeyDerive** and select **PBKDF2**.
2. Enter `password` in **Password**.
3. Select **String** for **Salt** and enter `salt`.
4. Set **Iteration Count** to `10000` and **Hash** to `SHA256`.
5. Set **Derived Key Len** to `32` and select **Derive Key**.

**Wrap an AES key**

1. Open **KeyWrap**, select **KW** and **Wrap**.
2. Enter a 16-byte key in **Source key**, for example `00112233445566778899AABBCCDDEEFF`.
3. Select **Gen KEK** to create a KEK.
4. Select **Run**. The **Wrapped Key** is 8 bytes longer than the source key.

## Tips and Troubleshooting

- Use a random salt and a high iteration count for PBKDF2 to make password attacks slow.
- To unwrap, you need the same KEK and the same method (KW or KWP).
- For KEM, encapsulate with the public key and decapsulate with the matching private key. Both sides get the same shared key.

## Related Guides

- [Key List](KEY_LIST_DLG_EN.md)
- [Key Agreement](KEY_AGREE_DLG_EN.md)
- [Encrypt/Decrypt](ENC_DEC_DLG_EN.md)
