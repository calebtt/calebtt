# Hi, I'm Caleb

Software engineer in the Nashville area (Mount Juliet, TN). I write C++, C#, Python, and Java, and I build systems that can run on-device and keep user data off the cloud when it does not need to be there.

## VOS

**[VOS](https://github.com/calebtt/vos)** is a privacy-focused agent OS layer on GrapheneOS. You talk, and the agent can operate the phone — apps, settings, messages, and audio — with a strict split between a networked planner and a privileged actuator that has no `INTERNET` permission. It is public, pre-1.0, and experimental.

## Local AI research

The center of this work is a graphical [Local AI Launcher](https://github.com/calebtt/local-ai-v100-3060-stack) that pairs each model with its own custom inference engine build, launches it, and updates the matching OpenCode profile. It can also swap in ComfyUI so only one stack uses the GPUs at a time.

I use that setup for small on-desktop ML experiments and local coding agents, including work on whether continued training of small open models on math data changes general capability.

## Music

I also dabble in music production, generating darkwave, goth-pop, and dark-pop locally with AI models on my desktop.

## Voice agents and telephony

- **[pbx-voice](https://github.com/calebtt/pbx-voice)**: a daemon that places phone calls for AI agents through your own SIP PBX. It handles wake-up alarms, spoken messages, and short goal-driven conversations, and agents request calls over MCP.
- **[SipBotLib](https://github.com/calebtt/SipBotLib)**: a headless SIP library for .NET, built on SIPSorcery, with a `sipbot` CLI for agents. It can register, answer, dial, transfer, send DTMF, and stream PCM audio.
- **[SipBotOpen](https://github.com/calebtt/SipBotOpen)**: a voice agent that answers incoming calls as a PBX extension. It runs speech-to-text and text-to-speech locally and uses an LLM with tool calling.
- **[MinimalSileroVad](https://github.com/calebtt/MinimalSileroVad)**: voice activity detection and speech segmentation for .NET, using the Silero VAD model (V4 and V5) on ONNX Runtime. It works with 8 kHz and 16 kHz audio.
- **[clean-speech](https://github.com/calebtt/clean-speech)**: a Linux microphone cleanup daemon. It cancels echo from system playback, suppresses noise, gates on speech, and publishes the result as a virtual microphone.
- **[MinimalDiarization](https://github.com/calebtt/MinimalDiarization)**: speaker diarization for .NET on ONNX Runtime, with experimental preprocessing for picking out voice commands in noisy rooms.
- **[MinimalVoiceAgent](https://github.com/calebtt/MinimalVoiceAgent)**: a minimal voice agent with tool calling, local speech-to-text and text-to-speech, and Grok over the xAI API.

## Model fine-tuning and inference

- **[MinimalTextClassifier](https://github.com/calebtt/MinimalTextClassifier)**: a binary text classifier for .NET on ONNX Runtime, with Python scripts for fine-tuning DeBERTa on your own data.
- **[youtube_skip_button_fine_tuned_yolo](https://github.com/calebtt/youtube_skip_button_fine_tuned_yolo)**: a fine-tuned YOLO11 model that detects YouTube "Skip ad" buttons, plus the data collection and training scripts.

Models are published on [Hugging Face](https://huggingface.co/calebt9990).

## C++

- **[XMapLib](https://github.com/calebtt/XMapLib)**: maps Xbox controller input to keyboard and mouse input on Windows, with rebindable keys and adjustable mouse sensitivity.
- **[impcool_sol](https://github.com/calebtt/impcool_sol)**: a thread pool for long-running tasks that uses immutability to keep the implementation simple.
- **[StreamToActionTranslator](https://github.com/calebtt/StreamToActionTranslator)**: the XMapLib keyboard core as a C++23 CMake library that turns an input stream into function calls, with unit tests.

## Stack

- **Languages:** C++, C#, Python, Java, Kotlin
- **AI / ML:** llama.cpp, ONNX Runtime, DeBERTa, YOLO11, Silero VAD, local speech-to-text and text-to-speech
- **Platforms:** .NET, Android / GrapheneOS, Linux (GTK), SIP / PBX
- **Systems:** multithreading, input simulation, REST, WebSockets

## Contact

Email is the best way to reach me.
