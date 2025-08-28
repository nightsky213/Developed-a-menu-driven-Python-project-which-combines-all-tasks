# All-in-One Python Automation Suite

This project provides a **menu-driven Python program** that lets you choose from multiple automation tasks in one place:

## Features
1. Send Email (SMTP)
2. Send SMS (Twilio)
3. Make Phone Call (Twilio)
4. Post on LinkedIn (API v2)
5. Post on Twitter/X (Tweepy)
6. Post on Facebook Page (Graph API)
7. Post on Instagram Business (Graph API)
8. Send WhatsApp Message (Twilio)

---

## Setup Instructions

### 1. Clone or extract the project
```bash
unzip automation_suite.zip
cd automation_suite
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Configure credentials
Create a `.env` file in the same folder and add credentials. Example:

```
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=you@example.com
SMTP_PASS=your_app_password
SMTP_STARTTLS=y
EMAIL_FROM=you@example.com
EMAIL_TO=someone@example.com

TWILIO_ACCOUNT_SID=ACxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TWILIO_AUTH_TOKEN=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TWILIO_SMS_FROM=+1xxxxxxxxxx
SMS_TO=+91xxxxxxxxxx
TWILIO_VOICE_FROM=+1xxxxxxxxxx
VOICE_TO=+91xxxxxxxxxx
TWILIO_WHATSAPP_FROM=whatsapp:+14155238886
WHATSAPP_TO=whatsapp:+91xxxxxxxxxx

LINKEDIN_ACCESS_TOKEN=xxxxxxxx
LINKEDIN_AUTHOR_URN=urn:li:person:XXXXXXXXXXXX

TWITTER_API_KEY=xxxxxxxx
TWITTER_API_SECRET=xxxxxxxx
TWITTER_ACCESS_TOKEN=xxxxxxxx
TWITTER_ACCESS_TOKEN_SECRET=xxxxxxxx

FB_PAGE_ID=xxxxxxxx
FB_PAGE_ACCESS_TOKEN=xxxxxxxx

IG_USER_ID=xxxxxxxx
IG_ACCESS_TOKEN=xxxxxxxx
IG_IMAGE_URL=https://picsum.photos/800
```

### 4. Run the program
```bash
python menu_automation_suite.py
```

You’ll see a menu to pick an option (1–9).

---

## Requirements
- Python 3.8+
- Internet connection
- Valid credentials/tokens for chosen services

---

## License
This project is for **educational/demo purposes**. Please comply with API usage policies and terms of each provider.
