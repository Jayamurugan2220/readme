# Flask Auth App Upgrade

## Features
- User registration and login with hashed passwords
- SQLite database (no plain text files)
- Password reset request (token-based, no email sending)

## Quickstart
```powershell
pip install -r requirements.txt
python app.py
```

## Default admin
- Username: admin
- Password: admin123

## Notes
- For real email reset, configure SMTP and update the code.
