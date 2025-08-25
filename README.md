# Tech Werk Demo – Automation Workflow

This repo contains a **Make.com (Integromat) scenario** that automates user onboarding with **Airtable, Softr, and Gmail**.

---

## Workflow Steps
1. **Airtable** – watches for new records (Email, Vorname, Nachname).  
2. **Softr** – creates a user and generates a magic login link.  
3. **Gmail** – sends the magic link to the user.  
4. **Airtable** – updates record with `Received Magic Link = Yes`.

---

## Files
- `tech-werk-demo.json` → exported Make scenario blueprint.  
- `README.md` → documentation.  

---

## Setup
1. **Import Scenario**: In Make → *Scenario settings → Import Blueprint* → upload `tech-werk-demo.json`.  
2. **Connect Services**:  
   - Airtable (Personal Access Token).  
   - Softr (API Key).  
   - Gmail (App Password from Google).  
3. **Airtable Table Fields**:  
   - Email, Vorname, Nachname, Received Magic Link.  

---

## Usage
- Add a record in Airtable.  
- Run scenario → Softr creates user → Gmail sends magic link → Airtable marks as `Yes`.  
