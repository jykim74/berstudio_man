---
title: "BERStudio OTP Generator - TOTP One-Time Password"
description: "Generate a time-based one-time password (TOTP) from a secret key, time, hash, interval, and length with BERStudio."
---

# OTP Generator

The **OTP Generator** creates a time-based one-time password (TOTP). Open it from **Cryptography > OTP Generator**.

![BERStudio OTP Generator dialog with date and time, hash, interval, length, key, T value, and OTP](../images/gen_otp_dlg.png)

*Figure 1. OTP Generator dialog.*

## What It Does

A **TOTP** (Time-based One-Time Password, RFC 6238) is the 6-digit code shown by authenticator apps. It is calculated from a shared secret key and the current time. The time is divided into steps (usually 30 seconds), so the code changes every step. This tool makes the same code, which helps you test an OTP server or an app.

## Controls

| Control | Description |
| --- | --- |
| Date and Time / Set now | Time for the OTP. **Epoch** shows it in seconds. |
| Hash | Hash algorithm (for example, SHA1). |
| Interval | Time step in seconds (usually 30). |
| Length | Number of OTP digits. |
| Key properties | Shared secret key. Leave empty to select from **Key List**. |
| T value | Time step counter. |
| OTP | The generated code. |
| Gen OTP | Generates the OTP. |
| Clear All Data / Close | Clears the key and result, or closes the dialog. |

## How to Generate

1. Select **Set now** or set the time.
2. Select the **Hash**, **Interval**, and **Length**.
3. Enter the key.
4. Select **Gen OTP**.

## Example

**Make a 6-digit TOTP**

1. Select **Cryptography > OTP Generator**.
2. Select **Set now**.
3. Select **SHA1**, **Interval** `30`, and **Length** `6`.
4. Enter the shared key in **Key properties**.
5. Select **Gen OTP**. Compare the **OTP** with the authenticator app.

## Tips and Troubleshooting

- If the code does not match, check the clock, the key format, the hash, and the interval.
- Authenticator apps usually show the key in Base32. Convert it to Hex first.
- **T value** is the time step number: Epoch ÷ Interval.

## Related Guides

- [Key List](KEY_LIST_DLG_EN.md)
- [Message Authentication Code](GEN_MAC_DLG_EN.md)
