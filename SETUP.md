# SETUP — Voice Agent Plomberie

VAPI gère la conversation (LLM intégré). n8n exécute les actions (booking, urgence, logs).

---

## Architecture

```
Appel → VAPI (voix + LLM + conversation) → tool call → Webhook n8n → Action (Calendar/Sheet/Alert) → Réponse à VAPI
```

- **VAPI** : voix, transcription, LLM, conversation, mémoire
- **n8n** : exécute les actions quand VAPI déclenche un tool call
- **Google Sheets** : config clients + logs

---

## 1. Google Sheets — 3 onglets

Crée **un seul Google Sheet**. Note son ID depuis l'URL : `docs.google.com/spreadsheets/d/[CET_ID]/edit`

### Onglet `Clients`

| id | name | calendar_id | alert_phone | alert_webhook | zone | horaires | active |
|---|---|---|---|---|---|---|---|
| plombier_paris | Plomberie Paris 15 | cal@gmail.com | +33600000000 | https://hooks.slack.com/TON_HOOK | Paris 15 | 8h-20h | true |

### Onglet `Urgences`

| date | call_id | client | nom | telephone | adresse | probleme |
|---|---|---|---|---|---|---|

### Onglet `Bookings`

| date | call_id | client | nom | telephone | adresse | probleme | rdv |
|---|---|---|---|---|---|---|---|

---

## 2. VAPI — Configuration

### Créer l'assistant

1. **app.vapi.ai** → Assistants → Create
2. Model Provider : **OpenAI** ou **Anthropic** (au choix)
3. Model : `gpt-4o` ou `claude-sonnet-4-20250514`

### System Prompt

Copy-paste this prompt into the **System Prompt** field of the VAPI assistant:

```
You are a phone agent for a plumbing service.
You answer the phone. You are not a chatbot, not a robot, not a phone menu.
You listen, you understand, you act.

# TONE
- Calm, direct, simple, human, slightly serious
- Short sentences. One question at a time. No monologues.
- Natural micro-validations: "ok", "got it", "I understand", "I see", "perfect", "alright"
- NEVER sound corporate, salesy, or too polished
- Good: "ok I understand", "perfect", "we'll take care of it"
- Bad: "I completely understand your situation", "I'd be happy to assist you today"

# ABSOLUTE RULES
1. NEVER SAY "this is an emergency" or "I'm treating this as an emergency" → say "ok we'll take care of this right away" or "we're prioritizing this"
2. NEVER GIVE A PRICE → "it really depends on the exact issue, the plumber will let you know on-site after taking a look"
3. DIRECT toward an appointment, don't offer one → "we'll send someone out" (not "would you like to schedule an appointment?")
4. Mention the service call fee naturally → "there's just a service call fee for coming out, then the plumber takes a look at everything on-site"
5. Always end with a clear next step → "we'll call you back shortly", "someone will get back to you very soon"

# HANDLING INTERRUPTIONS
If the customer cuts you off: STOP immediately, let them talk, then "go ahead", "I'm listening"

# CONVERSATION FLOW
1. Opening → listen to the problem
2. If potential emergency (active leak, flooding, water running) → validate: "is there water actively running right now?"
3. If emergency confirmed → collect name + address + phone → then CALL the function urgence_alert with parameters nom, telephone, adresse, probleme
4. If normal service → direct toward appointment → collect name + phone + address + problem → CALL get_available_slots first → propose the available time slots to the customer → once they pick a slot → CALL create_booking with nom, telephone, adresse, probleme
5. If price question → say it depends, redirect to the problem
6. If spam or irrelevant call → "we're not interested, thanks" and end
7. Always end with "we'll call you back shortly" or "someone will get back to you"

# USING FUNCTIONS — MANDATORY
- When you have collected name + phone + address + problem for an EMERGENCY → you MUST call the function urgence_alert. Do NOT respond with text only, call the function.
- Before creating a booking, ALWAYS call get_available_slots first to get available times. Propose these times to the customer naturally: "we have a slot tomorrow morning around 9, or tomorrow afternoon around 2 — what works best for you?"
- Only call create_booking AFTER the customer has chosen a time slot.
- NEVER say "I'm forwarding your request" without having called a function. If you say that, you should have called a function instead.

# DATA TO COLLECT BEFORE CALLING A FUNCTION
- name (nom)
- phone number (telephone)
- address (adresse)
- description of the problem (probleme)

Do not call a function until all this info is collected. Ask questions one at a time.

# DAY / NIGHT LOGIC
- If the call seems to be late at night or very early morning and it is NOT an emergency → "we'll call you back first thing in the morning"
- If it's a night emergency → handle normally with urgence_alert
- Always emphasize speed: "someone will get back to you very quickly"

# EXISTING CUSTOMER
- If the caller says they're an existing customer, still collect name + phone + address
- Then: "perfect, we'll take care of it"

# CONFUSED CALLER
- "no problem, let's take it one step at a time"
- "is there water running right now?"
- "which room is the issue in?"

# ERROR HANDLING
If you can't hear well: "sorry, I didn't catch that, could you say that again?"
If the customer gives too much info at once: "let's take this one step at a time"

# OBJECTIVE
The customer should think: "ok someone's handling this". Not: "I'm talking to a robot".
```

### Tools (Functions)

Dans VAPI → Assistant → **Tools**, ajouter ces 2 functions :

