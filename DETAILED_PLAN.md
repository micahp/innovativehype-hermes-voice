# Hermes Voice - Detailed Implementation Plan

## Goal
Create a voice-first conversation UI extending the google-ai-edge/gallery app, matching offline.ai's 3-screen design pattern.

## Existing Infrastructure to Leverage

### Gallery App Capabilities
1. **LlmChatScreen** (Android/src/app/src/main/java/.../llmchat/)
   - Chat UI with MessageInputText, ChatPanel, ChatViewModel
   - Audio Scribe STT (LLM_ASK_AUDIO task)
   - Message bubbles, chat history

2. **Audio Scribe STT Pipeline**
   - AudioRecorderPanel.kt - captures mic input
   - LLM_ASK_AUDIO task handles speech-to-text
   - Uses on-device STT models

3. **Backend Infrastructure**
   - Gemma 4 on-device LLM
   - Sherpa-ONNX integration for ML models
   - HuggingFace model downloading

## Offline.ai 3-Screen Pattern (from lmstudio.ai screenshot)

Based on analysis of offline.ai design:
1. **Voice Home** - List of recent conversations, "New Voice Chat" button
2. **Active Voice Chat** - Full-screen chat with prominent voice record button, voice visualizer
3. **Voice Controls** - Tap mic button opens modal with options (voice recording, text input)

## Implementation Strategy

### Phase 1: Create Voice Home Screen
**New File**: Android/src/app/src/main/java/com/google/ai/edge/gallery/ui/voice/VoiceHomeScreen.kt

- List of voice conversations (from local history or database)
- "Start New Voice Chat" button
- Navigation to VoiceChatScreen
- Reuse Navigation component from gallery app

### Phase 2: Voice Chat Screen
**New File**: Android/src/app/src/main/java/com/google/ai/edge/gallery/ui/voice/VoiceChatScreen.kt

Key components:
1. **VoiceVisualizer.kt** - Animated visualization during listening/recording
2. **VoiceControls.kt** - Large mic button, conversation history toggle
3. **VoiceMessageBubble.kt** - Message bubbles with play/pause controls for TTS

Features:
- Full-screen chat with message history
- Prominent microphone button at bottom
- Tap to listen (STT)
- Auto-play TTS responses
- Visual feedback during voice activity

### Phase 3: TTS Integration
**New File**: Android/src/app/src/main/java/com/google/ai/edge/gallery/ui/voice/KokoRtoTTS.kt

- Integrate Kokoro-82M model via Sherpa-ONNX
- TTS configuration for on-device inference
- Audio playback integration with existing AudioPlaybackPanel

### Phase 4: Voice Conversation Manager
**New File**: Android/src/app/src/main/java/com/google/ai/edge/gallery/ui/voice/VoiceConversationManager.kt

- Manages voice conversation state
- Handles wake word detection (optional)
- Coordinates STT → LLM → TTS pipeline
- Maintains conversation history

### Phase 5: Navigation Integration
**New File**: Android/src/app/src/main/java/com/google/ai/edge/gallery/ui/navigation/VoiceNavGraph.kt

- Add voice nav route to existing Navigation Graph
- Register LLM_VOICE_CHAT task in BuiltInTaskId
- Add voice task icon and description to home screen

## File Structure

```
Android/src/app/src/main/java/com/google/ai/edge/gallery/ui/voice/
├── VoiceHomeScreen.kt              # List conversations, start new
├── VoiceChatScreen.kt              # Active voice conversation
├── VoiceMessageBubble.kt           # Voice-first message display
├── VoiceVisualizer.kt              # Animated wave/visual feedback
├── VoiceControls.kt                # Mic button, controls
├── KokoroTTS.kt                    # Kokoro-82M TTS via Sherpa-ONNX
├── VoiceConversationManager.kt     # Pipeline coordinator
└── VoiceConversation.kt            # Data model for voice conversations

Android/src/app/src/main/java/com/google/ai/edge/gallery/ui/voice/model/
├── VoiceMessage.kt                 # Message with text + audio
└── VoiceConversationHistory.kt     # History persistence
```

## Model Integration

### Kokoro-82M TTS
- Lightweight (82M params), high-quality TTS
- Available on HuggingFace
- Compatible with Sherpa-ONNX
- On-device inference, works offline

### Audio Scribe STT
- Already integrated: LLM_ASK_AUDIO task
- Uses on-device speech models
- Transcribe spoken input → text
- Supports translation

### Gemma LLM
- On-device LLM responses
- Already working in Chat UI
- Can be reused via existing ChatViewModel

## Key Modifications to Gallery Code

1. **Extend BuiltInTaskId.kt**
   - Add const val LLM_VOICE_CHAT = "voice_chat"

2. **Update GalleryNavGraph.kt**
   - Add voice route to navigation graph
   - Point to VoiceHomeScreen

3. **Extend HomeScreen.kt**
   - Add voice task tile with microphone icon
   - Register VoiceNavigation in task list

4. **Create Task Registration Module**
   - VoiceChatTaskModule.kt (similar to LlmChatTaskModule.kt)
   - Defines task metadata, available models

## Testing Strategy

1. **Voice Recording Test**
   - Verify mic recording works
   - Check amplitude visualization

2. **STT Accuracy Test**
   - Test Audio Scribe transcription
   - Verify text output matches spoken words

3. **TTS Quality Test**
   - Test Kokoro-82M audio generation
   - Verify natural-sounding speech

4. **End-to-End Flow**
   - Record → Transcribe → Generate → Speak
   - Test entire voice loop
   - Verify conversation history

## Branch Strategy

**Feature Branch**: `feature/t-787560ee-voice`
**Target Branch**: `develop`
**Repo**: `github.com/micahp/gallery` (fork of google-ai-edge/gallery)

## Next Steps

1. Create feature branch from develop
2. Add new voice UI files
3. Modify existing files to integrate voice nav
4. Add Kokoro TTS dependency
5. Test voice functionality
6. Commit changes
7. Push to remote
8. Create PR against develop

## References

- Gallery app source: /Users/micah/.hermes/code/gallery
- Kokoro TTS: https://huggingface.co/hexgrad/Kokoro-82M
- Sherpa-ONNX: https://github.com/k2-fsa/sherpa-onnx
- Offline.ai UI: https://lmstudio.ai/assets/marketing/blog/locally.webp
