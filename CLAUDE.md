# [CLIENT NAME] — Voice AI Project

## Client
- Business: [CLIENT BUSINESS NAME]
- Industry: [dentist / plumber / HVAC / GP / other]
- Location: [CITY, COUNTRY]
- Phone number for VAPI: [+27...]
- Contact: [NAME — EMAIL]

## What the Voice Agent Does
[Describe the agent's job — e.g. "Answer missed calls, collect caller name+number+reason, book appointment in Calendly, send WhatsApp confirmation"]

## VAPI Configuration
- Assistant ID: [paste after creation]
- Phone number ID: [paste after provisioning]
- Voice: ElevenLabs — [voice name / ID]
- Max call duration: [5 mins]
- Background sound: [office / none]

## System Prompt Context
- Business name: [CLIENT BUSINESS NAME]
- Business hours: [Mon-Fri 8am-5pm SAST]
- Services offered: [list]
- Booking link / method: [Calendly URL / call back / WhatsApp]
- Out-of-hours message: [what to say if called after hours]

## n8n Workflows Required
- [ ] Post-call webhook handler (receives VAPI call summary)
- [ ] Appointment booking (Calendly / Google Calendar)
- [ ] WhatsApp confirmation (Twilio)
- [ ] Lead capture to Google Sheets / Supabase

## Reference Implementations
- ~/dev/tools/vapi-examples/ — official VAPI SDK patterns
- ~/dev/tools/vapi-agent/ — FastAPI backend boilerplate (fork this)

## Twilio / Messaging
- WhatsApp number: [+27...]
- Twilio Account SID: in .env
- n8n webhook URL: [localhost:5678/webhook/...]

## Testing
- Test number to call: [Cameron's number]
- Test script: [what to say to trigger each flow]

## Notes for Claude Code
- VAPI config as YAML in vapi/assistant.yaml (version controlled)
- System prompt in vapi/prompts/system.md (edit here, not in VAPI dashboard)
- n8n workflows exported to workflows/ directory
- Never store API keys in code — .env only
