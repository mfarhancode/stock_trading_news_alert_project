# Stock & News WhatsApp Alert System

A Python script that monitors stock market price movements and automatically broadcasts top breaking news alerts to your phone via WhatsApp when significant changes occur.

## Features
- **Stock Tracking:** Monitors daily closing price changes using the Alpha Vantage API.
- **News Aggregation:** Automatically fetches the top 3 latest articles from the News API if a stock fluctuates by 3% or more.
- **WhatsApp Notifications:** Delivers instant news summaries, percentage changes, and source links to your device via the Twilio API.
- **Secure Configuration:** Manages sensitive API credentials safely using environment variables (`python-dotenv`).
