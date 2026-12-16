---
title: "BERStudio Settings - Font, Hash, Language, and Certificate Path"
description: "Configure BERStudio options: display, font, default hash, PKCS8/PKCS12 encryption, language, OID file, and certificate path."
---

# Settings

The **Settings** dialog changes BERStudio options. Open it from **Help > Settings**.

![BERStudio Settings dialog on the Basic tab](../images/settings_dlg.png)

*Figure 1. Settings dialog.*

## What It Does

Settings change how BERStudio looks and works. Most settings take effect when you select **OK**. Some (for example the language and the Log tab) need a restart.

## Basic Tab

| Option | Description |
| --- | --- |
| Show only BER/TTLV selection area | Shows only the selected node data in the data view, not the whole file. |
| Check for updates automatically | Checks for new versions at start. |
| Use log tab at startup | Shows the Log tab (restart required). |
| Font Family | Font of the data views. |
| Default Hash | Default hash algorithm. |
| Use CertMan initial check | Selects **Use CertMan** by default. |
| Expand OCTET STRING and BIT STRING automatically | Decodes encoded data inside these types. |
| PKCS8 PKCS12 encryption method | Cipher used to encrypt keys and PFX files. |

## Advanced Tab

| Option | Description |
| --- | --- |
| OID Config File | Your own OID definition file. |
| File Read Size | Size read at one time when processing files. |
| Certificate Path | Folder for Certificate Manage and KeyPair Manage. |
| Language | UI language (restart required). |
| Allow changing the original key pair | Allows editing of stored key pairs. |
| Use fixed hex and bit value area | Fixed width of the value area. |
| Automatic online import when creating CA and CRL paths | Downloads CA certificates and CRLs from AIA/CDP. |

Select **Restore defaults** to reset all options, then **OK**.

## Example

**Change the language**

1. Select **Help > Settings** and open **Advanced**.
2. Select the language.
3. Select **OK** and restart BERStudio.

**Decode data inside OCTET STRING automatically**

1. On **Basic**, select **Expand OCTET STRING and BIT STRING automatically**.
2. Select **OK**. Certificate extensions now show their inner structure.

## Tips and Troubleshooting

- Some options need a license and are grayed out without one.
- Select **Restore defaults** if something looks wrong after a change.

## Related Guides

- [Main Window](MAINWINDOW_EN.md)
- [License Information](LCN_INFO_DLG_EN.md)
- [Certificate Manage](CERT_MAN_DLG_EN.md)
