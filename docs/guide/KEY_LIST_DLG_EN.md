---
title: "BERStudio Key List - Manage Symmetric Keys"
description: "Add, view, and delete symmetric keys, and use them for MAC or encryption with the BERStudio Key List."
---

# Key List

The **Key List** stores symmetric keys. Encrypt/Decrypt, MAC, and OTP can use these keys. Open it from **Service > Key List**.

![BERStudio Key List dialog with the symmetric key list](../images/key_list_dlg.png)

*Figure 1. Key List dialog.*

## What It Does

Symmetric keys (for AES, ARIA, HMAC, and so on) are just random bytes, and they are hard to remember. The **Key List** saves them with a name, so you can pick them later in Encrypt/Decrypt, MAC, and OTP instead of typing them.

## Controls

| Control | Description |
| --- | --- |
| Save Path | Folder where keys are saved. |
| Key list | Saved symmetric keys. |
| Add Key | Adds a key. |
| View Key | Shows the selected key. |
| Delete Key | Deletes the selected key. |
| Gen MAC | Opens Message Authentication Code with the key. |
| Encrypt/Decrypt | Opens Encrypt/Decrypt with the key. |
| OK / Close | Selects the key or closes the dialog. |

!!! tip
    If you leave the key field empty in Encrypt/Decrypt, MAC, or OTP, the Key List opens so you can select a key.

## Example

**Save an AES key and use it**

1. Select **Service > Key List**.
2. Select **Add Key**. Enter a name and a 16-byte or 32-byte key, or generate one.
3. Select the key and select **Encrypt/Decrypt**. The dialog opens with this key.

## Tips and Troubleshooting

- The keys are stored in **Save Path**. Protect this folder.
- Select **View Key** to check the key value.

## Related Guides

- [Encrypt/Decrypt](ENC_DEC_DLG_EN.md)
- [Message Authentication Code](GEN_MAC_DLG_EN.md)
- [OTP Generator](GEN_OTP_DLG_EN.md)
