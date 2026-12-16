---
title: "BERStudio Sign/Verify - RSA, ECDSA, EdDSA, SM2, ML-DSA Digital Signatures"
description: "Create and verify digital signatures with RSA (PKCS#1 v1.5, PSS), ECDSA, EdDSA, DSA, SM2, ML-DSA, and SLH-DSA keys in BERStudio."
---

# Sign / Verify

The **Signature / Verify** dialog creates or verifies a digital signature. Open it from **Cryptography > Sign/Verify**.

![BERStudio Signature/Verify dialog with input data, certificate and private key, hash, and signature](../images/sign_verify_dlg.png)

*Figure 1. Signature / Verify dialog.*

## What It Does

A **digital signature** proves who made the data and that it was not changed. The signer uses a **private key** to sign. Anyone with the matching **public key** (or certificate) can verify the signature.

BERStudio supports RSA (PKCS#1 v1.5 and PSS), ECDSA, EdDSA, DSA, SM2, and post-quantum ML-DSA and SLH-DSA keys.

## Controls

| Control | Description |
| --- | --- |
| Use CertMan / Use KeyPairMan key | Selects keys from Certificate Manage or KeyPair Manage. |
| Input Data / Input File | Sign text or a file. |
| Init / Update / Final / Reset | Process data in several steps. |
| Cert or PubKey | Certificate or public key for verification. |
| PrivateKey | Private key for signing. Select **Encrypted PrivateKey** and enter the **Password** if needed. |
| Find / V / D / T | Select a file, view it, decode it, or show its key type. |
| Hash | Hash algorithm. SM2 uses SM3. |
| RSA Signature schemes | **V15** (PKCS#1 v1.5) or **PSS**. |
| Sign / Verify | Operation mode. |
| SignDigest | Signs or verifies a digest you already calculated. |
| Signature | The signature, or the signature to verify. |
| Clear All Data / Close | Clears all fields or closes the dialog. |

## How to Sign

1. Enter the data or select a file.
2. Select a private key.
3. Select the **Hash** (and RSA scheme).
4. Select **Sign** and run the operation.

## How to Verify

1. Enter the same data.
2. Select the certificate or public key.
3. Paste the **Signature**.
4. Select **Verify** and run the operation.

## Example

**Sign and verify text with a key pair**

1. Create a key pair in [KeyPair Manage](KEY_PAIR_MAN_DLG_EN.md) if you do not have one.
2. Select **Cryptography > Sign/Verify**.
3. Enter String `document text` as input.
4. Select **Select each certificate and private key** and choose the **PrivateKey** file.
5. Select **SHA256** and **Sign**, then run it. The **Signature** appears.
6. Choose the public key or certificate in **Cert or PubKey**.
7. Select **Verify** and run it. A message shows that verification was successful.

## Tips and Troubleshooting

- Verify with exactly the same data, hash, and RSA scheme (V15 or PSS) used for signing.
- If the private key is encrypted, select **Encrypted PrivateKey** and enter the password.
- Select **T** to check the key type before you sign.
- Use **SignDigest** if you already have the hash value.

## Related Guides

- [KeyPair Manage](KEY_PAIR_MAN_DLG_EN.md)
- [Certificate Manage](CERT_MAN_DLG_EN.md)
- [PKCS7](PKCS7_DLG_EN.md)
- [Hash](GEN_HASH_DLG_EN.md)
