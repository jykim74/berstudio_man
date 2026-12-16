---
title: "BERStudio SSL Check - TLS Server Certificate and Cipher Test"
description: "Connect to an HTTPS/TLS server, check its certificate chain, TLS version, and cipher, and test mutual TLS with BERStudio SSL Check."
---

# SSL Check

The **SSL Check** dialog connects to a TLS server and shows its certificates and connection details. Open it from **Service > SSL Check**.

![BERStudio SSL Check dialog with server options, URL, and the SSL tree and log](../images/ssl_check_dlg.png)

*Figure 1. SSL Check dialog.*

## What It Does

When you open an HTTPS site, the server sends its certificate chain and agrees on a TLS version and a cipher. **SSL Check** does the same connection and shows everything: the certificates, the TLS version, the cipher, and whether the chain is trusted. Use it to debug HTTPS problems or check a new server certificate.

## Controls

| Control | Description |
| --- | --- |
| URL | Server address, for example `https://www.google.com`. |
| Check | Connects and checks the server. |
| Server tab | Disables TLS versions (`NO_TLSv1_3`, `NO_TLSv1_2`, ...), **Verify Mode**, **Verify Depth**, **Check Host Name**, **Trust CA**, and **Fix Cipher**. |
| Use Mutual Auth / Mutual tab | Client certificate, private key, and client CA for mutual TLS. |
| View Trust List | Shows trusted CAs. |
| Tree tab | Certificate chain and connection information. |
| Log tab | Connection log. |
| Refresh / Clear URLs | Reconnects, or clears saved URLs. |
| Show Information | Shows the result panel. |
| Clear Result / Clear Log / Close | Clears results or closes the dialog. |

## How to Check a Server

1. Enter the **URL**.
2. Set the TLS options if needed.
3. Select **Check**.
4. Review the certificates in the **Tree** tab.

## Example

**Check a web server**

1. Select **Service > SSL Check**.
2. Enter `https://www.google.com` in **URL**.
3. Select **Check**.
4. Open the **Tree** tab. Expand the certificates to see the subject, issuer, and dates.
5. Open the **Log** tab to see the TLS version and cipher.

**Test that TLS 1.0 and 1.1 are disabled**

1. On the **Server** tab, select **NO_TLSv1_2** and **NO_TLSv1_3**.
2. Select **Check**. If the connection fails, the server does not allow old TLS versions.

## Tips and Troubleshooting

- If verification fails, add the server's root CA in **Trust CA** or check **View Trust List**.
- Select **Check Host Name** to make sure the certificate matches the host name.
- For mutual TLS, select **Use Mutual Auth** and set the client certificate and key on the **Mutual** tab.

## Related Guides

- [Certificate Information](CERT_INFO_DLG_EN.md)
- [Certificate Path Validation](CERT_PVD_DLG_EN.md)
- [Certificate Manage](CERT_MAN_DLG_EN.md)
