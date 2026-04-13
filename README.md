# Bluesky CLI Bot

A comprehensive command-line tool and AI agent interface for interacting with Bluesky social media platform. The tool supports both human users via CLI and AI agents via MCP (Model Context Protocol) server.

## Features

### CLI Tool

- **Post Creation**: Create posts with or without image attachments
- **Post Interaction**: Like, repost, and reply to posts
- **Thread Navigation**: View and navigate through conversation threads
- **Search**: Search posts by keyword
- **Profile Management**: View user profiles and posts
- **Chat**: Manage chat conversations (list, view, send messages)
- **User Management**: Follow users
- **Media**: Download images from posts
- **Interactive Mode**: Menu-driven interface for easy navigation

### AI Agent MCP Server

- **MCP Interface**: Exposes all Bluesky functions as MCP tools
- **JSON Communication**: Structured data exchange with AI agents
- **17+ Tools**: Comprehensive toolset for all Bluesky operations
- **Real-time Operations**: Direct integration with AI agent workflows

## Prerequisites

- Python 3.8+
- Bluesky account with app password

## Installation

1. Clone or download this repository
2. Install required packages:

```bash
pip install atproto mcp
```

## Setup

### 1. Configure Credentials

Create or edit `credentials.json`:

```json
{
  "_description": "Bluesky CLI Bot and MCP Server credentials",
  "_note": "Generate an App Password at: https://bsky.app/settings/app-passwords",
  "username": "your-handle.bsky.social",
  "password": "your-app-password"
}
```

To get an app password:

1. Go to your Bluesky account settings
2. Navigate to "App Passwords"
3. Create a new app password for this tool
4. Use the generated password in `credentials.json`

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

Or install individually:

```bash
pip install atproto mcp
```

## Usage

### CLI Tool for Human Users

#### Interactive Mode (Recommended for beginners)

```bash
python bluesky-cli.py interactive
```

This starts an interactive menu with options for all available operations.

#### Direct Commands

```bash
# Create a simple post
python bluesky-cli.py post "Hello, Bluesky!"

# Create a post with images
python bluesky-cli.py post "Check this out" --images image1.jpg image2.png

# View your timeline
python bluesky-cli.py timeline --limit 10

# Like a post
python bluesky-cli.py like --uri "at://did:plc:example/app.bsky.feed.post/123"

# Reply to a post
python bluesky-cli.py reply --uri "at://did:plc:example/app.bsky.feed.post/123" --text "Great post!"

# Reply with images
python bluesky-cli.py reply --uri "at://did:plc:example/app.bsky.feed.post/123" --text "Thanks!" --images reply.jpg

# View a thread
python bluesky-cli.py thread --uri "at://did:plc:example/app.bsky.feed.post/123" --depth 5

# Search posts
python bluesky-cli.py search --query "python" --limit 20

# View a user's profile
python bluesky-cli.py profile --handle "example.bsky.social"

# View user's posts
python bluesky-cli.py userposts --handle "example.bsky.social" --limit 30

# View notifications
python bluesky-cli.py notifications --limit 15

# Follow a user
python bluesky-cli.py follow --handle "example.bsky.social"

# Download images from a post
python bluesky-cli.py download-images --uri "at://did:plc:example/app.bsky.feed.post/123" --output-dir ./downloaded

# List chat conversations
python bluesky-cli.py chats

# View messages in a chat
python bluesky-cli.py messages --convo-id "convo123" --limit 50

# Send a chat message
python bluesky-cli.py chatmsg --convo-id "convo123" --text "Hello!"
```

### AI Agent MCP Server

#### Starting the MCP Server

```bash
python mcp_server.py
```

The server will:

1. Load credentials from `credentials.json`
2. Start the MCP server on stdio
3. Wait for AI agent connections

#### Available MCP Tools

The server exposes these tools to AI agents:

- `bluesky_post`: Create a new post on Bluesky
- `bluesky_timeline`: Get the authenticated user's timeline feed
- `bluesky_notifications`: Get recent notifications
- `bluesky_like`: Like a specific post by its URI
- `bluesky_repost`: Repost a specific post
- `bluesky_reply`: Reply to a specific post
- `bluesky_thread`: View a thread by post URI
- `bluesky_search`: Search for posts by keyword
- `bluesky_profile`: Get a user's profile by handle
- `bluesky_user_posts`: Get posts from a specific user
- `bluesky_chats`: List all chat conversations
- `bluesky_chat_messages`: Get messages from a specific chat
- `bluesky_send_chat`: Send a message in a chat
- `bluesky_follow`: Follow a user by their handle
- `bluesky_post_likes`: Get users who liked a specific post
- `bluesky_download_images`: Download images from a post
- `bluesky_get_mentions`: Get recent mentions of the user

#### Example MCP Tool Call

```json
{
  "method": "tools/call",
  "params": {
    "name": "bluesky_post",
    "arguments": {
      "text": "Hello from AI agent!",
      "images": []
    }
  }
}
```

## CLI Interactive Mode Options

When running `python bluesky-cli.py interactive`, you get these menu options:

1. Create Post (text only)
2. Create Post with Images
3. View Timeline
4. View Timeline (with image download)
5. View Notifications
6. Like a Post (by URI)
7. Repost a Post (by URI)
8. Reply to a Post (text only)
9. Reply to a Post with Images
10. View Thread (by URI)
11. View Thread (with image download)
12. Search Posts
13. View Profile
14. View User Posts
15. List Chats
16. View Chat Messages
17. Send Chat Message
18. Follow User
19. Get Post Likes
20. Download Images from Post

## Error Handling

- Authentication errors will show specific messages
- Network errors will retry automatically in most cases
- Invalid URIs will be caught and reported
- Missing image files will be skipped with warning

## Security

- Store app passwords securely in `credentials.json`
- Never commit credentials to version control
- Use dedicated app passwords (not your account password)
- Review permissions carefully when generating app passwords

## Troubleshooting

### Common Issues

1. **Authentication Error**
   - Ensure your app password is correct
   - Check that your Bluesky handle is valid
   - Verify internet connectivity

2. **File Not Found (for images)**
   - Check that image paths are correct
   - Ensure files exist and are accessible
   - Use absolute paths if relative paths don't work

3. **URI Format Errors**
   - Bluesky URIs follow the format: `at://did:plc:[identifier]/app.bsky.feed.post/[post-id]`
   - Copy URIs directly from the CLI tool's output when possible

### Getting Help

For more information about command usage:

```bash
python bluesky-cli.py --help
```

For specific command help:

```bash
python bluesky-cli.py [command] --help
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

This project is licensed under the MIT License.
