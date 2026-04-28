# tpl-voice-ai

**8AI Voice AI client template**

Base: [extrawest/vapi_personal_assistant_voice_agent](https://github.com/extrawest/vapi_personal_assistant_voice_agent)

## Stack
VAPI · ElevenLabs · FastAPI (Python) · n8n · Twilio WhatsApp

## New Client Setup
1. Use this template: `gh repo create client-[name]-voice --template cameronknowles-dotcom/tpl-voice-ai --private`
2. Fill in `CLAUDE.md` with client details
3. Create VAPI assistant in dashboard → paste ID into `vapi/assistant.yaml`
4. Configure n8n workflows in `workflows/`

## Structure
```
vapi/
  assistant.yaml     ← VAPI config (version controlled)
  prompts/
    system.md        ← system prompt (edit here)
workflows/
  post-call.json     ← n8n post-call handler
  booking.json       ← appointment booking
```
