# Echo Cancellation in Real-Time Voice Conversations

## Overview

Effective echo cancellation in iOS requires using the **Voice Processing I/O AudioUnit** (`kAudioUnitSubType_VoiceProcessingIO`). This specialized AudioUnit provides:

- **Automatic Echo Cancellation (AEC)** - Removes audio playback from microphone input
- **Automatic Gain Control (AGC)** - Normalizes voice levels
- **Voice Processing Optimizations** - Built-in algorithms for speech clarity
- **Full-Duplex Support** - Handles simultaneous input/output properly

## Critical Component: Voice Processing I/O AudioUnit

```swift
var componentDesc = AudioComponentDescription(
    componentType: kAudioUnitType_Output,
    componentSubType: kAudioUnitSubType_VoiceProcessingIO,  // ⭐ KEY FOR ECHO CANCELLATION
    componentManufacturer: kAudioUnitManufacturer_Apple,
    componentFlags: 0,
    componentFlagsMask: 0
)

guard let component = AudioComponentFindNext(nil, &componentDesc) else {
    throw AudioError.componentNotFound
}

var audioUnit: AudioUnit?
let status = AudioComponentInstanceNew(component, &audioUnit)
guard status == noErr else {
    throw AudioError.failedToCreate
}
```

## AVAudioSession Configuration

The audio session must be configured for two-way communication **before** creating the AudioUnit:

```swift
let audioSession = AVAudioSession.sharedInstance()

// Critical: Use .voiceChat mode for optimal echo cancellation
try audioSession.setCategory(
    .playAndRecord,
    mode: .voiceChat,  // Enables echo cancellation optimizations
    options: [.defaultToSpeaker, .allowBluetooth]
)

try audioSession.setActive(true)
```

**Why `.voiceChat` mode matters:**
- Automatically configures system audio processing for VoIP calls
- Enables the most aggressive echo cancellation algorithms
- Optimizes latency for real-time conversation
- Handles routing changes (speaker/headphones/Bluetooth) appropriately

## Audio Format Specification

Use 16-bit PCM mono audio at 24kHz for optimal voice quality and performance:

```swift
var audioFormat = AudioStreamBasicDescription(
    mSampleRate: 24000,           // 24 kHz - optimal for voice
    mFormatID: kAudioFormatLinearPCM,
    mFormatFlags: kAudioFormatFlagIsSignedInteger | kAudioFormatFlagIsPacked,
    mBytesPerPacket: 2,           // 16-bit = 2 bytes
    mFramesPerPacket: 1,
    mBytesPerFrame: 2,
    mChannelsPerFrame: 1,         // Mono channel
    mBitsPerChannel: 16,          // 16-bit depth
    mReserved: 0
)
```

**Format rationale:**
- **24 kHz sample rate** - Captures full speech frequency range (up to 12 kHz) without excessive bandwidth
- **16-bit depth** - Standard for voice, balances quality and data size
- **Mono channel** - Voice doesn't need stereo; reduces data by 50%
- **Linear PCM** - Uncompressed format for real-time processing without codec latency

## AudioUnit Architecture for Echo Cancellation

### How Echo Cancellation Works

The VoiceProcessingIO performs echo cancellation by:

1. **Monitoring output** - Tracks what audio is being played through speakers
2. **Capturing input** - Records microphone input including echo
3. **Subtracting echo** - Uses adaptive filters to remove played audio from captured input
4. **Outputting clean audio** - Only the user's voice passes through

### Correct vs Incorrect Architecture

**❌ INCORRECT (Echo Present):**
```
┌─────────────────────────────────────┐
│ VoiceProcessingIO AudioUnit         │
│ (Created but not used)              │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ AVAudioEngine.inputNode             │
│   ↓ installTap()                    │
│   ↓ (No echo cancellation)          │
│   → Process raw microphone input    │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ AVAudioPlayerNode                   │
│   → Speaker output                  │
│   → (This audio echoes back!)       │
└─────────────────────────────────────┘
```

**Problem:** The VoiceProcessingIO never processes the audio, so echo cancellation doesn't happen.

**✅ CORRECT (Echo Removed):**
```
┌──────────────────────────────────────────┐
│ VoiceProcessingIO AudioUnit              │
│                                          │
│  Input Bus (1)          Output Bus (0)   │
│      ↓                       ↑           │
│  Microphone             Speaker          │
│      ↓                       ↑           │
│  [Echo Cancellation Engine]              │
│      ↓                                   │
│  Clean audio output                      │
└──────────────────────────────────────────┘
```

**Solution:** Both input and output must flow through the same AudioUnit so it can perform echo cancellation.

