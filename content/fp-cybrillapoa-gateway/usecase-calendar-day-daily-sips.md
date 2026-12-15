## Calendar Day Daily SIP (Early Access)

### Schedule

#### 1. When **FOT (first instalment today) = false**

The first debit will be done **the next day** after the day of registration, as shown below:

| SIP registration day | 1st instalment | 2nd instalment | 3rd instalment |
|----------------------|----------------|----------------|----------------|
| Monday               | Tuesday        | Wednesday      | Thursday       |
| Tuesday              | Wednesday      | Thursday       | Friday         |
| Wednesday            | Thursday       | Friday         | Saturday       |
| Thursday             | Friday         | Saturday       | Sunday         |
| Friday               | Saturday       | Sunday         | Monday         |
| Saturday             | Sunday         | Monday         | Tuesday        |
| Sunday               | Monday         | Tuesday        | Wednesday      |



#### 2. When **FOT (first instalment today) = true**

The first debit will be done **on the day of registration**:

| SIP registration day | 1st instalment | 2nd instalment | 3rd instalment |
|----------------------|----------------|----------------|----------------|
| Monday               | Monday         | Tuesday        | Wednesday      |
| Tuesday              | Tuesday        | Wednesday      | Thursday       |
| Wednesday            | Wednesday      | Thursday       | Friday         |
| Thursday             | Thursday       | Friday         | Saturday       |
| Friday               | Friday         | Saturday       | Sunday         |
| Saturday             | Saturday       | Sunday         | Monday         |
| Sunday               | Sunday         | Monday         | Tuesday        |

---

### API Reference

For API specifications, refer to:  
https://fintechprimitives.com/docs/api/#create-a-purchase-plan

---

### FAQs

#### **Q. If Saturday and Sunday are bank holidays, will 3 debits happen on one day?**

**A. No.**  
Debits will still follow the schedule above.  
However, **settlement to AMC** will occur on the **next bank working day**.  
For example, debits for Friday, Saturday, and Sunday will all be settled on Monday.

*Behavior is the same for both UPI Autopay and E-NACH.*

---

#### **Q. If FOT = true and the first instalment is paid using the UPI Autopay mandate, when will the debit happen?**

Below is the detailed **UPI Autopay** schedule:

| Time of SIP registration (T day) | Pre-debit notification | Debit |
|----------------------------------|------------------------|-------|
| 8:00 AM to 10:00 AM | Within 1 hour of registration (T) | 1:00 PM to 2:00 PM (T+1) |
| 10:00 AM to 1:00 PM | From 1:00 PM (T) | 3:00 PM to 5:00 PM (T+1) |
| 1:00 PM to 2:00 PM | Within 1 hour of registration (T) | 3:00 PM to 5:00 PM (T+1) |
| 2:00 PM to 4:00 PM | Within 1 hour of registration (T) | After 9:30 PM (T+1) |
| 4:01 PM to 11:00 PM | 11:00 PM to 12:00 AM (T) | 12:00 AM to 4:00 AM (T+2) |
| 11:59 PM | 12:00 AM to 1:00 AM (T+1) | 3:00 AM to 4:00 AM (T+2) |

The debit is usually attempted about 27 hours after the pre-debit notification. When that time falls in an NPCI restricted window, the debit moves to the end of the window, which is why registrations between 8:00 AM and 10:00 AM are debited from 1:00 PM and those between 2:00 PM and 4:00 PM after 9:30 PM.

**Note:** This schedule applies only when **FOT = true** and the first instalment is paid using the **UPI Autopay** mandate. NPCI does not allow UPI Autopay pre-debit notifications or debits between 10:00 AM and 1:00 PM, or between 5:00 PM and 9:30 PM. If a notification or debit falls in these windows, it is sent from 1:00 PM or 9:30 PM instead. See [UPI Autopay debits: timings and retries](/fp-cybrillapoa-gateway/upi-autopay-debits/).

For **E-NACH**, debit is expected **within 24 hours**, and **there is no pre-debit notification**.
