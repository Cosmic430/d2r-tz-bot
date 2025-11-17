# D2R Terror Zone Discord Bot

This bot posts the current and next Terror Zones from Diablo 2: Resurrected using the d2runewizard API.

## Setup

1. Clone the repository:
```bash
git clone https://github.com/<your-username>/d2r-tz-bot.git
cd d2r-tz-bot
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Update `d2r_tz_bot.py` with your tokens and Discord channel ID.

4. Run the bot:
```bash
python d2r_tz_bot.py
```

## Files

- `d2r_tz_bot.py` - main bot script
- `requirements.txt` - Python dependencies
- `.gitignore` - ignored files (like logs)
- `README.md` - this file

## Notes

- Make sure the repository is public to satisfy `D2R-Repo` header for d2runewizard API.
- Configure your bot token, API token, and channel ID before running.