## Full AudioUnit Setup

### 1. Enable Input and Output Buses

```swift
// Enable input (microphone) on bus 1
var enableInput: UInt32 = 1
AudioUnitSetProperty(
    audioUnit,
    kAudioOutputUnitProperty_EnableIO,
    kAudioUnitScope_Input,
    1, // input bus
    &enableInput,
    UInt32(MemoryLayout<UInt32>.size)
)

// Enable output (speaker) on bus 0
var enableOutput: UInt32 = 1
AudioUnitSetProperty(
    audioUnit,
    kAudioOutputUnitProperty_EnableIO,
    kAudioUnitScope_Output,
    0, // output bus
    &enableOutput,
    UInt32(MemoryLayout<UInt32>.size)
)
```

### 2. Set Audio Format on Both Buses

```swift
// Set format for input bus (what comes FROM the microphone)
AudioUnitSetProperty(
    audioUnit,
    kAudioUnitProperty_StreamFormat,
    kAudioUnitScope_Output,  // Output scope of input bus
    1, // input bus
    &audioFormat,
    UInt32(MemoryLayout<AudioStreamBasicDescription>.size)
)

// Set format for output bus (what goes TO the speaker)
AudioUnitSetProperty(
    audioUnit,
    kAudioUnitProperty_StreamFormat,
    kAudioUnitScope_Input,  // Input scope of output bus
    0, // output bus
    &audioFormat,
    UInt32(MemoryLayout<AudioStreamBasicDescription>.size)
)
```

### 3. Set Up Input Render Callback

The render callback receives microphone input with echo already removed:

```swift
let inputRenderCallback: AURenderCallback = {
    (inRefCon, ioActionFlags, inTimeStamp, inBusNumber, inNumberFrames, ioData) -> OSStatus in

    guard let refCon = inRefCon else { return noErr }
    let manager = Unmanaged<YourAudioManager>.fromOpaque(refCon).takeUnretainedValue()

    // Allocate buffer to receive audio
    var bufferList = AudioBufferList(
        mNumberBuffers: 1,
        mBuffers: AudioBuffer(
            mNumberChannels: 1,
            mDataByteSize: inNumberFrames * 2, // 16-bit = 2 bytes per frame
            mData: nil
        )
    )

    // Pull audio from the AudioUnit
    let status = AudioUnitRender(
        manager.audioUnit,
        ioActionFlags,
        inTimeStamp,
        1, // input bus
        inNumberFrames,
        &bufferList
    )

    guard status == noErr, let data = bufferList.mBuffers.mData else {
        return status
    }

    // Convert raw bytes to Int16 array
    let int16Pointer = data.bindMemory(to: Int16.self, capacity: Int(inNumberFrames))
    let int16Buffer = Array(UnsafeBufferPointer(start: int16Pointer, count: Int(inNumberFrames)))

    // Process the clean audio (echo already removed!)
    manager.processCleanAudio(int16Buffer)

    return noErr
}

// Register the callback
var callbackStruct = AURenderCallbackStruct(
    inputProc: inputRenderCallback,
    inputProcRefCon: Unmanaged.passUnretained(self).toOpaque()
)

AudioUnitSetProperty(
    audioUnit,
    kAudioOutputUnitProperty_SetInputCallback,
    kAudioUnitScope_Global,
    1, // input bus
    &callbackStruct,
    UInt32(MemoryLayout<AURenderCallbackStruct>.size)
)
```

### 4. Set Up Output Render Callback

To feed audio for playback (and echo cancellation reference):

```swift
let outputRenderCallback: AURenderCallback = {
    (inRefCon, ioActionFlags, inTimeStamp, inBusNumber, inNumberFrames, ioData) -> OSStatus in

    guard let refCon = inRefCon else { return noErr }
    let manager = Unmanaged<YourAudioManager>.fromOpaque(refCon).takeUnretainedValue()

    guard let ioData = ioData else { return noErr }

    // Get audio data to play
    let audioData = manager.getNextAudioForPlayback(frameCount: Int(inNumberFrames))

    let bufferPointer = UnsafeMutableAudioBufferListPointer(ioData)
    for buffer in bufferPointer {
        let dest = buffer.mData?.bindMemory(to: Int16.self, capacity: Int(inNumberFrames))
        audioData.withUnsafeBytes { srcBytes in
            let src = srcBytes.bindMemory(to: Int16.self)
            dest?.assign(from: src.baseAddress!, count: Int(inNumberFrames))
        }
    }

    return noErr
}

// Register output callback
var outputCallbackStruct = AURenderCallbackStruct(
    inputProc: outputRenderCallback,
    inputProcRefCon: Unmanaged.passUnretained(self).toOpaque()
)

AudioUnitSetProperty(
    audioUnit,
    kAudioUnitProperty_SetRenderCallback,
    kAudioUnitScope_Input,
    0, // output bus
    &outputCallbackStruct,
    UInt32(MemoryLayout<AURenderCallbackStruct>.size)
)
```

