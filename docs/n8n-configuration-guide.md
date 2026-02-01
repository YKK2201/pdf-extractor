# N8N Configuration Guide voor PDF Extractor

Deze handleiding beschrijft hoe je de N8N workflows configureert voor gebruik met de PDF Extractor service.

---

## Vereisten

- N8N instance (self-hosted of cloud)
- PDF Extractor service draaiend (Docker)
- Airtable account met API toegang
- SMTP server voor email notificaties
- (Optioneel) Google Drive API credentials
- (Optioneel) OpenAI API key voor AI samenvattingen

---

## Stap 1: PDF Extractor Service Starten

### Docker Compose Setup

Maak een `docker-compose.yml` bestand:

```yaml
version: '3.8'

services:
  pdf-extractor:
    build: .
    ports:
      - "8080:8080"
    container_name: pdf-extractor
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/"]
      interval: 30s
      timeout: 10s
      retries: 3

  n8n:
    image: n8nio/n8n:latest
    ports:
      - "5678:5678"
    environment:
      - N8N_HOST=localhost
      - N8N_PORT=5678
      - N8N_PROTOCOL=http
      - WEBHOOK_URL=http://localhost:5678/
      - PDF_EXTRACTOR_URL=http://pdf-extractor:8080
      - AIRTABLE_BASE_ID=your_base_id_here
      - NOTIFICATION_FROM_EMAIL=noreply@example.com
      - NOTIFICATION_TO_EMAIL=admin@example.com
      - GOOGLE_DRIVE_FOLDER_ID=your_folder_id_here
    volumes:
      - n8n_data:/home/node/.n8n
    depends_on:
      - pdf-extractor
    restart: unless-stopped

volumes:
  n8n_data:
```

Start de services:

```bash
docker-compose up -d
```

---

## Stap 2: N8N Credentials Configureren

Open N8N op `http://localhost:5678` en configureer de volgende credentials:

### 2.1 Email IMAP (voor Workflow 1)

**Settings > Credentials > Add Credential > IMAP**

| Veld | Waarde |
|------|--------|
| Host | imap.gmail.com (of je provider) |
| Port | 993 |
| User | jouw-email@gmail.com |
| Password | App-specifiek wachtwoord |
| SSL/TLS | true |

> **Gmail gebruikers**: Genereer een App Password via https://myaccount.google.com/apppasswords

### 2.2 Airtable API

**Settings > Credentials > Add Credential > Airtable Personal Access Token**

1. Ga naar https://airtable.com/create/tokens
2. Klik "Create new token"
3. Geef de volgende scopes:
   - `data.records:read`
   - `data.records:write`
   - `schema.bases:read`
4. Voeg je base toe onder "Access"
5. Kopieer de token naar N8N

### 2.3 SMTP (Email verzenden)

**Settings > Credentials > Add Credential > SMTP**

| Veld | Waarde |
|------|--------|
| Host | smtp.gmail.com |
| Port | 587 |
| User | jouw-email@gmail.com |
| Password | App-specifiek wachtwoord |
| SSL/TLS | true |

### 2.4 Google Drive OAuth2 (voor Workflow 3)

**Settings > Credentials > Add Credential > Google Drive OAuth2 API**

1. Ga naar https://console.cloud.google.com/
2. Maak een nieuw project of selecteer bestaand
3. Enable "Google Drive API"
4. Maak OAuth2 credentials:
   - Type: Web application
   - Redirect URI: `http://localhost:5678/rest/oauth2-credential/callback`
5. Kopieer Client ID en Client Secret naar N8N
6. Autoriseer via de OAuth flow

### 2.5 OpenAI API (Optioneel, voor Workflow 2)

**Settings > Credentials > Add Credential > OpenAI API**

| Veld | Waarde |
|------|--------|
| API Key | sk-your-api-key-here |

---

## Stap 3: Workflows Importeren

### Import via N8N Interface

1. Open N8N (`http://localhost:5678`)
2. Ga naar **Workflows**
3. Klik op **Import from File**
4. Upload de JSON bestanden:
   - `01-email-pdf-extraction.json`
   - `02-webhook-batch-processing.json`
   - `03-scheduled-folder-monitoring.json`

### Post-Import Configuratie

Na het importeren, configureer in elke workflow:

1. **Koppel Credentials**: Klik op nodes met een waarschuwing en selecteer de juiste credentials
2. **Pas Environment Variabelen aan**: Controleer of alle `$env.` variabelen correct zijn ingesteld
3. **Test de Workflow**: Gebruik de "Execute Workflow" knop om te testen

