# Ask AI

A Chrome extension that answers questions about the page or YouTube video you're on, using the AI model built into your browser. Your data stays with you.

## What it does

- **Page Q&A.** Ask anything about the article, post, or page you're reading.
- **YouTube Q&A.** Ask about a video: answers are based on the captions, no watching required.
- **Page-aware suggestions.** Starter questions adapt to the kind of page you're on.

Answers come from Chrome's built-in Gemini Nano. No API keys and no account.

## Who it's for

Anyone who wants quick answers about what they're reading or watching, without sending every page they visit to a third-party server. If you've tried browser-based AI assistants and uninstalled them once you noticed the privacy policy, this is the same shape of tool with the privacy problem removed.

## How to get it

Install it from the [Chrome Web Store](https://chromewebstore.google.com/detail/ask-ai/ijppmdedkjcpicffbinafhegdmkfdeff).

Or load it as an unpacked extension, see below.

## Run it locally

You'll need Chrome 138 or newer with Gemini Nano enabled. One-time Chrome setup:

1. Visit `chrome://flags/#optimization-guide-on-device-model` and set it to **Enabled BypassPerfRequirement**.
2. Restart Chrome.
3. Visit `chrome://components` and find **Optimization Guide On Device Model**. Click **Check for update** and wait for it to download.

Then load the extension:

1. Clone this repo: `git clone https://github.com/Josh-Approved/ask-ai.git`
2. Open `chrome://extensions`, turn on **Developer mode**.
3. Click **Load unpacked** and select the `ask-ai` folder.
4. Pin the extension and click its icon on any page.

## Privacy

Your data stays with you. Your question and the page's text are processed by the AI model built into Chrome and are never sent to us. On a YouTube video, the extension asks YouTube for the captions. The extension itself saves nothing. See [PRIVACY.md](PRIVACY.md) for the rest.

## License

MIT, see [LICENSE](LICENSE).

## Feedback

Email [feedback@joshapproved.com](mailto:feedback@joshapproved.com) with bugs, feature requests, or anything else.
