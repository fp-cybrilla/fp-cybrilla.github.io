---
title: FP Console FAQs
description: Answers to common questions about FP Console secrets, root users and workforce user access.
---
# FP Console FAQs

:Accordion

::AccordionItem

:::AccordionTitle I lost a new secret before saving it. Can I see it again?

::::AccordionContent

For now, yes: a root user can reveal it from the app's row in **Manage API access credentials**. This will change when [secrets are shown only once](/console/manage-api-credentials/#secrets-shown-once). After that, a lost secret can't be recovered, and you will need to rotate it (or, if a rotation is already in progress, revoke the old secret first and then rotate).

::::EndAccordionContent

::EndAccordionItem

::AccordionItem

:::AccordionTitle Can my organization have more than one root user?

::::AccordionContent

Yes, on request, but we recommend just one. Contact FP support if you need additional root users.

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

:::AccordionTitle Why is my integration failing with authentication errors?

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

:::AccordionTitle I'm a workforce user and need access to another section. What should I do?

::::AccordionContent

Ask your organization's root user to update your roles in User management.

::::EndAccordionContent

::EndAccordionItem

:EndAccordion
