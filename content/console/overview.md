---
title: FP Console overview
description: Learn what FP Console is, who can use it, and where to find guides for root users and workforce users in your FintechPrimitives tenant.
---
# FP Console

**FintechPrimitives (FP) Console** is the web interface for your FP tenant. It gives your team a single place to **look up, track and debug** what is happening on your platform (orders, payments, investor details and more) without writing API calls or raising a support ticket for every question.

Console is also where your organization's **root user** (or root users) manages two things that keep your integration secure and your team organized:

1. **API access credentials:** rotating, revoking and regenerating your client secrets.
2. **Workforce users:** inviting your team, assigning roles and disabling access.

## Environments

Console is available in both FP environments. Each environment is completely separate. Data, users and API credentials in one do not carry over to the other.

| Environment | URL | Use it for |
|---|---|---|
| **Production** | [https://console.fintechprimitives.com/](https://console.fintechprimitives.com/) | Live investor data, real orders and payments |
| **Sandbox** | [https://console.s.finprim.com/](https://console.s.finprim.com/) | Testing your integration with test data |

> **Tip:** Always check which environment you are signed in to before changing credentials or users. A secret rotated in sandbox does not affect production, and vice versa.

## What you can do with Console

### Look up and debug your platform activity

Console lets your team see the same records your integration creates through the FP APIs, in a readable form. Common uses:

| Area | What you can check | Typical questions it answers |
|---|---|---|
| **Orders** | Purchase, redemption, switch and systematic plan (SIP / SWP / STP) orders, their current state and history | *Why is this order still pending?* *Was this redemption sent to the registrar and transfer agent (RTA)?* |
| **Payments** | Payment attempts linked to orders and their status | *Did the investor's payment succeed?* *Which order is this payment for?* |
| **Investor details** | Investor profiles and related information such as KYC and bank details | *Is this investor's profile complete?* *Which account is this investor linked to?* |

What each person sees depends on who they are: the root user or a workforce user with specific roles. See [Who uses Console](#who-uses-console) below.

## Who uses Console

Every tenant has two kinds of Console users.

| | **Root user** | **Workforce user** |
|---|---|---|
| **Who it is** | The primary administrator account for your organization | Members of your team (operations, support, tech, compliance and so on) |
| **How many** | One recommended; more on request | As many as you need |
| **Manages API credentials** | Yes | No |
| **Manages workforce users and roles** | Yes | No |
| **Views orders, payments, investor details** | Yes, everything | Yes, only what their assigned roles allow |

> **How many root users?** We recommend a single root user per tenant, so that one accountable person controls your API credentials and team access. If your organization needs more than one, contact FP support to request additional root users. Every root user has the same full permissions.

> **Why this split?** Secret management and user management can affect your whole integration and every team member's access. Keeping them with root users keeps day-to-day work safe: your team can investigate and debug freely without being able to break authentication or change anyone's access.

## For root users

As a root user you can see everything in Console, including all orders, payments and investor details (see [Look up and debug your platform activity](#look-up-and-debug-your-platform-activity)). Only root users can carry out these two responsibilities:

- [Manage API access credentials](/console/manage-api-credentials/): rotate, revoke and regenerate your client secrets.
- [Manage workforce users](/console/manage-workforce-users/): invite your team, assign roles and disable access.

## For workforce users

Your Console access is set by the roles a root user assigned to you. Depending on those roles you can:

- Look up **orders** and follow their status.
- Check **payments** and match them to orders.
- View **investor details** to troubleshoot onboarding or transaction issues.

If you can't see a section you need, ask your organization's root user to review your roles. Workforce users can't change their own roles, manage other users or manage API credentials.

## FAQs

Find answers to common questions about secrets, root users and access in the [FP Console FAQs](/console/faqs/).
