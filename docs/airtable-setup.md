# Airtable Setup Guide voor PDF Extractor

## Base Structuur

Maak een nieuwe Airtable base met de naam: **PDF Document Processing**

---

## Tabel 1: Documents

Deze tabel slaat alle verwerkte PDF documenten op.

### Velden

| Veldnaam | Type | Beschrijving | Opties/Formaat |
|----------|------|--------------|----------------|
| Document ID | Auto Number | Unieke identifier | - |
| Filename | Single line text | Originele bestandsnaam | - |
| Source | Single select | Waar komt het document vandaan | Email, Upload, API, Folder |
| Status | Single select | Verwerkingsstatus | Pending, Processing, Completed, Failed |
| Uploaded At | Date | Datum/tijd van upload | Include time |
| Processed At | Date | Datum/tijd van verwerking | Include time |
| Extracted Text | Long text | Geëxtraheerde tekst uit PDF | - |
| Word Count | Number | Aantal woorden in tekst | Integer |
| File Size (KB) | Number | Bestandsgrootte | Decimal |
| Error Message | Long text | Foutmelding indien mislukt | - |
| Sender Email | Email | Email afzender (indien via email) | - |
| Tags | Multiple select | Categorisatie tags | Invoice, Contract, Report, Other |
| Notes | Long text | Handmatige notities | - |

### Voorbeeld Data

```csv
Filename,Source,Status,Extracted Text,Word Count,Tags
factuur-2024-001.pdf,Email,Completed,"FACTUUR\n\nFactuurnummer: 2024-001\nDatum: 15-01-2024...",156,Invoice
contract-huurovereenkomst.pdf,Upload,Completed,"HUUROVEREENKOMST\n\nTussen partijen...",2340,Contract
quarterly-report-q4.pdf,API,Processing,"",0,Report
```

---

## Tabel 2: Processing Log

Houdt een log bij van alle verwerkingsactiviteiten.

### Velden

| Veldnaam | Type | Beschrijving | Opties/Formaat |
|----------|------|--------------|----------------|
| Log ID | Auto Number | Unieke identifier | - |
| Document | Link to another record | Link naar Documents tabel | Documents |
| Timestamp | Date | Tijdstip van log entry | Include time |
| Action | Single select | Type actie | Upload, Extract, Store, Notify, Error |
| Details | Long text | Details van de actie | - |
| Duration (ms) | Number | Verwerkingstijd in ms | Integer |
| Success | Checkbox | Was de actie succesvol | - |

### Voorbeeld Data

```csv
Document,Timestamp,Action,Details,Duration (ms),Success
factuur-2024-001.pdf,2024-01-15 10:30:00,Upload,"File received via email from info@company.nl",0,true
factuur-2024-001.pdf,2024-01-15 10:30:01,Extract,"Text extraction started",0,true
factuur-2024-001.pdf,2024-01-15 10:30:03,Extract,"Successfully extracted 156 words",2100,true
factuur-2024-001.pdf,2024-01-15 10:30:04,Store,"Saved to Airtable",450,true
factuur-2024-001.pdf,2024-01-15 10:30:05,Notify,"Email notification sent to user@example.com",320,true
```

---

## Tabel 3: Email Templates

Bevat email templates voor notificaties.

### Velden

| Veldnaam | Type | Beschrijving | Opties/Formaat |
|----------|------|--------------|----------------|
| Template ID | Auto Number | Unieke identifier | - |
| Name | Single line text | Template naam | - |
| Subject | Single line text | Email onderwerp | - |
| Body HTML | Long text | HTML body van email | - |
| Body Text | Long text | Plain text versie | - |
| Active | Checkbox | Is template actief | - |
| Trigger | Single select | Wanneer te gebruiken | Success, Error, Daily Summary |

### Voorbeeld Data

```csv
Name,Subject,Trigger,Active
PDF Extraction Success,"Document verwerkt: {{filename}}",Success,true
PDF Extraction Failed,"Fout bij verwerken: {{filename}}",Error,true
Daily Processing Summary,"Dagelijkse PDF Verwerking Samenvatting",Daily Summary,true
```

---

## Tabel 4: Settings

Configuratie-instellingen voor het systeem.

### Velden

| Veldnaam | Type | Beschrijving | Opties/Formaat |
|----------|------|--------------|----------------|
| Setting Key | Single line text | Unieke sleutel | - |
| Setting Value | Long text | Waarde | - |
| Description | Long text | Beschrijving van instelling | - |
| Last Updated | Date | Laatste wijziging | Include time |

### Voorbeeld Data

```csv
Setting Key,Setting Value,Description
pdf_extractor_url,http://localhost:8080,URL van de PDF Extractor service
notification_email,admin@company.nl,Email voor notificaties
max_file_size_mb,10,Maximum bestandsgrootte in MB
retention_days,90,Aantal dagen om documenten te bewaren
```

---

## Views Configuratie

### Documents Tabel Views

1. **All Documents** - Grid view met alle documenten
2. **Pending Processing** - Filter: Status = Pending
3. **Recent Completed** - Filter: Status = Completed, Sort: Processed At (desc)
4. **Failed Documents** - Filter: Status = Failed
5. **By Source** - Grouped by Source field
6. **Invoices Only** - Filter: Tags contains Invoice

### Processing Log Views

1. **All Logs** - Chronologische view
2. **Errors Only** - Filter: Success = false
3. **Today's Activity** - Filter: Timestamp = Today

---

## API Setup

### Airtable API Credentials

1. Ga naar https://airtable.com/account
2. Genereer een Personal Access Token
3. Geef toegang tot de PDF Document Processing base
4. Sla de token veilig op voor gebruik in n8n

### Benodigde Scopes

- `data.records:read`
- `data.records:write`
- `schema.bases:read`

---

## Import CSV Template

Gebruik deze CSV om snel de Documents tabel te vullen met test data:

```csv
Filename,Source,Status,Uploaded At,Extracted Text,Word Count,File Size (KB),Tags
test-document-1.pdf,Upload,Completed,2024-01-15T10:00:00.000Z,"Dit is een test document met wat voorbeeld tekst.",10,125,Other
factuur-januari.pdf,Email,Completed,2024-01-15T11:00:00.000Z,"FACTUUR\n\nBedrijf: Test BV\nBedrag: EUR 500.00",8,89,Invoice
contract-2024.pdf,API,Pending,2024-01-15T12:00:00.000Z,"",0,456,Contract
```
