---
title: "BERStudio OCSP Response - View Certificate Status (Good, Revoked, Unknown)"
description: "View an OCSP response in BERStudio: CertID, certificate status, revocation time, and responder signer."
---

# OCSP Response

The **OCSP Response** window shows the content of an OCSP response. It opens from **View Response** in the [OCSP Client](OCSP_CLIENT_DLG_EN.md) or from [BER Check](BER_CHECK_DLG_EN.md).

![BERStudio OCSP Response window with the response CertID tree and detail value](../images/ocsp_rsp_dlg.png)

*Figure 1. OCSP Response window.*

## What It Does

An OCSP response says, for each certificate asked about, if it is **good**, **revoked**, or **unknown**. It also has the time of the answer (thisUpdate, nextUpdate) and the signature of the OCSP responder. This window shows these values as a tree.

## Controls

| Control | Description |
| --- | --- |
| Response CertID Tree | Response fields and each CertID with its status (good, revoked, unknown). |
| Detail Value | Value of the selected field. |
| View Signer | Shows the responder certificate. |
| Decode | Opens the response in the main window. |
| Close | Closes the window. |

## Example

**Read the status**

1. Send a request in the OCSP Client and select **View Response**.
2. Expand the CertID in **Response CertID Tree**.
3. Select the status field. **Detail Value** shows `good`, or `revoked` with the revocation time and reason.
4. Select **View Signer** to see which certificate signed the response.

## Tips and Troubleshooting

- `unknown` means the responder does not know the certificate. Check that you used the correct CA.

## Related Guides

- [OCSP Client](OCSP_CLIENT_DLG_EN.md)
- [BER Check](BER_CHECK_DLG_EN.md)
