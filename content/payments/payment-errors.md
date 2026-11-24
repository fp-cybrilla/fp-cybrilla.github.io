---
title: Payment failure codes
---

### Payment failure codes and their meaning
The following are the failure codes and corresponding failure reasons that you may encounter in the callback response or within the payment object when a payment or mandate registration fails. The `failure code` can be used for programmatic actions upon payment failure or for creating custom failure messages displayed to investors. The `failure reason` can be directly shown to investors while the `explanation` is provided for your understanding.

Every failure reason follows the same pattern: what happened, then what the investor can do. Reasons use the word "transaction" so they read correctly for one-time payments, SIP debits and mandate registration alike.

> **Updated November 2026.** Seven new failure codes were added (marked **New**), all failure reasons were reworded, and several gateway errors now map to a more specific code. For example, a wrong UPI PIN now returns `invalid_upi_pin` (earlier `investor_bank_declined`), a blocked or frozen account now returns `invalid_bank_account` (earlier `investor_bank_declined`), and a failed pre-debit notification now returns `pre_debit_notification_failed` (earlier `others`). If your integration branches on `others` or `investor_bank_declined`, please review it. Treat any code you don't recognise, or an empty `failure_code`, like `payment_failed`.

Please be aware that this list is not exhaustive, and we will continue to update it as more codes are added in the future.

#### Mandate and SIP debit

| Failure Code | Failure reason | Explanation |
| --- | --- | --- |
|`inactive_mandate`| Your mandate is no longer active. Please set up a new mandate and retry. | The debit was attempted on a mandate that is revoked, expired, cancelled or not found at the bank or NPCI. A new mandate is needed. Applies to UPI Autopay and eNACH debits. |
|`mandate_cancelled`| Mandate Cancelled | The debit was attempted on a mandate that has been cancelled. A new mandate is needed. |
|`mandate_account_changed` **New**| The bank account or mobile number linked to your mandate has changed. Please set up a new mandate and retry. | The investor changed the bank account or the mobile number registered with the bank after setting up the UPI Autopay mandate. The mandate can no longer be used. |
|`mandate_paused` **New**| Your mandate is paused. Please resume it in your UPI or bank app and retry. | The investor has paused the UPI Autopay mandate from their UPI app or bank. Debits fail until the investor resumes it. |
|`pre_debit_notification_failed` **New**| Debit was not attempted as your bank could not send the pre-debit notification. Please retry after some time. | NPCI requires the investor to be notified before a UPI Autopay debit. The bank or UPI app could not send this notification, so the debit was not attempted. |
|`duplicate_debit_request` **New**| A debit for this instalment was already requested from your bank. Please check your bank statement before retrying. | A debit request for this instalment already exists at the payment gateway. The earlier request may still go through, so check before creating another payment. |
|`auth_in_progress`| A mandate registration with the same details is already in progress. Please retry after 15 minutes. | Previous mandate authorisation is already in progress and the bank or the payment gateway has restricted duplicate authorisation requests. Please wait for at least 15 minutes before retrying the mandate authorisation. |

#### Balance and limits

| Failure Code | Failure reason | Explanation |
| --- | --- | --- |
|`insufficient_funds`| Insufficient balance in your bank account. Please add funds and retry. | The investor's bank account did not have enough balance at the time of the debit. |
|`amount_limit_exceeded` **New**| Amount is above the per-transaction limit set by your bank. Please retry with a lower amount or use another payment method. | The amount is above the per-transaction limit the investor's bank allows for UPI or UPI Autopay. |
|`limit_exceeded`| Transaction limit exceeded. Please retry after the limit resets or use another account. | A transaction count or amount limit set by NPCI, the bank or the payment gateway was exceeded. For mandates, this includes limits on how many debits can be attempted in a day. |

#### Bank account and credentials

