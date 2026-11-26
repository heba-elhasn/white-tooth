# White Tooth 🦷

A bilingual (Arabic / English) landing page for **White Tooth Dental Clinic**, with a built-in **AI voice receptionist** that patients can talk to straight from the browser to book, cancel, or reschedule appointments.

## Features

- **Voice booking in the browser**: one tap starts a live call with the AI receptionist (Retell). It needs only a microphone; no app and no phone call.
- **Arabic & English**: RTL/LTR switching, with the chosen language saved between visits.
- **Phone-based patient lookup**: returning patients are recognized by phone number, and new patients just give their name.
- **Live availability**: the receptionist checks the doctors' schedule and books straight into the clinic calendar.
- **Responsive, light/dark theme**, with accessible focus states and reduced-motion support.
- **Single file**: plain HTML, CSS, and JS with no build step.

## How it works

```
Browser (index.html) ──► n8n webhook ──► Retell (creates web call) ──► AI agent
                                                    │
                                     n8n backend ◄──┘ (lookup, availability, booking)
                                          │
                                   Google Calendar
```

The page never holds an API key. It POSTs to an n8n webhook, which creates the Retell web call server-side and returns the access token.

## Configuration

Edit the `CONFIG` block at the bottom of `index.html`:

```js
const CONFIG = {
  webCallEndpoint: "https://<your-n8n-host>/webhook/white-tooth-web-call",
  agentId: "<your-retell-agent-id>"
};
```

If `webCallEndpoint` is empty, the page shows a "line not connected yet" message instead of starting a call.

## Run locally

```bash
npx serve .
# or
python3 -m http.server
```

Open the page over `localhost` or HTTPS, because browsers only allow microphone access in a secure context.

## Deployment

Deployed with **GitHub Pages** from the `main` branch.

## Before going live

The clinic details (address, phone, WhatsApp, hours) are **sample data**. Replace them with the clinic's real information, and remove the demo note in the *Hours & location* section.

---

Built by [Heba Elhasan](https://github.com/heba-elhasn).
