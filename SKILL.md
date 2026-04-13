# Bluesky Skill

A comprehensive command-line tool and AI agent interface for interacting with Bluesky social media platform.

## Description

This skill provides full access to Bluesky functionality through both a CLI tool for human users and an MCP (Model Context Protocol) server for AI agents. It supports posting, liking, replying, thread navigation, search, profile management, chat, and more.

## Features

### CLI Tool
- Post creation with or without images
- Post interaction (like, repost, reply)
- Thread navigation
- Search posts by keyword
- Profile management
- Chat conversations
- User management (follow)
- Media downloads
- Interactive menu mode

### AI Agent MCP Server
- 17+ MCP tools for all Bluesky operations
- JSON communication with AI agents
- Real-time integration with agent workflows

## Installation

1. Install dependencies:
```bash
pip install atproto mcp
```

2. Configure credentials:
```bash
cp credentials.example.json credentials.json
# Edit credentials.json with your Bluesky handle and app password
```

To get an app password:
1. Go to https://bsky.app/settings/app-passwords
2. Create a new app password
3. Use it in credentials.json

## Usage

### CLI Interactive Mode
```bash
python bluesky-cli.py interactive
```

### CLI Direct Commands
```bash
# Create a post
python bluesky-cli.py post "Hello, Bluesky!"

# Create post with images
python bluesky-cli.py post "Check this out" --images image1.jpg image2.png

# View timeline
python bluesky-cli.py timeline --limit 10

# Like a post
python bluesky-cli.py like --uri "at://did:plc:example/app.bsky.feed.post/123"

# Reply to a post
python bluesky-cli.py reply --uri "at://did:plc:example/app.bsky.feed.post/123" --text "Great post!"

# View thread
python bluesky-cli.py thread --uri "at://did:plc:example/app.bsky.feed.post/123" --depth 5

# Search posts
python bluesky-cli.py search --query "python" --limit 20

# View profile
python bluesky-cli.py profile --handle "example.bsky.social"

# View user posts
python bluesky-cli.py userposts --handle "example.bsky.social" --limit 30

# View notifications
python bluesky-cli.py notifications --limit 15

# Follow a user
python bluesky-cli.py follow --handle "example.bsky.social"

# Download images
python bluesky-cli.py download-images --uri "at://did:plc:example/app.bsky.feed.post/123" --output-dir ./downloaded

# List chats
python bluesky-cli.py chats

# View chat messages
python bluesky-cli.py messages --convo-id "convo123" --limit 50

# Send chat message
python bluesky-cli.py chatmsg --convo-id "convo123" --text "Hello!"
```

### MCP Server
```bash
python mcp_server.py
```

## MCP Tools Available

- `bluesky_post`: Create a new post
- `bluesky_timeline`: Get timeline feed
- `bluesky_notifications`: Get notifications
- `bluesky_like`: Like a post
- `bluesky_repost`: Repost a post
- `bluesky_reply`: Reply to a post
- `bluesky_thread`: View a thread
- `bluesky_search`: Search posts
- `bluesky_profile`: Get user profile
- `bluesky_user_posts`: Get user posts
- `bluesky_chats`: List chats
- `bluesky_chat_messages`: Get chat messages
- `bluesky_send_chat`: Send chat message
- `bluesky_follow`: Follow a user
- `bluesky_post_likes`: Get post likes
- `bluesky_download_images`: Download images
- `bluesky_get_mentions`: Get mentions

## Security

- Never commit credentials.json to version control
- Use dedicated app passwords (not your account password)
- Keep credentials.json secure

## License

MIT License
