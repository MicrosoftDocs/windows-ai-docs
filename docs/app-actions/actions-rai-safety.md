---
title: Responsible AI and safety for App Actions on Windows
description: Learn about the Responsible AI and safety considerations when implementing App Actions on Windows.
ms.topic: article
ms.date: 12/08/2026

#customer intent: As a developer, I want implement a Windows App Action so that I can provide a unit of functionality that can be accessed from the App Action on Windows ecosystem.

---


# Responsible AI and safety for App Actions on Windows

Learn about the Responsible AI and safety considerations when implementing App Actions on Windows.

## Responsible AI

When building AI backed actions, it is your responsibility as the action author to perform content moderation and abuse monitoring when it comes to entities returned to the user. For more information about Microsoft Responsible AI policies for more information, see [Microsoft Responsible AI: Principles and approach](https://www.microsoft.com/ai/principles-and-approach).
 
## Authorize and control actions

When an agent invokes your action, treat its inputs and any retrieved content as untrusted. Validate arguments and enforce the caller's authorization in your app or back-end service for every operation. A model's instructions, generated text, or successful content-moderation result aren't permission to access data or perform an action.

Use least-privilege access. Before consequential operations, such as deleting data or sharing sensitive information, show the affected resources and proposed changes to an authorized person and obtain approval for that specific operation. Don't infer approval from agent discovery, registration, or an earlier grant of resource access.

Provide appropriate cancellation and failure handling. For operations with side effects, use an idempotency key or equivalent deduplication enforced atomically with the side effect, and reuse that key when retrying the same operation. A completion check alone isn't sufficient: a timed-out attempt might still finish after the check. If the outcome is uncertain and atomic deduplication isn't available, don't retry automatically.

Make clear when cancellation can no longer prevent a change; don't imply that cancellation automatically undoes completed work.

For shared guidance on agent identity, external permission enforcement, audit records, incident response, and independently enforceable intervention, see [Keep agents under human control](../rai.md#keep-agents-under-human-control) and [Manage AI risks](../rai.md#manage---mitigate-ai-risks). These are application-design recommendations, not guarantees that App Actions automatically implements these controls for you.

## Content Age Rating

When designing app actions, consider whether the content and functionality is appropriate for users of all ages. In the action definition JSON file, action providers can use the *contentAgeRating* property to specify the appropriate ages for each action. The value of this property is a member name from the [UserAgeConsentGroup](/uwp/api/windows.system.userageconsentgroup) enumeration. The supported values are "Child", "Minor", "Adult". If no value is specified, the default behavior allows access to all ages. For more information on the action definition JSON file format, see [Action definition JSON schema for App Actions on Windows](/windows/ai/app-actions/actions-json).
