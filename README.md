# email-bot
# 📧 Email Bot – Bulk Internship Offer Sender

A Python-based email automation bot that sends personalized internship offer emails in bulk using Gmail SMTP. It supports CSV-based recipient lists, file attachments, retry logic, and logging.

---

## 🚀 Features

- Send bulk personalized emails
- Reads recipient data from a CSV file
- Supports PDF or file attachment (offer letter / resume)
- Retry mechanism for failed emails
- Logging for successful and failed attempts
- Uses secure Gmail SMTP (TLS)

---

## 📁 Project Structure

```
email_bot/
│── email_bot.py        # Main script
│── recipients.csv      # Email list (name, email, company)
│── resume.pdf          # Attachment sent with email
│── email_log.txt       # Logs (auto-generated)
```

---

## 🛠 Requirements

- Python 3.8 or higher
- Gmail account with App Password enabled

### Python Libraries Used (Built-in)

- smtplib
- ssl
- csv
- email
- logging
- time
- os
- pathlib

(No external packages required)

---

## ⚙️ Setup Instructions

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/email-bot.git
cd email-bot
```

---

### 2️⃣ Set Gmail App Password (IMPORTANT)

Enable **2-Step Verification** in your Gmail account and create an **App Password**.

Set it as an environment variable:

#### Windows (PowerShell)
```powershell
setx EMAIL_APP_PASSWORD "your_app_password"
```

#### macOS / Linux
```bash
export EMAIL_APP_PASSWORD="your_app_password"
```

---

### 3️⃣ Configure Recipients

Edit `recipients.csv`:

```csv
email,name,company
john@example.com,John,Google
jane@example.com,Jane,Microsoft
```

---

### 4️⃣ Add Attachment

Replace `resume.pdf` with your offer letter or any file you want to send.

---

## ▶️ Run the Script

```bash
python email_bot.py
```

---

## 📄 Email Customization

You can customize:
- Email subject
- Email body
- Sender name

Inside the `create_email()` function in `email_bot.py`.

---

## 🧪 Logging

All email activity is logged in:

```
email_log.txt
```

Includes:
- Successful email sends
- Failed attempts with error details

---

## 🔐 Security Notes

- Never hardcode your email password
- Always use environment variables
- Do not commit credentials to GitHub

---

## 📌 Use Cases

- Internship offer letters
- Job application follow-ups
- College placement emails
- HR bulk communication

---

## 📜 License

This project is open-source and free to use for educational purposes.

---

## 🤝 Contributing

Contributions are welcome.  
Fork the repository and submit a pull request.

---

⭐ If you find this project useful, consider giving it a star!
