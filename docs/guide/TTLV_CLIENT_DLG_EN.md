---
title: "BERStudio TTLV Client - Send KMIP Requests to a Key Server"
description: "Send KMIP TTLV requests to a KMIP key management server over TLS and view the response with the BERStudio TTLV Client."
---

# TTLV Client

The **TTLV Client** sends KMIP requests to a key management server over TLS. Open it from **KMIP > TTLV Client**.

![BERStudio TTLV Client dialog with KMIP URL, CA cert, client cert and key, request, and response](../images/ttlv_client_dlg.png)

*Figure 1. TTLV Client dialog.*

## What It Does

KMIP servers usually listen on TCP port **5696** and use **TLS with client certificates**. The TTLV Client opens this connection, sends a KMIP request, and shows the response. Use it to test a key management server or an HSM.

## Controls

| Control | Description |
| --- | --- |
| KMIP URL | Server address and port. |
| CA cert | Server CA certificate. |
| Client cert / Client priKey | Client certificate and key for TLS. Select **Enc PriKey** and enter the **Password** if needed. |
| Request | KMIP request in Hex. |
| TTLV Encoder | Opens the [TTLV Encoder](TTLV_ENCODER_DLG_EN.md) to build a request. |
| Read Main | Uses the TTLV data from the main window. |
| Auto send | Sends the request right after encoding. |
| Send | Sends the request. |
| Response | Server response. **D** decodes it. |
| Clear All / Close | Clears all fields or closes the dialog. |

## How to Send a Request

1. Enter the **KMIP URL**.
2. Select the **CA cert**, **Client cert**, and **Client priKey**.
3. Select **TTLV Encoder** to build the request.
4. Select **Send** and check the **Response**.

## Example

**Send a request to a KMIP server**

1. Select **KMIP > TTLV Client**.
2. Enter the server in **KMIP URL**, for example `kmip.example.com:5696`.
3. Select the server **CA cert**, your **Client cert**, and **Client priKey**.
4. Select **TTLV Encoder**, build a request (for example **Create**), and select **OK**.
5. Select **Send**.
6. Select **D** on **Response** to see the result in the tree.

## Tips and Troubleshooting

- If the TLS connection fails, check the CA certificate and that the client certificate is accepted by the server.
- Select **Read Main** to send the TTLV message that is open in the main window.
- Check `ResultStatus` in the response. `Success` means the operation worked.

## Related Guides

- [TTLV Encoder](TTLV_ENCODER_DLG_EN.md)
- [TTLV View](TTLV_MAINWINDOW_EN.md)
- [SSL Check](SSL_CHECK_DLG_EN.md)
