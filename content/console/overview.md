# FP Console

FP Console is the web interface for your FintechPrimitives (FP) tenant. It gives your team a single place to **look up, track and debug** what is happening on your platform (orders, payments, investor details and more) without writing API calls or raising a support ticket for every question.

Console is also where your organization's **root user** (or root users) manages two things that keep your integration secure and your team organized:

1. **API access credentials:** rotating, revoking and regenerating your client secrets.
2. **Workforce users:** inviting your team, assigning roles and disabling access.

## Environments

Console is available in both FP environments. Each environment is completely separate. Data, users and API credentials in one do not carry over to the other.

| Environment | URL | Use it for |
|---|---|---|
| **Production** | [console.fintechprimitives.com](https://console.fintechprimitives.com/) | Live investor data, real orders and payments |
| **Sandbox** | [console.s.finprim.com](https://console.s.finprim.com/) | Testing your integration with test data |

> **Tip:** Always check which environment you are signed in to before changing credentials or users. A secret rotated in sandbox does not affect production, and vice versa.

## What you can do with Console

### Look up and debug your platform activity

Console lets your team see the same records your integration creates through the FP APIs, in a readable form. Common uses:

| Area | What you can check | Typical questions it answers |
|---|---|---|
| **Orders** | Purchase, redemption, switch and systematic plan (SIP / SWP / STP) orders, their current state and history | *Why is this order still pending?* *Was this redemption sent to the RTA?* |
| **Payments** | Payment attempts linked to orders and their status | *Did the investor's payment succeed?* *Which order is this payment for?* |
| **Investor details** | Investor profiles and related information such as KYC and bank details | *Is this investor's profile complete?* *Which account is this investor linked to?* |

What each person sees depends on who they are: the root user or a workforce user with specific roles. See [Who uses Console](#who-uses-console) below.

## Who uses Console

Every tenant has two kinds of Console users.

| | **Root user** | **Workforce user** |
|---|---|---|
| **Who it is** | The primary administrator account for your organization | Members of your team (operations, support, tech, compliance and so on) |
| **How many** | One recommended; more on request | As many as you need |
| **Manages API credentials** | ✅ Yes | ❌ No |
| **Manages workforce users and roles** | ✅ Yes | ❌ No |
| **Views orders, payments, investor details** | ✅ Yes, everything | ✅ Only what their assigned roles allow |

> **How many root users?** We recommend a single root user per tenant, so that one accountable person controls your API credentials and team access. If your organization needs more than one, contact FintechPrimitives support to request additional root users. Every root user has the same full permissions.

> **Why this split?** Secret management and user management can affect your whole integration and every team member's access. Keeping them with root users keeps day-to-day work safe: your team can investigate and debug freely without being able to break authentication or change anyone's access.

## For root users

As a root user you have full visibility of your tenant's data, plus two responsibilities only root users can carry out.

### 1. Managing API access credentials

Your backend authenticates with FP using a **client ID** and a **client secret**. You can see and manage them in **FP account → FP Assist → Manage API access credentials**.

Each application in the **Tenant apps** table shows:

- **Client ID:** the public identifier for the app.
- **Client secret:** shown masked by default. You can reveal and copy the full secret when you need it.

> **Coming soon: secrets shown only once.** In a future update, a new secret will be shown only once, when it is created, and can't be viewed again afterwards. To be ready, store every secret in a secure place, such as a secrets manager, as soon as it is created. Don't rely on viewing it in Console later.
- **Secret status:** either **Active** (one secret in use) or **Rotation in progress** (an old and a new secret both work until the old one expires).
- **Actions:** the three ways to change a secret, described below.

Apps listed under **Fintech primitive default apps** are managed by FintechPrimitives and have no actions.

#### The three secret actions at a glance

| | **Rotate secret** | **Revoke old secret** | **Regenerate secret** |
|---|---|---|---|
| **What it does** | Creates a new secret. The current secret keeps working for **24 hours**, then stops. | Ends a rotation early. The old secret stops **immediately**. The new secret is not affected. | Replaces the secret **immediately**. The current secret stops at once. |
| **Downtime** | None | Only for apps still using the old secret | All apps using the current secret fail until updated |
| **Available when** | No rotation is in progress | A rotation is in progress | Always |
| **Can it be undone?** | No, but nothing breaks | No | No |
| **Use it for** | Routine, planned secret changes | Finishing a rotation once every app uses the new secret | Emergencies, such as a leaked secret |

> **Rule of thumb:** Rotate is the safe default. Use Regenerate only when you cannot wait, for example when the secret has been exposed.

:Tabs

::TabTitle Rotate (recommended)

:::TabContent

1. In **Tenant apps**, find the app and select **Rotate secret**.
2. Read the timeline in the dialog: when the new secret is created, how long both secrets keep working, and the exact date and time the old secret stops.
3. Confirm that you will update the new secret in all your apps within 24 hours, then select **Rotate secret**.
4. **Copy the new secret and store it securely.** Soon it will be shown only once, so save it now.
5. Update the new secret in every system that uses this app's credentials.
6. The app's status changes to **Rotation in progress**, with a countdown to when the old secret stops.

Only one rotation can be in progress at a time. You can rotate again once the old secret expires or you revoke it.

:::EndTabContent

::TabTitle Revoke old secret

:::TabContent

Use this to finish a rotation before the 24 hours are up, once you are sure every app has switched to the new secret.

1. Find the app with status **Rotation in progress** and select **Revoke old secret**.
2. Check when the old secret was last used. If it was used recently, some app may still depend on it.
3. Confirm that every app now uses the new secret, type `REVOKE`, and select **Revoke old secret**.

The old secret stops working immediately. This cannot be undone.

:::EndTabContent

::TabTitle Regenerate (emergency)

:::TabContent

Use this only if a secret has been leaked or compromised and you cannot wait for a rotation.

1. Select **Regenerate secret** for the app.
2. Read the warning: every app using the current secret will fail to authenticate immediately. If a rotation is in progress, both the current and the old secret stop.
3. Type the app name exactly as shown, and confirm.
4. **Copy the new secret and store it securely.** Soon it will be shown only once, so save it now.
5. Update the new secret in all your apps as soon as possible to restore access.

:::EndTabContent

:EndTabs

#### Good practices for secrets

- Store secrets in a secrets manager or environment variables, never in source code or shared documents.
- Rotate secrets on a regular schedule, and whenever someone with access to them leaves your team.
- Plan rotations so you have time to deploy the new secret within the 24-hour window.
- Practise the rotation in **sandbox** first.

### 2. Managing workforce users

Give each team member their own workforce user instead of sharing the root user's login. Workforce users can investigate orders, payments and investor details according to the roles you assign them, but cannot change credentials or other users.

You can manage your team in the **User management** section.

#### Understand roles first

A **role** decides which parts of Console a workforce user can see, for example orders, payments or investor details. The definition of each role, meaning what it grants access to, is listed in **User management**, so you can check exactly what you are giving someone before you assign it.

> Assign the fewest roles a person needs for their job. A support agent who only checks order status doesn't need access to investor details.

#### Create a workforce user

1. Go to **User management** and choose to add a user.
2. Enter the person's details, such as name and work email.
3. Assign one or more roles.
4. Save. The user can then sign in to Console with access limited to their roles.

#### Change a user's roles

1. In **User management**, open the user.
2. Add or remove roles.
3. Save. The user's access updates to match their new roles.

#### Disable a user

When someone leaves your team or no longer needs access:

1. In **User management**, open the user.
2. Select **Disable**.

A disabled user can no longer sign in to Console.

> If the person who left had access to your API secrets outside Console, for example in your servers or code, also [rotate your secrets](#rotate-a-secret-recommended).

### 3. Viewing platform activity

As a root user you can see everything in Console, including all orders, payments and investor details. See [Look up and debug your platform activity](#look-up-and-debug-your-platform-activity).

## For workforce users

Your Console access is set by the roles a root user assigned to you. Depending on those roles you can:

- Look up **orders** and follow their status.
- Check **payments** and match them to orders.
- View **investor details** to troubleshoot onboarding or transaction issues.

If you can't see a section you need, ask your organization's root user to review your roles. Workforce users can't change their own roles, manage other users or manage API credentials.

## FAQs

::AccordionItem

:::AccordionTitle I lost a new secret before saving it. Can I see it again?

::::AccordionContent

For now, yes: a root user can reveal it from the app's row in **Manage API access credentials**. In a future update, secrets will be shown only once, when they are created. After that, a lost secret can't be recovered, and you will need to rotate it (or, if a rotation is already in progress, revoke the old secret first and then rotate).

::::EndAccordionContent

::EndAccordionItem

::AccordionItem

:::AccordionTitle Can my organization have more than one root user?

::::AccordionContent

Yes, on request, but we recommend just one. Contact FintechPrimitives support if you need additional root users.

::::EndAccordionContent

::EndAccordionItem

::AccordionItem

:::AccordionTitle Why is "Rotate secret" unavailable?

::::AccordionContent

A rotation is already in progress for that app. It becomes available again once the old secret expires or you revoke it. The status column shows when the old secret stops.

::::EndAccordionContent

::EndAccordionItem

::AccordionItem

:::AccordionTitle Why is "Revoke old secret" unavailable?

::::AccordionContent

There is no old secret to revoke. It only becomes available after you rotate.

::::EndAccordionContent

::EndAccordionItem

::AccordionItem

:::AccordionTitle My integration started failing with authentication errors.

::::AccordionContent

Check whether the app's secret was recently rotated, revoked or regenerated, and make sure every system uses the current secret.

::::EndAccordionContent

::EndAccordionItem

::AccordionItem

:::AccordionTitle Do sandbox and production share users or secrets?

::::AccordionContent

No. Each environment has its own users and its own API credentials.

::::EndAccordionContent

::EndAccordionItem

::AccordionItem

:::AccordionTitle I'm a workforce user and need access to another section.

::::AccordionContent

Ask your organization's root user to update your roles in **User management**.

::::EndAccordionContent

::EndAccordionItem