### 5. Initialize and Start

```swift
// Initialize the AudioUnit
var status = AudioUnitInitialize(audioUnit)
guard status == noErr else {
    throw AudioError.initializationFailed
}

// Start audio processing
status = AudioOutputUnitStart(audioUnit)
guard status == noErr else {
    throw AudioError.startFailed
}
```

### 6. Cleanup

```swift
func stop() {
    guard let audioUnit = audioUnit else { return }

    AudioOutputUnitStop(audioUnit)
    AudioUnitUninitialize(audioUnit)
    AudioComponentInstanceDispose(audioUnit)

    self.audioUnit = nil
}
```

## Common Pitfalls

### ❌ Using AVAudioEngine.inputNode.installTap()

```swift
// This BYPASSES echo cancellation!
audioEngine.inputNode.installTap(onBus: 0, bufferSize: 4096, format: format) { buffer, _ in
    // This audio contains echo because VoiceProcessingIO never processed it
    self.processAudio(buffer)
}
```

**Problem:** The tap captures raw microphone input before the VoiceProcessingIO can remove echo.

### ❌ Creating AudioUnit but Not Using It

```swift
// Creating the AudioUnit...
let audioUnit = createVoiceProcessingIO()

// But then using AVAudioEngine for actual audio
audioEngine.inputNode.installTap(...)  // Wrong!
```

**Problem:** The AudioUnit sits idle while audio flows through a different path without echo cancellation.

### ❌ Using Separate Paths for Input and Output

```swift
// Input via AudioUnit
audioUnit.input -> processInput()

// Output via AVAudioPlayerNode
playerNode.play()  // Wrong!
```

**Problem:** Echo cancellation requires both input and output to flow through the same AudioUnit so it can use output as a reference signal.

## Best Practices Checklist

For effective echo cancellation, ensure:

- ✅ Use `kAudioUnitSubType_VoiceProcessingIO` (not RemoteIO)
- ✅ Configure AVAudioSession with `.voiceChat` mode
- ✅ Enable both input (bus 1) and output (bus 0) on the AudioUnit
- ✅ Set audio format on both buses
- ✅ Use render callbacks for both input and output
- ✅ Route ALL audio (input and output) through the AudioUnit
- ✅ Initialize and start the AudioUnit before use
- ✅ Avoid mixing AVAudioEngine taps with AudioUnit processing
- ✅ Keep audio format consistent (typically 24kHz, 16-bit, mono)
- ✅ Handle session interruptions and route changes

## Current Implementation Analysis

### What's Working in [Conversation.swift](../src/Conversation.swift)

Lines 224-254 correctly:
- Create the VoiceProcessingIO AudioUnit
- Enable both input and output buses
- Use `.voiceChat` AVAudioSession mode

### Critical Issue

Lines 194-196 use AVAudioEngine tap:
```swift
audioEngine.inputNode.installTap(onBus: 0, bufferSize: 4096,
    format: audioEngine.inputNode.outputFormat(forBus: 0)) { buffer, _ in
    self?.processAudioBufferFromUser(buffer: buffer)
}
```

**This bypasses the VoiceProcessingIO completely**, rendering its echo cancellation ineffective.

### Solution Required

Replace the AVAudioEngine tap approach with AudioUnit render callbacks that:
1. Receive microphone input via the VoiceProcessingIO input callback
2. Feed speaker output via the VoiceProcessingIO output callback
3. Allow the AudioUnit to perform echo cancellation using both signals

## References

- **Reference Implementation**: [RecordAudioManager.swift](https://github.com/fuwei007/AIChatBotiOSSDK/blob/main/Example/AIChatBotiOSSDK/Model-WebSocket/RecordAudio/RecordAudioManager.swift)
- **Apple Documentation**: [Audio Unit Processing Graph](https://developer.apple.com/documentation/audiotoolbox/audio_unit_processing_graph_services)
- **WWDC Sessions**: Search for "Voice Processing" and "Audio Unit" sessions

## Key Takeaway

**Echo cancellation only works when both input and output audio flow through the VoiceProcessingIO AudioUnit.** Using AVAudioEngine taps or separate audio paths breaks the echo cancellation because the AudioUnit cannot compare what's being played with what's being captured.
