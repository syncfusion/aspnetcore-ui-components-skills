# Conversation History in AI AssistView

## Table of Contents
- [Overview](#overview)
- [Showing the History Panel](#showing-the-history-panel)
- [Providing Conversations](#providing-conversations)
- [Conversation Methods](#conversation-methods)
- [Conversation Events](#conversation-events)
- [Managing Conversations](#managing-conversations)
- [Storage](#storage)
- [Branching](#branching)
- [Export and Temporary Chats](#export-and-temporary-chats)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Limitations](#limitations)

## Overview

Conversation history keeps earlier conversations in a panel, so users can start, search, reopen, rename, pin, archive and delete them. The UG page is **Conversation history and Split view**; split view is described in [Split View](split-view.md).

## Showing the History Panel

Set `showConversationHistory` (default `false`) to show the panel with new chat, search and the list of conversations. `conversationHistory` holds the earlier conversations, and `activeConversationId` is the id of the open conversation; it is updated when the user opens another.

```razor
@using Syncfusion.EJ2.InteractiveChat;

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <ejs-aiassistview id="aiAssistView"
                      showConversationHistory="true"
                      conversationHistory="@conversations"
                      activeConversationId="c1"
                      promptRequest="onPromptRequest"
                      created="onCreated">
    </ejs-aiassistview>
</div>
```

## Providing Conversations

Each item of `conversationHistory` has these fields:

| Field | Description |
|-------|-------------|
| `id` | Identifies the conversation. |
| `title` | The title shown in the list. |
| `time` | The time label of the conversation. |
| `isPinned` | Shows the conversation in the pinned group when `true`. |
| `isArchived` | Moves the conversation to the archived group when `true`. |
| `prompts` | The prompts and responses of the conversation. |

```razor
@{
    var conversations = new[]
    {
        new { id = "c1", title = "Release notes", time = "Today", isPinned = true, isArchived = false, prompts = new object[] { } },
        new { id = "c2", title = "Bug triage", time = "Yesterday", isPinned = false, isArchived = true, prompts = new object[] { } }
    };
}
```

## Conversation Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `createConversation()` | `string` | Starts a new conversation and returns its id. |
| `selectConversation(id)` | `void` | Opens a conversation by id. |
| `deleteConversation(id)` | `boolean` | Deletes a conversation without asking; `true` when it existed. Deleting the open conversation opens a new one. |
| `deleteAllConversations()` | `void` | Deletes every conversation and its draft, and opens a new one. |

```razor
<button onclick="newChat()">New chat</button>
<button onclick="clearAll()">Delete all</button>

<script>
    var assistObj;
    function onCreated() {
        assistObj = this;
    }
    function newChat() {
        var id = assistObj.createConversation();
        console.log('Created', id);
    }
    function clearAll() {
        assistObj.deleteAllConversations();
    }
</script>
```

## Conversation Events

| Event | Raised when | Arguments |
|-------|-------------|-----------|
| `conversationChanged` | A conversation is created, selected, deleted, renamed, pinned or archived. | `args.action` is `created`, `selected`, `deleted`, `renamed`, `pinned` or `archived`. Pin and archive also set `args.isPinned` and `args.isArchived`. |
| `conversationSave` | A conversation is stored. | `args.conversation` is in the `conversationHistory` shape, ready to save to your database. |
| `conversationsCleared` | The user deletes all conversations. | - |

```razor
<ejs-aiassistview id="aiAssistView"
                  showConversationHistory="true"
                  conversationChanged="onConversationChanged"
                  conversationSave="onConversationSave"
                  conversationsCleared="onConversationsCleared"
                  promptRequest="onPromptRequest"
                  created="onCreated">
</ejs-aiassistview>

<script>
    function onConversationChanged(args) {
        console.log(args.action, args.conversation);
    }
    function onConversationSave(args) {
        // save args.conversation to your database
    }
    function onConversationsCleared() {
        console.log('All conversations deleted');
    }
</script>
```

## Managing Conversations

Users manage conversations from the history panel and the conversation menu:

- Search chats finds conversations by title.
- Rename, pin, archive and delete are available in the menu of each conversation.

These actions raise `conversationChanged` with `args.action` set to `renamed`, `pinned`, `archived` or `deleted`. Deleting all conversations raises `conversationsCleared`.

## Storage

`conversationStorage` sets where conversations are kept:

| Value | Behavior |
|-------|----------|
| `Memory` | Kept in memory; cleared when the page reloads. |
| `LocalStorage` | Kept in this browser. |
| `Auto` | Same as `LocalStorage`. The default. |

`persistenceAdapter` sets your own storage for conversations, drafts and preferences. It has the methods `loadThreads`, `saveThread`, `deleteThread`, `deleteAll`, `loadPreferences`, `savePreferences`, `loadDraft` and `saveDraft`. **When `persistenceAdapter` is set, it replaces `conversationStorage`, which is then ignored.** Temporary chats are never passed to the adapter.

```razor
<ejs-aiassistview id="aiAssistView"
                  conversationStorage="Memory"
                  promptRequest="onPromptRequest"
                  created="onCreated">
</ejs-aiassistview>
```

## Branching

`allowConversationBranching` (default `true`) lets users branch a conversation into a new one and list its branches.

| Method | Returns | Description |
|--------|---------|-------------|
| `forkConversation(messageId)` | `string` or `null` | Copies the open conversation up to a message (default: the latest) into a new conversation, opens it and returns its id. Returns `null` when it could not be branched. |
| `getBranches()` | `BranchInfo[]` | Returns the branches of the open conversation. |
| `openBranchList()` | `void` | Opens the branch list. |

The `conversationForked` event arguments contain `sourceConversationId`, `messageId` and `conversationId`.

```razor
<ejs-aiassistview id="aiAssistView" allowConversationBranching="true" conversationForked="onForked" promptRequest="onPromptRequest" created="onCreated"></ejs-aiassistview>

<script>
    function onForked(args) {
        console.log(args.sourceConversationId, '->', args.conversationId);
    }
    function branchLatest() {
        assistObj.forkConversation();
    }
</script>
```

## Export and Temporary Chats

- `allowConversationExport` (default `false`): shows an export menu that copies the open conversation as Markdown or JSON. The `exportConversation(format)` method returns the same content as text for `md` or `json`.
- `allowTemporaryChat` (default `false`): lets users start a temporary chat that is not saved to the history.

```razor
<ejs-aiassistview id="aiAssistView" allowConversationExport="true" allowTemporaryChat="true" promptRequest="onPromptRequest" created="onCreated"></ejs-aiassistview>
```

## Properties, Events and Methods

| Name | Kind | Type | Default | Description |
|------|------|------|---------|-------------|
| `showConversationHistory` | Property | `boolean` | `false` | Shows the history panel. |
| `conversationHistory` | Property | `ConversationModel[]` | `[]` | Earlier conversations. |
| `activeConversationId` | Property | `string` | - | Id of the open conversation. |
| `conversationStorage` | Property | `Memory \| LocalStorage \| Auto` | `Auto` | Where conversations are kept. |
| `persistenceAdapter` | Property | `PersistenceAdapter` | - | Own storage; replaces `conversationStorage`. |
| `allowConversationBranching` | Property | `boolean` | `true` | Lets users branch conversations. |
| `allowConversationExport` | Property | `boolean` | `false` | Shows the export menu. |
| `allowTemporaryChat` | Property | `boolean` | `false` | Lets users start a temporary chat. |
| `conversationChanged` | Event | `EmitType<ConversationEventArgs>` | - | Created, selected, deleted, renamed, pinned or archived. |
| `conversationSave` | Event | `EmitType<ConversationEventArgs>` | - | A conversation is stored. |
| `conversationsCleared` | Event | `EmitType<Object>` | - | All conversations deleted. |
| `conversationForked` | Event | `EmitType<ConversationEventArgs>` | - | A conversation is branched. |
| `createConversation()` | Method | `string` | - | Starts a new conversation. |
| `selectConversation(id)` | Method | `void` | - | Opens a conversation. |
| `deleteConversation(id)` | Method | `boolean` | - | Deletes a conversation. |
| `deleteAllConversations()` | Method | `void` | - | Deletes every conversation. |
| `forkConversation(messageId)` | Method | `string` | - | Branches the open conversation. |
| `getBranches()` | Method | `BranchInfo[]` | - | Lists the branches. |
| `openBranchList()` | Method | `void` | - | Opens the branch list. |
| `exportConversation(format)` | Method | `string` | - | Returns the conversation as `md` or `json`. |

## Default Behavior

- The panel is hidden; conversations are kept in `Auto` storage.
- Branching is enabled; export and temporary chat are off.

## Edge Cases and Restrictions

- `persistenceAdapter` replaces `conversationStorage`; setting both does not combine them.
- Temporary chats are not sent to `persistenceAdapter`.
- `deleteConversation` does not ask for confirmation; confirm in your own UI first when needed.
- `forkConversation` returns `null` when the conversation cannot be branched.

## Best Practices

- Store conversations in your database through `conversationSave` when users must keep history across devices.
- Set `conversationStorage="Memory"` for sensitive sessions that must not be kept in the browser.
- Use `activeConversationId` to restore the conversation the user had open.

## Limitations

- `conversationStorage` values are `Memory`, `LocalStorage` and `Auto`, as in the source enumeration.
- The UG describes an `allowConversationExport` menu with Markdown and JSON formats only.
