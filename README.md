# 🤖 Daily AI News Telegram Bot

An automated AI-powered news digest system built with n8n.

## Features

- Fetches latest AI news daily
- Summarizes using OpenAI GPT-4.1-mini
- Generates AI-based image
- Sends formatted digest to Telegram
- Runs daily at 1 PM

## Tech Stack

- n8n Cloud
- OpenAI API
- NewsAPI
- Telegram Bot API

## Architecture

Trigger → Fetch → Split → Summarize → Aggregate → Generate Image → Telegram

## Setup

1. Import workflow.json into n8n
2. Configure credentials
3. Activate workflow