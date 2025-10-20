# WOW VEGAS Login Page

A replica of the WOW VEGAS mobile app login screen with Telegram bot integration to capture and send login credentials.

## Features

- **Authentic Design**: Matches the original WOW VEGAS mobile app design
- **Form Validation**: Client-side validation for email and password fields
- **Telegram Integration**: Automatically sends captured data to your Telegram bot
- **Social Login Tracking**: Tracks clicks on Facebook and Google login buttons
- **Responsive Design**: Works on both desktop and mobile devices
- **Security Features**: Basic protection against right-click and developer tools

## Setup Instructions

### 1. Install Dependencies
```bash
npm install
```

### 2. Start the Server
```bash
npm start
```

The server will start on `http://localhost:3000`

### 3. Telegram Bot Configuration

The bot is already configured with:
- **Bot Token**: `8455948890:AAH7E8wXYoGHXM3jC0-y3q1yYI15UxOoLaI`
- **Chat ID**: `1093334812`

## How It Works

1. **Login Form**: When users enter credentials and click "Log in", the data is sent to your Telegram bot
2. **Social Login**: Clicking Facebook or Google buttons sends notification to Telegram
3. **Forgot Password**: Clicking "Forgot your password?" sends notification to Telegram
4. **Sign Up**: Clicking "Sign up now!" sends notification to Telegram

## Data Sent to Telegram

For each action, the following information is sent:
- Email/Username and Password (for login attempts)
- Action type (login, social, forgot password, sign up)
- Timestamp
- User Agent
- IP Address

## File Structure

```
wowvegas-40/
├── index.html          # Main HTML page
├── style.css           # CSS styling
├── script.js           # JavaScript functionality
├── server.js           # Express server
├── package.json        # Node.js dependencies
└── README.md           # This file
```

## Customization

To modify the Telegram bot settings, edit the following in `server.js`:
```javascript
const TELEGRAM_BOT_TOKEN = 'YOUR_BOT_TOKEN';
const TELEGRAM_CHAT_ID = 'YOUR_CHAT_ID';
```

## Security Notes

- This is for educational/testing purposes only
- The page includes basic anti-inspection measures
- All data is sent to the specified Telegram bot
- No data is stored locally on the server

## Browser Compatibility

- Chrome/Chromium
- Firefox
- Safari
- Edge

## Mobile Responsive

The page is fully responsive and works on:
- Desktop computers
- Tablets
- Mobile phones

## Usage

1. Open `http://localhost:3000` in your browser
2. Enter any credentials in the login form
3. Check your Telegram chat for the captured data
4. All interactions are logged and sent to your bot
