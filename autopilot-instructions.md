# Autopilot Setup Instructions

### Step 1: Connect Stripe to Zapier
- Trigger: Stripe → New Payment
- Actions: Add to Google Sheet → Create Google Drive Folder → Send Gmail Confirmation

### Step 2: Generate Client Pages
- Use the /clients/template folder as the base
- Replace [BusinessName] with the client name
- Upload via GitHub API or manually push folder to /clients/

### Step 3: Go Live
- Enable GitHub Pages → Branch: main → /(root)
- Access at: https://<username>.github.io/emergency-revenue-sprint/
