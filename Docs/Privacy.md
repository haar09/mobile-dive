# Glidra privacy

Glidra is an independent iPhone app. This page covers the Glidra iPhone beta.


## Before you share

The app stores your pairing and sign-in credentials in the iPhone Keychain. The local VPN connects to developer services on this iPhone and can disconnect another VPN. The tap test works without signing in or sending your screen or voice to OpenAI.

If developer support is missing, the app downloads it from a community mirror on GitHub during setup. The setup screen says so before you start. GitHub receives the download request. If GitHub can’t be reached, jsDelivr’s copy of the same mirror receives it instead. The app checks the files and sends device identifiers to Apple to authorize installation.

If you turn on Speak replies, the app downloads its voice once from Hugging Face, which receives the download request. After that the voice works on your iPhone, and what it says isn’t sent to anyone.


## During a session

When you approve sharing, OpenAI receives your voice, any reply you write to Skydive, and the entire shared display, including notifications and anything you switch to. Sharing continues when you open Glidra, until you stop it. The app sends session and action feedback and receives instructions and answers directly. Glidra doesn't operate a media relay. The model can make mistakes. Stay present, avoid sensitive screens and stop with the sharing indicator before entering private information.

The independent sign-in may appear as Codex. Your account and service use are subject to [OpenAI’s privacy policy](https://openai.com/policies/privacy-policy/). See also [Apple’s privacy policy](https://www.apple.com/legal/privacy/) and [GitHub’s privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) and [jsDelivr’s privacy policy](https://www.jsdelivr.com/terms/privacy-policy).


## With OpenRouter

You can use OpenRouter instead of ChatGPT. During a call your voice then goes to ElevenLabs, and pictures of your entire screen go to the company that runs the model you picked, such as Anthropic, while it works on a request. Your words and the steps taken go with them. All of it passes through OpenRouter. Glidra asks OpenRouter to use only services for the model that don’t keep your data, unless you change that under Advanced. That request doesn’t cover speech. Your OpenRouter key stays in the iPhone Keychain and is sent only to OpenRouter. See [OpenRouter’s privacy policy](https://openrouter.ai/privacy) and [ElevenLabs’ privacy policy](https://elevenlabs.io/privacy-policy).


## With Local

You can use Local, an experimental AI that runs on your iPhone. Your voice, your screen and what it does stay on the iPhone during a call. If you ask for a website or a search, Safari opens it as usual. The model is downloaded once from GitHub, which receives the download request. Glidra keeps a log of what this AI heard, chose and typed on your iPhone, so you can look into a problem. It is sent to nobody. You can copy it as a debug report under Settings → Your AI → Local.


## Notifications

You can allow local notifications for answers and connection issues. Answer previews may show private information on your Lock Screen or appear in a shared screen. Use iPhone Settings → Notifications → Glidra to change previews or disable them. Glidra does not use a push server.


## On your phone

Glidra keeps local diagnostic data such as connection state, timing and action counts. Those records exclude microphone recordings, screenshots and, except for the Local log described above, typed text. Sign out in Settings to remove the saved session. To clear pairing, open Settings → Connection and choose Remove pairing. Revoke trust separately in Developer Mode and remove the VPN in iPhone Settings.


## Website and feedback

These pages have no analytics script or email signup. Hosting providers may receive your IP address and normal request data. Links to GitHub, Instagram and Buy Me a Coffee open third-party services with their own privacy policies.

Use TestFlight feedback for beta reports. For general questions, contact [@halukardaisilo on Instagram](https://www.instagram.com/halukardaisilo/). Never send pairing files, private screenshots, sign-in details or access tokens.
