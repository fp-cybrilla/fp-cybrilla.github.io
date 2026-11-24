## UPI Autopay debits: timings and retries

For SIP instalments debited from a UPI Autopay mandate on the **FP-Cybrilla POA Gateway**, FP does two things on the investor's behalf:

1. **Sends every debit inside NPCI's allowed time windows.** Nothing is sent to the bank during NPCI's restricted hours.
2. **Retries a failed debit up to 3 times on the same day**, at fixed times, unless the failure cannot be fixed by retrying that day.

Both happen automatically. No change is needed in your integration.

> This page applies to UPI Autopay debits only. eNACH debits are not retried automatically.

---

### Following one instalment

Ravi has a ₹2,000 monthly SIP on a UPI Autopay mandate. His instalment is due on 5 December.

**The day before.** FP generates the instalment and creates the payment. Ravi's bank sends him a pre-debit notification, as NPCI requires. The payment is `PENDING`.

**8:05 AM, 5 December.** FP sends the debit. Ravi's account is short of funds and the bank declines it. The payment stays `PENDING` and FP schedules a retry.

**9 AM retry slot.** Skipped for Ravi. A retry needs at least one hour after the last attempt, and 8:05 AM to 9:00 AM is less than that.

**2 PM slot, retry 1.** FP first confirms that the 8:05 AM attempt really failed, then sends the debit again. Still short of funds.

**4 PM slot, retry 2.** Ravi's salary has arrived. The debit succeeds and the instalment proceeds as normal.

If the 4 PM attempt had also failed, FP would have tried once more at **10 PM (retry 3)**. If that failed too, the payment would be marked `FAILED` and the SIP would count it as **one** failed instalment, not four.

---

### NPCI time windows

NPCI allows UPI Autopay pre-debit notifications and debits, including retries, only in these windows (IST):

| Window | Allowed |
|---|---|
| Before 10:00 AM | Yes |
| 10:00 AM to 1:00 PM | **No** |
| 1:00 PM to 5:00 PM | Yes |
| 5:00 PM to 9:30 PM | **No** |
| After 9:30 PM | Yes |

FP checks the time before sending any pre-debit notification, first debit or retry:

- Due between 10:00 AM and 1:00 PM: held and sent from 1:00 PM.
- Due between 5:00 PM and 9:30 PM: held and sent from 9:30 PM.

The payment stays `PENDING` while it is held.

---

### Retry times

FP retries failed UPI Autopay debits at four fixed times each day: **9 AM, 2 PM, 4 PM and 10 PM** (IST). All four fall inside NPCI's allowed windows.

A slot is used only if it is at least one hour after the previous attempt. Up to 3 retries are made, all on the same day as the first attempt.

| First attempt fails | Retries at |
|---|---|
| Before 8 AM | 9 AM, 2 PM, 4 PM |
| 8 AM to 1 PM | 2 PM, 4 PM, 10 PM |
| 1 PM to 3 PM | 4 PM, 10 PM |
| 3 PM to 5 PM | 10 PM |
| After 9:30 PM | No retry |

The slots are spaced out on purpose. Most debits that succeed on a retry had failed for insufficient funds, which needs time for money to reach the account. Retrying every hour would use up all attempts before most salaries arrive.

---

### Failures that are not retried

Some failures cannot be fixed by trying again the same day. FP does not retry these. The payment is marked `FAILED` straight away with the matching `failure_code`, so you can guide the investor.

| Situation | `failure_code` | What the investor should do |
|---|---|---|
| Mandate revoked, expired or not active | `inactive_mandate` | Set up a new mandate |
| Mandate paused by the investor | `mandate_paused` | Resume it in their UPI or bank app |
| Bank account or mobile number behind the mandate changed | `mandate_account_changed` | Set up a new mandate |
| Bank does not allow debits on the account | `invalid_bank_account` | Contact their bank or use another account |
| Bank rejected the mandate's UPI PIN | `invalid_upi_pin` | Contact their bank; if it repeats, set up a new mandate |
| Debit for this instalment already requested, or the day's attempt limit for it reached | `limit_exceeded` or `others` | Check their bank statement before paying again |

All other failures, such as insufficient funds, bank or gateway timeouts and temporary bank declines, are retried. See [Payment failure codes](/payments/payment-errors/) for the full list.

---

### What you see

| Moment | Payment status |
|---|---|
| Waiting for an allowed window, or between retries | `PENDING` |
| Any attempt succeeds | Moves to success, as for any normal debit |
| All retries used and still failing, or a failure that is not retried | `FAILED`, with `failure_code` and `failed_reason` |

- **SIP failure count.** All attempts on one instalment count as one failure toward the SIP's consecutive-failure limit.
- **No double debits.** Before every retry FP confirms that the previous attempt failed. If the result is still pending, FP waits for the next slot instead. A skipped slot does not use up a retry.
- **NAV.** The retry time does not change the NAV the investor gets. UPI Autopay SIP debits settle to the AMC on the next working day whichever slot they succeed in.
- **Your own retry.** If the payment ends `FAILED`, you can still create a new payment for the instalment as described in [Mandate based Payments](/fp-cybrillapoa-gateway/mandate-payments-usecases/).