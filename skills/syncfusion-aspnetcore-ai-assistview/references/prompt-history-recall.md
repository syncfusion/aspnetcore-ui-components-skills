# Prompt History Recall in AI AssistView

## Table of Contents
- [Overview](#overview)
- [Recalling Prompts with the Keyboard](#recalling-prompts-with-the-keyboard)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Limitations](#limitations)

## Overview

Prompt history recall lets the user bring back earlier prompts of the conversation in the prompt input. The UG describes it on the **Assist view** page, in the section "Recall previous prompts".

## Recalling Prompts with the Keyboard

Press Up or Down in the prompt input, without Shift, Alt, Ctrl or Meta, to recall earlier prompts of the conversation, newest first and without duplicates. Up recalls a prompt when the input is empty, or while recalling where the cursor is on the first line. Down moves toward the newest prompt.

The recall works on the prompts of the open conversation. It needs no configuration.

```razor
@using Syncfusion.EJ2.InteractiveChat;

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <ejs-aiassistview id="aiAssistView" promptRequest="onPromptRequest" created="onCreated"></ejs-aiassistview>
</div>

<script>
    var assistObj;
    function onCreated() {
        assistObj = this;
    }
    function onPromptRequest(args) {
        setTimeout(() => {
            assistObj.addPromptResponse('Received: ' + args.prompt);
        }, 1000);
    }
</script>
```

## Properties, Events and Methods

No property, event or method controls prompt history recall. The EJ2 source implements it in the prompt composer (`views/composer.ts`), and the source does not declare a public option for it.

## Default Behavior

- Up and Down recall prompts in the prompt input without any setting.
- Duplicate prompts are skipped.

## Edge Cases and Restrictions

- Shift, Alt, Ctrl or Meta with the arrow keys does not recall a prompt.
- Recall covers the open conversation only.

## Best Practices

- Keep prompts short and specific, so that recalled prompts are easy to reuse.
- Do not rely on recall to restore prompts after a reload; use [Conversation History](conversation-history.md) storage for that.

## Limitations

- **UG-only:** the feature is documented in the UG; it has no property in the EJ2 source, so no option name is documented here.