| Failure Code | Failure reason | Explanation |
| --- | --- | --- |
|`invalid_bank_account`| Your bank account is inactive, blocked or closed. Please contact your bank or use another account. | The investor bank has declined the debit as the account is inoperative, dormant, blocked, frozen, closed or does not allow debits. Please ask the investor to check with their bank. |
|`investor_bank_declined`| Your bank declined this transaction. Please contact your bank or retry with another account. | The investor bank has declined the request without a more specific reason. Please ask the investor to check with their bank. |
|`invalid_credentials`| Incorrect login, card or PIN details entered. Please retry with the correct details. | Investor entered wrong netbanking username, password, card details or PIN. Applies to netbanking and eNACH registration. |
|`invalid_upi_pin` **New**| Incorrect UPI PIN entered. Please retry with the correct UPI PIN. | Investor entered a wrong UPI PIN. |
|`upi_pin_tries_exceeded` **New**| Maximum UPI PIN attempts exceeded. Please retry after some time or reset your UPI PIN in your UPI app. | Investor entered a wrong UPI PIN too many times and UPI is temporarily blocked for this account. |
|`invalid_upi_id`| UPI ID is invalid or inactive. Please check the UPI ID and retry. | UPI ID entered by the investor is invalid, inactive or not registered. |
|`upi_app_unavailable`| Your UPI app could not process this request. Please retry or use a different UPI app. | There is an issue or downtime with the UPI app the investor used. |
|`bank_not_enabled`| This bank is not supported for this payment method. Please use another bank account. | The investor's bank is not enabled for this payment method by the payment gateway. Please verify that the payment gateway has enabled the bank for your merchant account. |
|`tpv_failed`| The bank account used does not match the one registered for this investment. Please use your registered bank account. | Investor tried paying from a different bank account from the one passed as `bank_account_id` while creating the payment. MF purchases require the payment to come from the investor's own verified account. <ul><li>*Possible reasons:*</li> <li>Preceding zeros not added to the bank account number as per bank passbook or cheque copy.</li> <li>Investor has changed their branch and the IFSC is not updated at bank/NPCI end.</li></ul> |

#### Risk and compliance

| Failure Code | Failure reason | Explanation |
| --- | --- | --- |
|`risk_check_failed`| Your bank or NPCI declined this transaction due to risk checks. Please retry later or use another account. | The bank, NPCI or payment gateway declined the transaction based on fraud or risk rules. This is not necessarily permanent; a later attempt may succeed. |
|`compliance_validation`| Transaction stopped due to a compliance or legal restriction. Please contact your bank. | The debit was blocked because of a compliance or legal restriction on the investor's account, such as a court order or a bank compliance hold. |

#### Investor did not complete, or time ran out

| Failure Code | Failure reason | Explanation |
| --- | --- | --- |
|`user_cancelled`| Transaction was cancelled or not completed. Please retry. | Investor cancelled the payment or dropped off during the payment steps. |
|`fp_payment_url_unused`| Link expired as it was not opened. Please retry. | The payment or mandate authorisation link was never opened by the investor before it expired. |
|`fp_payment_expired`| Link expired as the transaction was not completed in time. Please retry. | FP expired the payment because the investor did not complete it, or no final status was received, within the allowed time. |
|`pg_payment_expired`| Transaction was not completed in time. Please retry. | The investor did not complete the payment in the time allowed by their netbanking page or UPI app, and the payment gateway marked it failed. |

#### Bank or payment gateway issue (usually temporary)

| Failure Code | Failure reason | Explanation |
| --- | --- | --- |
|`bank_downtime`| Your bank is temporarily unavailable. Please retry after some time. | The investor's bank or its systems are down or not responding. |
|`pg_timeout`| Transaction timed out. Please retry after some time. | No response was received from the payment gateway or bank in time, for example due to network traffic. |
|`pg_server_error`| Transaction could not be processed due to a technical error. Please retry after some time. | There is an issue at the payment gateway. If it persists, please reach out to FP. |
|`payment_failed`| Transaction could not be completed due to a temporary issue. Please retry after some time. | Payment or mandate registration failed at the bank or payment gateway without a specific error code. |

#### Order and duplicate handling

| Failure Code | Failure reason | Explanation |
| --- | --- | --- |
|`duplicate_payment_rejected`| This payment was cancelled because another payment for the same order succeeded. No action is needed from your side. | More than one payment was created for the same order and another one succeeded first. |
|`late_authorised_refunded`| Payment was authorised late by your bank and any debited amount will be refunded in 3-5 working days. Please retry the payment. | The payment was marked failed or expired because no response came in time, and the bank authorised it later. The amount is refunded automatically to avoid a duplicate debit. Refunds reflect in the investor's bank account in 3-5 working days. |
|`fp_order_ineligibility`| Payment was not processed as the order is no longer active. Please place a new order if you still wish to invest. | The order linked to the payment expired, failed or was cancelled before the payment could be processed. |

#### Everything else

| Failure Code | Failure reason | Explanation |
| --- | --- | --- |
|`others`| The reason received from the bank or payment gateway. | The gateway returned an error that does not map to any code above. The failure reason carries the gateway's own message as received. |

### Automatic retry of UPI Autopay debits

For UPI Autopay SIP debits on the FP-Cybrilla POA Gateway, FP retries most failed debits automatically, up to 3 times on the same day. Failures that cannot succeed on a retry the same day are not retried, for example `inactive_mandate`, `mandate_paused` and `mandate_account_changed`. See [UPI Autopay debits: timings and retries](/fp-cybrillapoa-gateway/upi-autopay-debits/).