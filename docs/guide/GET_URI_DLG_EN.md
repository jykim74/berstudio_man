---
title: "BERStudio Get BER from URI - Download Certificates and CRLs via HTTP or LDAP"
description: "Download certificates and CRLs from an HTTP, HTTPS, or LDAP address and decode them in BERStudio."
---

# Get BER from URI

The **Get BER from URI** dialog downloads BER data from an HTTP(S) or LDAP address and decodes it in the main window. Open it from **Tool > Get BER from URI**.

![BERStudio Get BER from URI dialog with URI address, LDAP host information, and LDAP search condition](../images/get_uri_dlg.png)

*Figure 1. Get BER from URI dialog.*

## What It Does

Certificates point to other resources by URL. The **AIA** extension gives the URL of the issuer CA certificate, and the **CRL Distribution Points** extension gives the URL of the CRL. These URLs use HTTP or LDAP. **Get BER from URI** downloads the data from such a URL and decodes it.

## Controls

| Control | Description |
| --- | --- |
| URI Address | `http://`, `https://`, or `ldap://` address. Recent addresses are saved. |
| Clear Used URI | Deletes the saved address list. |
| Use LDAP Host Information | Enter LDAP settings separately instead of a URI. |
| Host / Port / DN | LDAP server and entry DN. |
| Type / Scope / Filter | LDAP attribute (for example, `caCertificate` or `certificateRevocationList`), scope, and filter. Default filter: `(objectClass=*)`. |
| Get | Downloads and decodes the data. |
| Close | Closes the dialog. |

## How to Download

**HTTP or HTTPS**

1. Enter an address, for example `http://i.pki.goog/we2.crt`.
2. Select **Get**.

**LDAP**

1. Enter an `ldap://` URI, or select **Use LDAP Host Information** and enter **Host**, **Port**, and **DN**.
2. Select the **Type** and **Filter**.
3. Select **Get**.

## Example

**Download a CA certificate**

1. Select **Tool > Get BER from URI**.
2. Enter `http://i.pki.goog/we2.crt` in **URI Address**.
3. Select **Get**. The certificate opens in the main window.

**Download a CRL from LDAP**

1. Select **Use LDAP Host Information**.
2. Enter the **Host**, **Port** (usually 389), and the **DN** of the CA entry.
3. Select `certificateRevocationList` as **Type**.
4. Select **Get**.

## Tips and Troubleshooting

- Copy the URL from the AIA or CRL Distribution Points field in Certificate Information.
- If the download fails, check your network, proxy, and firewall.
- For LDAP, the DN must be exact. Check spaces and commas.

## Related Guides

- [Certificate Information](CERT_INFO_DLG_EN.md)
- [CRL Information](CRL_INFO_DLG_EN.md)
- [Certificate Path Validation](CERT_PVD_DLG_EN.md)
