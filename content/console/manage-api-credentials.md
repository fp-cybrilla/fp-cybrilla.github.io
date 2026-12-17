---
title: Manage API access credentials
description: How root users rotate, revoke and regenerate the client secrets for their FP tenant apps in FP Console.
---
# Manage API access credentials

Only root users can manage API access credentials. For an overview of Console, see the [FP Console overview](/console/overview/).

Your backend authenticates with FP using a **client ID** and a **client secret**. You can see and manage them in **FP account → FP Assist → Manage API access credentials**.

Each application in the **Tenant apps** table shows:

- **Client ID:** the public identifier for the app.
- **Client secret:** shown masked by default. You can reveal and copy the full secret when you need it.
- **Secret status:** either **Active** (one secret in use) or **Rotation in progress** (an old and a new secret both work until the old one expires).
- **Actions:** the three ways to change a secret, described below.

Apps listed under **Fintech primitive default apps** are managed by FP and have no actions.

> <span id="secrets-shown-once"></span>**Coming soon: secrets shown only once.** In a future update, a new secret will be shown only once, when it is created, and can't be viewed again afterwards. To be ready, store every secret in a secure place, such as a secrets manager, as soon as it is created. Don't rely on viewing it in Console later.

## Changing a secret

There are three ways to change a secret. Select a tab to see what each one does and how to use it.

> **Rule of thumb:** Rotate is the safe default. Use Regenerate only when you cannot wait, for example when the secret has been exposed.

:Tabs

::TabTitle Rotate

:::TabContent

> **When to use:** routine, planned secret changes. This is the recommended option.  
> **What it does:** creates a new secret. The current secret keeps working for **24 hours**, then stops.  
> **Downtime:** none  
> **Available when:** no rotation is in progress  
> **Can it be undone?** No, but nothing breaks.

**Steps to rotate a secret**

1. In **Tenant apps**, find the app and select **Rotate secret**.
2. Read the timeline in the dialog: when the new secret is created, how long both secrets keep working, and the exact date and time the old secret stops.
3. Confirm that you will update the new secret in all your apps within 24 hours, then select **Rotate secret**.
4. **Copy the new secret and store it securely.** See [secrets shown only once](#secrets-shown-once).
5. Replace the old secret with the new one in every system that uses this app's credentials.
6. The app's status changes to **Rotation in progress**, with a countdown to when the old secret stops.

> **Note:** only one rotation can be in progress at a time. You can rotate again once the old secret expires or you revoke it.

:::EndTabContent

::TabTitle Revoke old

:::TabContent

> **When to use:** to finish a rotation early, once every app uses the new secret.  
> **What it does:** the old secret stops **immediately**. The new secret is not affected.  
> **Downtime:** only for apps still using the old secret  
> **Available when:** a rotation is in progress  
> **Can it be undone?** No

**Steps to revoke the old secret**

1. Find the app with status **Rotation in progress** and select **Revoke old secret**.
2. Check when the old secret was last used. If it was used recently, some app may still depend on it.
3. Confirm that every app now uses the new secret, type `REVOKE`, and select **Revoke old secret**.

> **Note:** the old secret stops working immediately and cannot be restored. If you are not sure every app has switched, wait for it to expire on its own.

:::EndTabContent

::TabTitle Regenerate

:::TabContent

> **When to use:** emergencies only, such as a leaked or compromised secret, when you cannot wait for a rotation.  
> **What it does:** replaces the secret **immediately**. The current secret stops at once.  
> **Downtime:** all apps using the current secret fail until they are updated. If a rotation is in progress, both the current and the old secret stop.  
> **Available when:** always  
> **Can it be undone?** No

**Steps to regenerate a secret**

1. Select **Regenerate secret** for the app.
2. Read the warning: every app using the current secret will fail to authenticate immediately. If a rotation is in progress, both the current and the old secret stop.
3. Type the app name exactly as shown, and confirm.
4. **Copy the new secret and store it securely.** See [secrets shown only once](#secrets-shown-once).
5. Replace the old secret with the new one in every system that uses this app's credentials. Do this as soon as possible to restore access.

> **Note:** if the change is not urgent, use the **Rotate** tab instead. It gives you 24 hours to switch with no downtime.

:::EndTabContent

:EndTabs

## Good practices for secrets

- Store secrets in a secrets manager or environment variables, never in source code or shared documents.
- Rotate secrets on a regular schedule, and whenever someone with access to them leaves your team.
- Plan rotations so you have time to deploy the new secret within the 24-hour window.
- Practice the rotation in **sandbox** first.
