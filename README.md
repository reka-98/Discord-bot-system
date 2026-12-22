🤖 Discord Store & Management Bot

A feature-rich, all-in-one Discord bot built with Node.js and discord.js v13. Designed specifically for community stores, service teams, and server management with an integrated points system, ticket handling, moderation tools, and automated workflows.

✨ Features

Interactive Help Menu: Categorized select menu (Owners, Public, Admins, Store).

Points & Leaderboard System: Automated tracking for offers, tickets, feedback, warns, and closes (+points, +top, +a-points, +r-points).

Ticket Automation: Custom welcome messages and claim buttons for Support, Orders, and Team Applications.

Moderation & Admin Tools: +ban, +unban, +unbanall, +lock, +unlock, +show, +hide, +clear, +g-role, +r-role, +name.

Store & Utility Commands: Automated & manual tax calculator (+tax), DM messaging (+send, +come), auto-line embeds, and keyword obfuscation for offers.

Security & Filtering: Built-in blacklisted words filter (ignores administrators).

Keep-Alive Server: Integrated Express server for 24/7 hosting compatibility.

🛠️ Prerequisites

Node.js v16.9.0 or higher

A Discord Bot Token from the Discord Developer Portal

Important Intents Enabled: Enable PRESENCE INTENT, SERVER MEMBERS INTENT, and MESSAGE CONTENT INTENT in your bot settings.

🚀 Installation & Setup

Clone the repository:

git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
cd YOUR_REPO_NAME


Install dependencies:

npm install discord.js@13 express ms pro.db @discordjs/rest discord-api-types @discordjs/voice


Create a config.json file in the root directory:

{
  "token": "YOUR_BOT_TOKEN_HERE",
  "prefix": "+"
}


Create a keep_alive.js file (if required by your host) or remove its import from index.js.

Configure IDs in index.js:
Open index.js and replace all placeholder values (e.g., 'YOUR_CHANNEL_ID', 'YOUR_ROLE_ID', 'YOUR_OWNER_ID', 'YOUR_LINE_IMAGE_URL') with your own server's IDs and links.

Run the bot:

node index.js


📜 Command Categories

👑 Owners: +setactivity, +setprefix, +setavatar, +team, +tbc, +a-points, +r-points, +addpoint, +removepoint, +r-top

🌍 Public: +help, +uptime, +link, +avatar, +server-avatar, +server, +invites, +dev, +top-server

✨ Admins: +embed, +say, +unbanall, +name, +lock, +unlock, +show, +hide, +ban, +unban, +clear, +g-role, +r-role

🎁 Store: +send, +come, +tax, +welcome-staff, +upgrade, +tag, +cl, +bot, +design, +rep, +med, +top, +points

⚠️ Security Notice

Never commit your config.json file or hardcode your Discord Bot Token directly in index.js when pushing to a public repository. Always use environment variables or a .gitignore file.

📄 License
