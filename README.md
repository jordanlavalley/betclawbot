ClawBetBot: AI Sports Betting Bot for Telegram
Overview
ClawBetBot is a Telegram bot powered by ChatGPT that delivers expert sports betting picks with real-time analysis. Mention @ClawBetBot for picks or reply to messages for follow-ups. Features date-aware game filtering, emoji formatting, and context-aware responses.

Features
✅ Multi-Sport Support - Football, Basketball, Baseball, Soccer & more
✅ Real-Time Picks - AI-powered analysis from ChatGPT
✅ Date-Aware Filtering - Automatically shows today's games by default
✅ Context Awareness - Understands follow-up questions without re-mentioning the bot
✅ Emoji-Rich Responses - Clean, scannable formatting
✅ No Coding Required - Built entirely in Zapier (Low-Code/No-Code)

How It Works
Architecture
Telegram (Trigger)
    ↓
Filter (@ClawBetBot mentions)
    ↓
Code Step (Parse game data)
    ↓
ChatGPT (Generate picks)
    ↓
Telegram (Send response)

The Code: Game Data Parser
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
            
            # Format with emojis & dates
            pick_entry = f"📅 {game_date}\n⚽ {matchup}\n💰 Pick: {side} {total}\n💡 {reason}"
            picks.append(pick_entry)
        except:
            continue

if picks:
    parsed = '🧵 SPORTS PICKS 🧵\n\n' + '\n\n'.join(picks)
    parsed += '\n\n🔥 STRONGEST BETS 🔥\n'
    parsed += '⭐ [Top picks here]\n'
    parsed += '\n📋 Analytical leans only; verify odds/lineups/news.\n'
    parsed += '💡 Responsible staking.'
else:
    parsed = 'No valid picks found.'

return {'parsed_games': parsed}

What it does:

Takes pipe-delimited game data: Date|Matchup|Side|Total|Reason
Parses each game and formats with emojis
Returns structured picks for ChatGPT to enhance
How I Built It ("Vibe Coded" 🎨)
The Journey
This project was 100% Zapier-built with a "feel it out" approach:

Started Simple - Connected Telegram trigger → ChatGPT → Response
Realized the Gap - ChatGPT needed structured game data, not raw text
Added the Code Step - Built a Python parser to organize game data
Hit the Double Response Problem - Discovered Paths in Zapier and branching logic
Solved Context Loss - Added smarter ChatGPT instructions for follow-ups
Iterated on Filtering - Tested multiple filter conditions for date awareness
Key Decisions
No Database - Hardcoded game data in the Code step (easy updates)
Zapier Paths - Used conditional branching instead of complex logic
ChatGPT Instructions - Heavy use of system prompts for context
Emoji Formatting - Keeps responses clean and scannable
Date Filtering - ChatGPT handles date logic naturally with instructions
Setup
Prerequisites
Telegram bot (created via BotFather)
OpenAI API key with GPT-4 access
Zapier account
Installation
Create a new Zapier Zap
Trigger: Telegram "New Message"
Step 1: Filter for @ClawBetBot mention
Step 2: Code (Python) - Use the parser code above
Step 3: ChatGPT Conversation with date-aware instructions
Step 4: Telegram "Send Message"
Add your game data to the Code step's input
Publish & test!
Environment Variables
TELEGRAM_API_TOKEN=your_bot_token
OPENAI_API_KEY=sk-proj-your-key-here

Example Usage
User: @ClawBetBot what are today's picks?

Bot Response:

🧵 SPORTS PICKS 🧵

📅 June 11
⚽ Mexico vs South Africa
💰 Pick: Mexico U2.5
💡 Market strongly MEX; both teams heavy Under trends

[...more games...]

🔥 STRONGEST BETS 🔥
⭐ Germany U4.5
⭐ Switzerland O2.5

📋 Analytical leans only; verify odds/lineups/news.
💡 Responsible staking.

User: (replies to bot) What about tomorrow?

Bot: (knows you mean sports picks, shows next day's games)

Tech Stack
Zapier - Workflow automation & orchestration
Python - Data parsing & formatting
ChatGPT (GPT-4) - AI pick generation & analysis
Telegram Bot API - Message handling
Lessons Learned
Zapier Paths are powerful for conditional logic
ChatGPT instructions are key to context awareness
Date formatting matters for LLM comprehension
Emoji formatting improves UX in chat bots
No-code tools can handle surprisingly complex workflows
Future Ideas
 Multi-sport routing (auto-detect sport from user message)
 Historical picks tracking (store picks in a database)
 Confidence scoring (add win% predictions)
 Betting lines integration (real-time odds)
 User preferences (favorite sports, bet types)
Disclaimer
⚠️ These are analytical leans only. Always verify odds, lineups, and breaking news before betting. Responsible gambling always.

Built with Zapier, ChatGPT & 🏈🏀⚾ vibes
