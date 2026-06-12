# ClawBetBot 🏈🏀⚾

A Telegram bot powered by ChatGPT that delivers expert sports betting picks with real-time analysis.

## Features

- 📊 **Real-time Sports Analysis** - Works with all major sports (NFL, NBA, MLB, NHL, NCAA, Soccer, etc.)
- 🤖 **AI-Powered Picks** - ChatGPT-driven expert analysis and recommendations
- 📅 **Date-Aware Filtering** - Automatically filters games based on current date
- 😊 **Emoji Formatting** - Clean, readable output with intuitive emoji indicators
- 💬 **Context-Aware Responses** - Reply to messages for follow-ups and additional analysis
- ⚡ **Real-time Updates** - Get picks and analysis as soon as you need them
- 🚀 **Low-Code Solution** - Built with Zapier, Python, and ChatGPT

## Quick Start

### Using the Bot on Telegram

1. **Find the bot**: Search for `@ClawBetBot` on Telegram
2. **Get picks**: Mention the bot with your request
   - `@ClawBetBot Give me today's NFL picks`
   - `@ClawBetBot What about the Lakers game?`
3. **Follow up**: Reply directly to bot messages for more analysis

### Example Output

```
🧵 SPORTS PICKS 🧵

📅 June 12
⚽ Mexico vs South Africa
💰 Pick: Mexico U2.5
💡 Market strongly favors MEX; both teams show heavy Under trends

🔥 STRONGEST BETS 🔥
⭐ Germany U4.5
⭐ Switzerland O2.5

📋 Analytical leans only; verify odds/lineups/news.
💡 Please bet responsibly.
```

## Architecture

The bot runs on a **Zapier workflow** with the following flow:

```
Telegram Message (Trigger)
    ↓
Filter for @ClawBetBot mention
    ↓
Parse game data (Python)
    ↓
ChatGPT generates picks
    ↓
Send formatted response to Telegram
```

## Tech Stack

- **Telegram Bot API** - Bot communication and message handling
- **OpenAI API (GPT-4)** - Intelligent analysis and pick generation
- **Zapier** - Workflow automation and orchestration
- **Python** - Data parsing and formatting

## Setup & Installation

### Prerequisites

- Telegram account with BotFather bot created
- OpenAI API key with GPT-4 access
- Zapier account (free tier works)
- Python 3.8+ (for local development)

### Installation (Local Development)

1. **Clone the repository**:
   ```bash
   git clone https://github.com/jordanlavalley/betclawbot.git
   cd betclawbot
   ```

2. **Create virtual environment**:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables**:
   ```bash
   cp .env.example .env
   ```

5. **Configure your API keys** in `.env`:
   ```
   TELEGRAM_BOT_TOKEN=your_telegram_bot_token
   OPENAI_API_KEY=your_openai_api_key
   OPENAI_MODEL=gpt-4
   ```

### Zapier Setup

1. Create a new Zapier Zap
2. **Trigger**: Telegram → New Message
3. **Step 1**: Filter containing `@ClawBetBot`
4. **Step 2**: Code (Python) - Use the game data parser (see below)
5. **Step 3**: OpenAI → ChatGPT Conversation
6. **Step 4**: Telegram → Send Message
7. Publish and test

## Core Components

### Game Data Parser (Python)

Located in the Zapier Code step:

```python
daily_data = input_data.get('daily_data', '')

if not daily_data:
    return {'parsed_games': 'No picks provided.'}

picks = []
lines = daily_data.strip().split('\n')

for line in lines:
    line = line.strip()
    if not line:
        continue
    
    parts = line.split('|')
    
    if len(parts) >= 5:
        try:
            game_date = parts[0].strip()
            matchup = parts[1].strip()
            side = parts[2].strip()
            total = parts[3].strip()
            reason = parts[4].strip()
            
            pick_entry = f"📅 {game_date}\n⚽ {matchup}\n💰 Pick: {side} {total}\n💡 {reason}"
            picks.append(pick_entry)
        except:
            continue

parsed = '🧵 SPORTS PICKS 🧵\n\n' + '\n\n'.join(picks)
return {'parsed_games': parsed}
```

### ChatGPT Instructions

The bot uses specific system prompts for:
- Date-aware filtering
- Context understanding in follow-ups
- Emoji formatting
- Responsible gambling messaging

## Development

### Project Structure

```
betclawbot/
├── README.md                 # Project documentation
├── LICENSE                   # MIT License
├── .env.example             # Environment variables template
├── .gitignore               # Git ignore rules
├── requirements.txt         # Python dependencies
├── CONTRIBUTING.md          # Contribution guidelines
└── (Zapier workflows documented in README)
```

### Contributing

Contributions are welcome! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit changes: `git commit -m 'Add feature: description'`
4. Push branch: `git push origin feature/your-feature`
5. Open a Pull Request

### Local Development

```bash
# Install dev dependencies
pip install -r requirements.txt

# Run tests (when added)
pytest

# Format code
black .

# Lint code
flake8
```

## Configuration

### Environment Variables

See `.env.example` for all available options:

| Variable | Required | Description |
|----------|----------|-------------|
| `TELEGRAM_BOT_TOKEN` | Yes | Telegram bot token from BotFather |
| `OPENAI_API_KEY` | Yes | OpenAI API key |
| `OPENAI_MODEL` | No | ChatGPT model (default: gpt-4) |
| `BOT_NAME` | No | Display name (default: ClawBetBot) |
| `SPORTS_FOCUS` | No | Sports to prioritize (optional) |
| `MAX_PICKS_PER_REQUEST` | No | Max picks per response (default: 5) |
| `DEBUG` | No | Debug mode (default: False) |

## Roadmap

- [ ] Database for bet tracking and history
- [ ] User preferences and customization
- [ ] Performance analytics and ROI tracking
- [ ] Multi-language support
- [ ] Advanced statistical models
- [ ] Betting lines API integration
- [ ] Discord integration
- [ ] Performance notifications

## Disclaimer ⚠️

**This bot is for informational and entertainment purposes only.** 

- Sports betting involves significant financial risk
- Past performance does not guarantee future results
- Always verify odds, lineups, and breaking news before betting
- Never bet more than you can afford to lose
- Please bet responsibly and comply with local gambling laws

**Not affiliated with:** Telegram, OpenAI, or any sports organizations.

## License

This project is licensed under the MIT License - see [LICENSE](LICENSE) for details.

## Author

**jordanlavalley** - [GitHub Profile](https://github.com/jordanlavalley)

## Support

- 📝 Found a bug? [Open an issue](https://github.com/jordanlavalley/betclawbot/issues)
- 💡 Have a feature idea? [Start a discussion](https://github.com/jordanlavalley/betclawbot/discussions)
- ❓ Need help? Check [Discussions](https://github.com/jordanlavalley/betclawbot/discussions)

---

**Built with:** Zapier • ChatGPT • Telegram • 🏈🏀⚾ Vibes
