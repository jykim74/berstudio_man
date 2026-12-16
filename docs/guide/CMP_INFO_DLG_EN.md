---
title: "BERStudio CMP Message - View PKIMessage Header and Body"
description: "View the header, body, and details of a CMP PKIMessage with the BERStudio CMP Message window."
---

# CMP Message

The **CMP Message** window shows the content of a CMP PKIMessage. It opens from **V** in the [CMP Client](CMP_CLIENT_DLG_EN.md) or from [BER Check](BER_CHECK_DLG_EN.md).

![BERStudio CMP Message window with message information and command detail data](../images/cmp_info_dlg.png)

*Figure 1. CMP Message window.*

## What It Does

A CMP message (PKIMessage) has a **header** (sender, recipient, transaction ID, nonces) and a **body** (the request or response, such as `ir`, `ip`, `rr`, `genp`). This window shows these parts in a readable form, so you can debug CMP traffic.

## Controls

| Control | Description |
| --- | --- |
| CMP Message Information | Header and body fields of the message. |
| Command Detail Data | Value of the selected field. |
| Close | Closes the window. |

## Example

**Read a CMP response**

1. In the CMP Client, select **V** next to **Response**.
2. Select the body field in **CMP Message Information**.
3. **Command Detail Data** shows the status and, for a successful request, the issued certificate.

## Tips and Troubleshooting

- Check `PKIStatus` and `failInfo` when a request fails.

## Related Guides

- [CMP Client](CMP_CLIENT_DLG_EN.md)
- [BER Check](BER_CHECK_DLG_EN.md)
