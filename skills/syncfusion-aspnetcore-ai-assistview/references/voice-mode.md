# Voice Mode in AI AssistView

## Table of Contents
- [Overview](#overview)
- [Enabling Voice Mode](#enabling-voice-mode)
- [Speech Settings](#speech-settings)
- [Starting and Stopping](#starting-and-stopping)
- [Tracking Voice Mode](#tracking-voice-mode)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Limitations](#limitations)

## Overview

Voice mode is a live voice conversation. The assistant listens, sends what the user said when they pause, answers aloud, and then listens again. It uses speech recognition and speech synthesis, and is started from a voice button in the prompt input. For speech recognition and speech synthesis on their own, see [Speech-to-Text](speech-to-text.md) and [Text-to-Speech](text-to-speech.md). The UG page is **Voice mode**.

## Enabling Voice Mode

`voiceSettings` configures voice mode. Its `enable` option shows the voice mode button in the prompt input; it is `false` by default.

```razor
@using Syncfusion.EJ2.InteractiveChat;

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <ejs-aiassistview id="aiAssistView"
                      voiceModeChange="onVoiceModeChange"
                      promptRequest="onPromptRequest"
                      created="onCreated">
        <e-aiassistview-voicesettings enable="true" language="en-US" speechRate="1" speechPitch="1" silenceTimeout="1200" allowBargeIn="false"></e-aiassistview-voicesettings>
    </ejs-aiassistview>
</div>

<script>
    var assistObj;
    function onCreated() {
        assistObj = this;
    }
    function onVoiceModeChange(args) {
        console.log('Voice mode active:', args.payload.active);
    }
</script>
```

## Speech Settings

| Option | Default | Description |
|--------|---------|-------------|
| `language` | `''` | Language of recognition and speech, as a BCP 47 code. An empty value uses the browser language. |
| `speechRate` | `1` | Speech rate, from 0.1 to 10. |
| `speechPitch` | `1` | Speech pitch, from 0 to 2. |
| `voiceName` | `''` | Name of the `speechSynthesis` voice. An empty value uses the default voice of the language. |
| `silenceTimeout` | `1200` | Pause in milliseconds after which what the user said is sent. |
| `allowBargeIn` | `false` | Whether speaking while the assistant talks interrupts it. Use with headphones. |
| `adapter` | `null` | A custom speech adapter, for example for a realtime speech service. When `null`, the browser's Web Speech API is used. |

## Starting and Stopping

The `startVoiceMode()` method starts a voice conversation, and `stopVoiceMode()` ends it. Users can also start and stop it from the voice button.

```razor
<button onclick="assistObj.startVoiceMode()">Start voice</button>
<button onclick="assistObj.stopVoiceMode()">Stop voice</button>
```

## Tracking Voice Mode

The `voiceModeChange` event fires when voice mode starts or ends. Its `args.payload.active` flag tells whether voice mode is active.

## Properties, Events and Methods

| Name | Kind | Type | Default | Description |
|------|------|------|---------|-------------|
| `voiceSettings` | Property | `VoiceSettings` | - | Voice mode options, including `enable`. |
| `voiceSettings.enable` | Property | `boolean` | `false` | Shows the voice mode button. |
| `startVoiceMode()` | Method | `void` | - | Starts a voice conversation. |
| `stopVoiceMode()` | Method | `void` | - | Ends a voice conversation. |
| `voiceModeChange` | Event | `EmitType<AssistEventArgs>` | - | Voice mode started or ended (`payload.active`). |

## Default Behavior

- The voice button is hidden until `voiceSettings.enable` is `true`.
- Speech uses the browser's Web Speech API unless `adapter` is set.

## Edge Cases and Restrictions

- Speech recognition and synthesis depend on the browser; check the browser support of the Web Speech API.
- `allowBargeIn` is meant for use with headphones, as the UG states.

## Best Practices

- Keep `allowBargeIn` at `false` unless users wear headphones.
- Use an `adapter` when the browser's speech support is not enough for your users.
- Call `stopVoiceMode()` when the user leaves the screen that hosts the control.

## Limitations

- The source declares the speech options on `VoiceSettings`; the table above is the UG list of those options.
- `voiceName` and `adapter` are declared in the source; their values depend on the browser voices or the adapter you supply.
