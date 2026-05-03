# KING_VOID<>MDX WhatsApp Bot

## Overview
This is a WhatsApp bot built using Node.js. It includes features like phone number pairing, QR code pairing, session ID management, and custom prefix support.

## Features
- WhatsApp pairing via phone number (with push notification + 8 digit code)
- QR code pairing option
- Session ID management
- Custom prefix support (default ".")
- Welcome messages with repo link and session ID to user PM

## Setup Instructions
1. Clone the repository:
   ```bash
   git clone https://github.com/kingvoidmdx-dev/King_void-mdx.git
   cd King_void-mdx
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file from `.env.example` and configure your environment variables.
4. Start the bot:
   ```bash
   node index.js
   ```

## Deployment
- Ready for deployment on Termux, Render, and Pterodactyl panels.

## License
This project is licensed under the MIT License.