---

## Stap 4: Environment Variabelen

### Overzicht van Variabelen

| Variabele | Beschrijving | Voorbeeld |
|-----------|--------------|-----------|
| `PDF_EXTRACTOR_URL` | URL van PDF extractor service | `http://pdf-extractor:8080` |
| `AIRTABLE_BASE_ID` | Airtable Base ID | `appXXXXXXXXXXXXX` |
| `NOTIFICATION_FROM_EMAIL` | Afzender email | `noreply@example.com` |
| `NOTIFICATION_TO_EMAIL` | Ontvanger email | `admin@example.com` |
| `GOOGLE_DRIVE_FOLDER_ID` | Google Drive folder ID | `1ABC123xyz...` |

### Airtable Base ID Vinden

1. Open je Airtable base
2. Klik op "Help" > "API documentation"
3. De Base ID staat in de URL: `https://airtable.com/appXXXXXXXXXXXXX/api/docs`

### Google Drive Folder ID Vinden

1. Open Google Drive
2. Navigeer naar de gewenste folder
3. Kopieer het ID uit de URL: `https://drive.google.com/drive/folders/1ABC123xyz...`

---

## Stap 5: Workflows Activeren

### Workflow 1: Email PDF Extraction

1. Open de workflow
2. Klik op **Settings** (tandwiel icoon)
3. Zet **Active** aan
4. De workflow checkt nu elke minuut voor nieuwe emails met PDF bijlagen

### Workflow 2: Webhook Batch Processing

1. Open de workflow
2. Klik op de **Webhook Trigger** node
3. Kopieer de **Webhook URL** (bijv. `http://localhost:5678/webhook/pdf-upload`)
4. Activeer de workflow

**Test met curl:**

```bash
curl -X POST http://localhost:5678/webhook/pdf-upload \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com/sample.pdf",
    "filename": "test-document.pdf"
  }'
```

**Batch verwerking:**

```bash
curl -X POST http://localhost:5678/webhook/pdf-upload \
  -H "Content-Type: application/json" \
  -d '{
    "files": [
      {"url": "https://example.com/doc1.pdf", "filename": "document1.pdf"},
      {"url": "https://example.com/doc2.pdf", "filename": "document2.pdf"}
    ]
  }'
```

### Workflow 3: Scheduled Folder Monitoring

1. Open de workflow
2. Pas de Google Drive folder ID aan in de environment variabelen
3. Activeer de workflow
4. De workflow scant elke 15 minuten voor nieuwe PDF's

---

## Troubleshooting

### PDF Extractor niet bereikbaar

```bash
# Check of de service draait
docker ps | grep pdf-extractor

# Check logs
docker logs pdf-extractor

# Test direct
curl http://localhost:8080/
```

### Airtable "Not Found" errors

- Controleer of de Base ID correct is
- Controleer of de tabelnamen exact overeenkomen (case-sensitive)
- Controleer of de API token toegang heeft tot de base

### Email niet ontvangen

- Check SPAM folder
- Verifieer SMTP credentials
- Test met een simpele email workflow eerst

### Google Drive "Access Denied"

- Herautorizeer de OAuth2 credentials
- Check of de folder gedeeld is met het OAuth account
- Verifieer dat de Drive API enabled is in Google Cloud Console

---

## Workflow Aanpassingen

### Polling Interval Aanpassen

**Email Workflow:**
- Open "Email Trigger (IMAP)" node
- Pas "Poll Times" aan

**Folder Monitoring:**
- Open "Every 15 Minutes" node
- Pas interval aan

### Extra Filtering Toevoegen

Voeg een "Filter" node toe na data extractie om te filteren op:
- Bestandsnaam patronen
- Afzender email
- Bestandsgrootte
- etc.

### Notificaties Uitbreiden

Voeg extra notificatie nodes toe:
- Slack
- Microsoft Teams
- Telegram
- Discord

---

## Security Best Practices

1. **Gebruik Environment Variabelen** voor alle gevoelige data
2. **Beperk API Token Scopes** tot het minimum noodzakelijke
3. **Gebruik HTTPS** in productie
4. **Backup N8N Data** regelmatig
5. **Monitor Executions** voor fouten en anomalieën
6. **Rate Limiting** implementeren voor webhooks

---

## Support

- N8N Documentatie: https://docs.n8n.io/
- Airtable API: https://airtable.com/api
- Google Drive API: https://developers.google.com/drive/api
