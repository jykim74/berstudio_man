---
title: "BERStudio Make PrivateKey - Build RSA, ECC, DSA, EdDSA Keys from Components"
description: "Generate key pairs or build RSA, ECC, DSA, and raw (EdDSA, ML-KEM, ML-DSA) private keys from their components, then check, decode, and export them in BERStudio."
---

# Make PrivateKey

The **Make Private Key** dialog creates a key pair or builds a key from its components. Open it from **Cryptography > Make PrivateKey**.

![BERStudio Make Private Key dialog on the RSA tab with modulus, exponents, and primes](../images/make_pri_key_dlg.png)

*Figure 1. Make Private Key dialog.*

## What It Does

A private key is made of numbers. For example, an RSA key has a modulus N, exponents E and D, and primes P and Q. This dialog lets you generate a key or **build a key from these numbers**, then save it in a standard format. It is useful when you get key values from a test vector or a hardware module.

## Tabs

| Tab | Components |
| --- | --- |
| RSA | Modulus (N), PublicExponent (E), PrivateExponent (D), Prime1 (P), Prime2 (Q), Exponent1/2, Coefficient |
| ECC | Curve OID, PrivateKey, PubX, PubY |
| DSA | Prime (P), Subprime (Q), Generator (G), PrivateKey, PublicKey |
| Raw | Name, Param, Raw PrivateKey, Raw PublicKey (EdDSA and PQC keys) |

## Controls

| Control | Description |
| --- | --- |
| Algorithm / Parameter / Exponent | Key type, size or curve, and RSA public exponent. |
| PublicKey only | Uses only the public key. |
| Make | Generates a new key pair. |
| Check PublicKey / Check KeyPair | Validates the key. |
| Decode | Opens the key in the main window. |
| Save to KeyPairMan | Saves the key pair to KeyPair Manage. |
| Export | Saves the key to a file. |
| Clear All / Close | Clears all fields or closes the dialog. |

## How to Use

1. Select the algorithm and parameter, then select **Make**. Or enter the key components in Hex.
2. Select **Check KeyPair**.
3. Select **Export** or **Save to KeyPairMan**.

## Example

**Build an ECC key from values**

1. Select **Cryptography > Make PrivateKey** and open the **ECC** tab.
2. Enter the **Curve OID** (for example `1.2.840.10045.3.1.7` for P-256).
3. Enter **PrivateKey**, **PubX**, and **PubY** in Hex.
4. Select **Check KeyPair** to confirm the values match.
5. Select **Export** to save it as a PEM file.

## Tips and Troubleshooting

- All key fields use Hex. The RSA exponent field uses decimal (usually `65537`).
- Select **PublicKey only** to make only a public key.
- Select **Save to KeyPairMan** to use the key in other dialogs.

## Related Guides

- [KeyPair Manage](KEY_PAIR_MAN_DLG_EN.md)
- [Private Key Information](PRI_KEY_INFO_DLG_EN.md)
- [Export](EXPORT_DLG_EN.md)
