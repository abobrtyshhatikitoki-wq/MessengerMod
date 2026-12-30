# Messenger

Messenger is a client-side chat and local message-history mod for Minecraft Java Edition. It adds private chats, a friends list, group conversations, notifications, and a compact chat window to Fabric clients.

## Compatibility

| Component | Requirement |
|---|---|
| Minecraft | Java Edition 26.2 |
| Fabric Loader | 0.20.x (0.20.0 or newer, below 0.21.0) |
| Fabric API | Required; build target is `0.161.0+26.2` |
| Java | 25 or newer |

Messenger runs on the client. Other players do not need to install the mod to receive standard private messages. Group-chat features require recipients to be online on the same server and able to receive the mod's private-message text.

## Features

- Separate private chats with local message history.
- Friends list and friend requests.
- Group chats with invitations.
- Search across chats and messages, pinned chats, quick replies, and chat export.
- Reply quotes and copy actions for messages.
- Local nicknames, date separators, and a compact chat window.
- Notifications, sounds, animations, and a Do Not Disturb option.
- English and Ukrainian interface text.

## Installation

1. Install Fabric Loader for Minecraft 26.2 and launch the game once.
2. Download the Fabric API build for Minecraft 26.2.
3. Download the Messenger 1.2.0 JAR from the project's GitHub Releases page.
4. Put both JAR files in your Minecraft profile's `mods` folder.
5. Remove older Messenger JARs from that folder to avoid loading duplicate versions.
6. Start the game with the Fabric profile.

## Controls

The default key bindings are:

| Key | Action |
|---|---|
| `M` | Open Messenger |
| `N` | Open the compact chat |
| `J` | Open the latest Messenger notification |

You can change these bindings in Minecraft's **Options → Controls** menu. The notification shortcut opens the latest notification while in-game.

## Using Messenger

Open Messenger with `M`. Use **Chats** to view conversations, **Friends** to manage players and requests, and **Settings** to adjust the client. You can start a chat with a player by name. Right-click a message for copy and reply actions. The Groups button opens group conversations.

To create a group, enter a group name and the player names separated by commas. Invitees must accept the invitation in the **Invitations** list. Group members should be online on the same server when messages are sent.

## Message delivery and server compatibility

Messenger sends messages through the Minecraft server's private-message command. The default command is `msg`, which produces commands in the form `/msg <player> <message>`. Change the command in **Settings → Tools** if your server uses another compatible command.

The server's command must accept the form `/command <player> <message>` and deliver private messages between players. Some server plugins change private-message formats and may prevent Messenger from recognizing incoming messages.

Group messages and invitations are sent as separate private messages to online members. The server does not provide Messenger with delivery receipts, and offline players do not receive queued messages. Players without Messenger may see the group's text markers in private messages. Group membership is set when the group is created; leaving a group removes it locally and does not automatically notify the other members.

## Local data and privacy

Messenger stores chat history, friends, groups, and settings locally under `config/messenger/`. History is kept separately for each server and Minecraft account in `config/messenger/history/`. Chat exports are written to `config/messenger/exports/`.

These files contain message text in readable JSON and are not encrypted. Messenger does not use a separate chat-hosting service. Quotes and emoji are sent as text; reply quotes are limited to 48 characters.

## Building from source

You need JDK 25 and Gradle 9.5.1 or a compatible newer version. From the project root, run:

```bash
gradle build
```

The compiled mod JAR is written to `build/libs/`.

## License

No license is specified in the source archive. Add a `LICENSE` file to the repository if you intend to publish the source under a particular license.
