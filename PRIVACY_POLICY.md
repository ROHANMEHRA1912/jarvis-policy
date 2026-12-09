# Privacy Policy for Jarvis

**Last updated:** December 8, 2026

This privacy policy explains what data Jarvis ("the App") accesses, how it is used, and where it is
stored. You must host this (or your own edited version of it) at a public URL before submitting to the
Microsoft Store - Partner Center requires a privacy policy link for any app that uses the microphone,
camera, or personal contacts, all three of which Jarvis can use.

**Fill in the bracketed placeholders below with your own details before publishing this.**

## Who this policy is for
Jarvis is developed by **Rohan & Taksh** ("we", "us"). Contact: **mr.rohanmehra19@gmail.com**.

## What Jarvis can access, and why

| Data / permission | Why Jarvis uses it | Where it goes |
|---|---|---|
| Microphone | To hear your spoken commands (optional - you can use text instead) | Sent to the AI provider (see below) only when processing a command; never recorded to a file unless you explicitly enroll a voice profile for voice-lock |
| Webcam | For "what do you see" / face recognition features - **only when you explicitly ask for it**, and continuous camera-watch mode specifically asks for your confirmation before it starts | Sent to the AI provider's vision model when you ask Jarvis to describe what it sees; face recognition data is stored only on your own PC |
| Screen contents | To read/describe what's on your screen when you ask, or during an explicit screen-watch session | Sent to the AI provider only when you ask Jarvis to look at or describe the screen |
| Phone (via USB/Wi-Fi debugging, optional) | To let you control your Android phone by voice (answer calls, send messages, open apps) - this is entirely opt-in and requires you to manually enable USB debugging on your own phone | Commands are sent directly from your PC to your own phone; nothing about your phone is sent anywhere else |
| Your typed/spoken requests | To generate a response | Sent to the configured third-party AI provider (OpenRouter, and the underlying model it routes to) to generate a reply. See their own privacy policy for how they handle that data: https://openrouter.ai/privacy |
| Your OpenRouter API key | To authenticate your own AI requests | Stored only in this PC's own operating-system credential store (Windows Credential Manager), never transmitted anywhere except directly to OpenRouter as part of your own requests, never included in the app itself |

## What is stored locally on your own PC (never uploaded anywhere by us)
- A log of recent errors, for the self-review/self-repair feature
- Your habit/usage patterns (which features you use and when), used only to make Jarvis's own suggestions
  more relevant to you
- Any macros, reminders, or notes you create
- Your voice profile, if you set up voice-lock (so Jarvis can tell your voice from someone else's)
- A face profile, only if you explicitly use the "learn my face" feature

None of the above local files are sent to us, sold, or shared with any third party. They exist only in
your own user folder on your own PC, and you can delete them at any time by deleting those files directly.

## Third-party services
Jarvis sends your commands/questions to **OpenRouter** (https://openrouter.ai), which in turn routes them
to the underlying AI model. We do not control, and are not responsible for, how OpenRouter or that
model provider retains or uses that data - please review their own privacy policies directly.

If you connect Jarvis to an optional local AI model (Ollama) running entirely on your own PC, nothing
leaves your machine for that path at all.

## Data we (the developer) collect ourselves
We do not collect any analytics, telemetry, or usage data ourselves. We have no server, and no access to
anything you say to Jarvis or anything stored on your PC. If this changes in a future version (for
example, adding crash reporting), this section will be updated to describe exactly what is collected.

## Children's privacy
Jarvis is not directed at children and we do not knowingly collect data from children.

## Changes to this policy
We may update this policy from time to time. The "Last updated" date at the top will reflect the most
recent change.

## Contact
Questions about this policy: **mr.rohanmehra19@gmail.com**
