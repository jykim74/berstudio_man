---
title: "BERStudio Private Key Information - RSA, ECC, DSA, EdDSA Key Viewer"
description: "View RSA, ECC, DSA, and raw (EdDSA, ML-KEM, ML-DSA) private and public key components, check and edit key pairs in BERStudio."
---

# Private Key Information

The **Private Key Information** dialog shows the components of a private or public key. Open it from **File > Open PrivateKey**, **File > Open PublicKey**, or from **V** buttons in other dialogs.

![BERStudio Private Key Information dialog on the RSA tab with modulus, exponents, and primes](../images/pri_key_info_dlg.png)

*Figure 1. Private Key Information dialog.*

## What It Does

A key file is a set of numbers in ASN.1 format. This dialog shows each number in Hex, so you can check the key size, the curve, or compare keys. For RSA, the modulus length shows the key size (for example 256 bytes = 2048 bits).

## Tabs

| Tab | Components |
| --- | --- |
| RSA | Modulus (N), PublicExponent (E), PrivateExponent (D), Prime1 (P), Prime2 (Q), Exponent1/2, Coefficient |
| ECC | Curve OID, PrivateKey, PubX, PubY |
| DSA | Prime (P), Subprime (Q), Generator (G), PrivateKey, PublicKey |
| Raw | Name, Param, Raw PrivateKey, Raw PublicKey |

## Controls

| Control | Description |
| --- | --- |
| KID | Key identifier. |
| Edit Mode | Allows editing of the key components. |
| Apply Change | Applies the edited values. |
| Check PublicKey / Check KeyPair | Validates the key. |
| D | Opens the key in the main window. |
| Export | Saves the key. See [Export](EXPORT_DLG_EN.md). |
| Close | Closes the dialog. |

## Example

**Check a private key**

1. Select **File > Open PrivateKey** and choose the file. Enter the password if it is encrypted.
2. Check the tab for the key type (RSA, ECC, DSA, or Raw).
3. Select **Check KeyPair** to confirm the key is valid.
4. Select **Export** to save it in another format.

## Tips and Troubleshooting

- Select **Edit Mode** and **Apply Change** only if you really need to change key values.
- Do not share screenshots of private key values.

## Related Guides

- [Make PrivateKey](MAKE_PRI_KEY_DLG_EN.md)
- [KeyPair Manage](KEY_PAIR_MAN_DLG_EN.md)
- [Export](EXPORT_DLG_EN.md)
