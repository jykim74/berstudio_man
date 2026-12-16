---
title: "BERStudio KeyPair Manage - Generate, Import, Export Key Pairs and CSR"
description: "Generate, store, import, export, encrypt, and decrypt key pairs, and create CSRs with BERStudio KeyPair Manage."
---

# KeyPair Manage

The **KeyPair Manager** stores key pairs and runs key tasks such as CSR creation and private key encryption. Open it from **Service > KeyPair Manage**.

![BERStudio KeyPair Manager dialog on the List tab with stored key pairs and action buttons](../images/key_pair_man_dlg.png)

*Figure 1. KeyPair Manager dialog.*

## What It Does

A **key pair** is a private key and its public key. KeyPair Manage is a small key store. It saves each key pair in a folder (**KeyPair Path**) so you can reuse it in Sign/Verify, PubKey Encrypt/Decrypt, PKCS7, and other dialogs. It also creates **CSRs** (certificate signing requests), which you send to a CA to get a certificate.

## List Tab

Shows key pairs saved in **KeyPair Path**.

| Button | Description |
| --- | --- |
| Gen KeyPair | Creates a new key pair. |
| Import / Export | Adds a key pair from files or saves the selected one. |
| Rename / Delete | Renames or deletes the selected key pair. |
| View PriKey / View PubKey | Shows key details. |
| Decode PriKey / Decode PubKey | Opens the key in the main window. |
| Make CSR | Creates a CSR with the selected key pair. |
| Run Sign / Run Verify | Opens Sign/Verify with this key pair. |
| Run Encrypt / Run Decrypt | Opens PubKey Encrypt/Decrypt with this key pair. |

## Tools Tab

| Control | Description |
| --- | --- |
| Private Key / Public Key | Key files. **Find**, **V**, **D**, **T** select, view, decode, or show the type. |
| Check KeyPair | Checks that the keys match. |
| Save to List | Saves the keys to the list. |
| Make CSR | Creates a CSR from the keys. |
| Enc PriKey / PriKey Info / Password | Encrypts or decrypts the private key (PKCS#8). |
| Encrypt PrivateKey / Decrypt PrivateKey | Runs the encryption or decryption. |
| Save as DER | Saves in DER instead of PEM. |

## How to Make a CSR

1. On the **List** tab, select **Gen KeyPair** to create a key pair.
2. Select the key pair and **Make CSR**.
3. Enter the subject DN and save the CSR.

!!! warning
    "Store private keys unencrypted" is for testing only.

## Example

**Create an RSA key pair and a CSR**

1. Select **Service > KeyPair Manage**.
2. Select **Gen KeyPair**. Choose **RSA** and **2048**, enter a name, and confirm.
3. Select the new key pair in the list.
4. Select **Make CSR**. Enter the subject, for example `CN=www.example.com,O=Example,C=KR`.
5. Save the CSR and send it to your CA.

**Encrypt a private key file with a password**

1. Open the **Tools** tab.
2. Select the private key in **Private Key**.
3. Enter a **Password** and select **Encrypt PrivateKey**.
4. The encrypted PKCS#8 key appears in **Enc PriKey**. Save it with **D** or Export.

## Tips and Troubleshooting

- Back up the KeyPair Path folder. If you lose a private key, you cannot recover it.
- Select **Check KeyPair** to make sure a private key and public key belong together.
- Use **Import** to add keys you made with other tools.

## Related Guides

- [Certificate Manage](CERT_MAN_DLG_EN.md)
- [Make PrivateKey](MAKE_PRI_KEY_DLG_EN.md)
- [Export](EXPORT_DLG_EN.md)
- [Sign/Verify](SIGN_VERIFY_DLG_EN.md)