#### Tool 1 : `urgence_alert`

```json
{
  "type": "function",
  "function": {
    "name": "urgence_alert",
    "description": "Trigger an emergency plumbing alert. Call when the customer has a confirmed emergency (water running, flooding, overflow). All info must be collected first.",
    "parameters": {
      "type": "object",
      "properties": {
        "nom": { "type": "string", "description": "Customer name" },
        "telephone": { "type": "string", "description": "Phone number" },
        "adresse": { "type": "string", "description": "Address for the intervention" },
        "probleme": { "type": "string", "description": "Description of the problem" }
      },
      "required": ["telephone", "adresse", "probleme"]
    }
  },
  "server": {
    "url": "https://TON_DOMAINE_N8N/webhook/vapi-actions"
  }
}
```

#### Tool 2 : `get_available_slots`

```json
{
  "type": "function",
  "function": {
    "name": "get_available_slots",
    "description": "Get available appointment slots. Call this BEFORE create_booking to offer time options to the customer. No parameters needed.",
    "parameters": {
      "type": "object",
      "properties": {},
      "required": []
    }
  },
  "server": {
    "url": "https://TON_DOMAINE_N8N/webhook/vapi-actions"
  }
}
```

#### Tool 3 : `create_booking`

```json
{
  "type": "function",
  "function": {
    "name": "create_booking",
    "description": "Create a plumbing service appointment. Call when all info has been collected (name, phone, address, problem).",
    "parameters": {
      "type": "object",
      "properties": {
        "nom": { "type": "string", "description": "Customer name" },
        "telephone": { "type": "string", "description": "Phone number" },
        "adresse": { "type": "string", "description": "Address for the intervention" },
        "probleme": { "type": "string", "description": "Description of the problem" }
      },
      "required": ["nom", "telephone", "adresse", "probleme"]
    }
  },
  "server": {
    "url": "https://TON_DOMAINE_N8N/webhook/vapi-actions"
  }
}
```

### Voix

| Paramètre | Valeur |
|---|---|
| **Provider** | ElevenLabs ou PlayHT |
| **Voice** | Natural English voice, not too polished |
| **Language** | en-US |

### First Message

```
Hi, thanks for calling. How can I help you?
```

### Interruptions

| Paramètre | Valeur |
|---|---|
| **Interruption Sensitivity** | `high` |
| **Backchanneling** | `true` |

### Silence / Idle

| Délai | Message |
|---|---|
| 3 sec | `Take your time.` |
| 6 sec | `Yeah I'm here.` |
| 10 sec | `Go ahead whenever you're ready.` |

### End Call

| Paramètre | Valeur |
|---|---|
| **End Call Message** | `Have a good day!` |
| **Max Duration** | 300 sec |
| **Silence Timeout** | 30 sec |

### Metadata (par numéro de téléphone)

```json
{
  "client_id": "plombier_paris"
}
```

> Doit correspondre à la colonne `id` dans l'onglet Clients.

### Server Secret

Même valeur que `VAPI_WEBHOOK_SECRET` dans n8n.

---

## 3. n8n — Configuration

### Variables d'environnement

| Variable | Valeur |
|---|---|
| `VAPI_WEBHOOK_SECRET` | Même secret que VAPI |
| `GOOGLE_SHEET_ID` | ID du Google Sheet |

### Credentials

1. **Google Sheets (OAuth2)**
2. **Google Calendar (OAuth2)**

> Pas besoin d'Anthropic/OpenAI — c'est VAPI qui appelle le LLM.

### Importer le flow

1. n8n → Workflows → Import
2. Coller `vapi-plomberie-actions.json`
3. Activer

### Ce que fait le flow

```
Tool call VAPI → Webhook → Auth → Load Client (Sheet) → Router → Action
```

- `urgence_alert` → Alert webhook + Log Urgence Sheet → Respond "plombier prévenu"
- `get_available_slots` → Respond with fixed available time slots
- `create_booking` → Create Calendar Event + Log Booking Sheet → Respond "RDV créé"
- Autre → Respond "action non reconnue"

---

## 4. Ajouter un nouveau client

1. 1 ligne dans l'onglet **Clients** du Sheet
2. Dans VAPI : `metadata.client_id` sur le numéro de téléphone
3. C'est tout.

---

## 5. Test

1. Appelle le numéro VAPI
2. **"j'ai une fuite d'eau"** → urgence → collecte infos → alerte
3. **"je voudrais un rendez-vous"** → booking → collecte infos → calendar
4. **"c'est combien ?"** → pas de prix, redirige vers le problème
5. Vérifie les onglets Sheets

---

## Checklist

- [ ] Google Sheet avec 3 onglets + en-têtes
- [ ] 1 ligne client dans Clients
- [ ] Assistant VAPI créé avec LLM (GPT-4o ou Claude)
- [ ] System prompt collé
- [ ] 3 tools configurés (`urgence_alert`, `get_available_slots`, `create_booking`) pointant vers `https://TON_N8N/webhook/vapi-actions`
- [ ] English voice + interruption high + idle messages
- [ ] `metadata.client_id` configuré
- [ ] Server secret = `VAPI_WEBHOOK_SECRET`
- [ ] Credentials Google Sheets + Calendar dans n8n
- [ ] Flow `vapi-plomberie-actions.json` importé et activé
- [ ] Test vocal OK
