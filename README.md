# Discord Community Bot

A custom bot that welcomes members, posts announcements and answers common questions, so admins don't have to do it all by hand.

<!-- DEMO VIDEO: add demo.gif to this folder, then replace this whole comment with:  ![Bot demo](demo.gif)  -->

> **Project showcase.** The source code is private. This page explains what the bot does and how it works.

## The problem it solves

Community admins answer the same questions every day and have to be online to post updates. This bot handles the routine work and passes the rest to a person.

## How it works

```mermaid
flowchart TD
    A[Member sends a message] --> B{Mentions the bot or sends a DM?}
    B -- Yes --> C[AI reply using the owner's notes]
    B -- No --> H{Needs a support contact?}
    H -- Yes --> G[Contact details for a person]
    H -- No --> D{Matches a saved question?}
    D -- Yes --> E[Saved answer]
    D -- No --> F[Bot stays quiet]
    C -. AI busy or over the limit .-> G
```

## Features

**Community**
- Welcome message in the server and by DM
- Live member and online counts shown as channels
- Automatic answers to common questions, with a cooldown to prevent spam
- Shares new YouTube videos to a chosen channel
- Can stay in a voice channel and rejoin if disconnected

**AI assistant**
- Answers when mentioned or messaged directly
- Replies in the member's language
- Learns facts the owner adds with a command
- Hourly and daily limits keep AI usage under control

**Admin tools**
- Post an announcement now, after a delay or at a set time
- Edit, preview and reset the bot's messages inside Discord
- Choose channels with a setup command
- Check the bot's health with a status command

**Security**
- Works only in the owner's server and leaves any other server it is added to
- The bot token is kept out of the code

## Main commands

| Command | Use |
|---|---|
| `/announce` | Post or schedule an announcement |
| `/scheduled` | List or cancel scheduled posts |
| `/faq` | Manage automatic answers |
| `/customize` | Edit the bot's messages |
| `/memory` | Teach the AI facts |
| `/setup` | Choose the bot's channels |
| `/share` | Share a video or post link |
| `/botstatus` | Check that the bot is healthy |

## Built with

Node.js · discord.js · Gemini API · Linux VPS · systemd

## Want something similar?

I can build a bot around your server's rules, roles and daily tasks.

**➡️ [Message me on Fiverr](https://www.fiverr.com/mdaminul01)**
