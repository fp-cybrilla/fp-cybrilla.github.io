---
title: Manage workforce users
description: How root users add workforce users to FP Console, assign them roles, reset their password or 2FA, and deactivate their access.
---
# Manage workforce users

Only root users can manage workforce users. For an overview of who can do what in Console, see [Who uses Console](/console/overview/#who-uses-console).

Give each team member their own workforce user instead of sharing the root user's login. Workforce users can investigate orders, payments and investor details according to the roles you assign them, but cannot change credentials or other users.

You can manage your team in **FP account → User management**.

## Understand roles first

A **role** decides which parts of Console a workforce user can see, for example orders, payments or investor details. The definition of each role, meaning what it grants access to, is listed in **User management**, so you can check exactly what you are giving someone before you assign it.

> Assign the fewest roles a person needs for their job. A support agent who only checks order status doesn't need access to investor details.

## Find a user

**User management** lists every user in your organization with their **First name**, **Last name** and **Email**.

- To see which roles a user has, select **View** in the **Role** column.
- To change a user's details, roles or access, select **Edit** in the **Action** column. This opens the user's page, where you can do everything described below.

## Create a workforce user

To give a team member their own Console access:

1. Go to **User management** and choose to add a user.
2. Enter the person's **First name**, **Last name** and work **Email**.
3. In **User roles**, assign one or more roles.
4. Make sure **Type** is set to **workforce**.
5. Select **Submit**.
6. Console shows a **temporary password** for the new user. Copy it and share it with the user through a secure channel.

The user signs in to Console with their email and the temporary password. Their access is limited to the roles you assigned.

> Never share a temporary password in a group chat or a shared document. Send it only to the person it belongs to.

## Change a user's roles

To change what a team member can see:

1. In **User management**, find the user and select **Edit**.
2. In **User roles**, add or remove roles.
3. Select **Submit**. The user's access updates to match their new roles.

## Reset a user's password

Use this when a user has forgotten their password or you think it may be known to someone else.

1. In **User management**, find the user and select **Edit**.
2. Under **Reset password**, select **Reset password**.
3. Read the confirmation and select **Proceed**. The user's current password stops working immediately.
4. Console shows a **temporary password** on the next screen. Copy it and share it with the user through a secure channel.

The user signs in with the temporary password.

## Reset a user's 2FA

Use this when a user has lost access to their two-factor authentication (2FA), for example after changing phones.

1. In **User management**, find the user and select **Edit**.
2. Under **Reset 2FA**, select **Reset 2FA**.
3. Read the confirmation and select **Proceed**.

The user's current 2FA setup is disabled. They are asked to set up a new 2FA the next time they sign in.

> Before resetting 2FA, confirm the request really comes from the user, for example by checking with them directly. A 2FA reset lets whoever signs in next with that account set up a new 2FA.

## Deactivate a user

When someone leaves your team or no longer needs access:

1. In **User management**, find the user and select **Edit**.
2. Under **User status**, check that the user is currently **active**.
3. Select **Deactivate**.

A deactivated user can no longer sign in to Console.

> If the person who left had access to your API secrets outside Console, for example in your servers or code, also [rotate your secrets](/console/manage-api-credentials/#changing-a-secret).