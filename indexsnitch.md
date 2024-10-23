The **/indexsnitch** command is used to index all snitch logs from a specified channel. The command extracts and stores snitch data from messages in the channel and sets a default reminder to notify the user 5 days before the snitch expires (4 weeks from the current date).

## Command Options

- **`channel`**: The channel from which to index snitch logs. This is a required option where the bot will search for snitch-related messages to index.

## Command Execution Flow

1. **Channel Selection**: The user chooses a channel containing snitch logs for the bot to index.

2. **Initial Response**: The bot confirms that it has started indexing the selected channel with a message only the user can see.

3. **Snitch Data Extraction**: The bot scans messages in the channel to find snitch logs, extracting key details like the snitch's name, coordinates, and the group it belongs to.

4. **Handling Unnamed Snitches**: If a snitch log doesn't have a name, the bot assigns a unique name by appending a number to the group's name (e.g., `group-1`, `group-2`).

5. **Duplicate Detection**: The bot checks its database to avoid indexing snitches that have already been stored, ensuring no duplicates are added.

6. **Database Storage**: The bot securely stores the indexed snitch data in its database and sets a reminder 5 days before the snitch is set to expire (4 weeks from now).

7. **Message Fetching**: The bot processes messages in batches until it has scanned all available messages in the selected channel.

8. **Final Response**: Once indexing is complete, the bot sends a follow-up message summarizing the number of snitches it indexed, or letting the user know if no new snitches were found.

## Example Usage

```bash
/indexsnitch channel: #snitch-logs
```
The bot will begin indexing all snitch logs in the `#snitch-logs` channel, checking for new snitch coordinates and adding them to the database.

## Error Handling

The command does not perform additional validation on the selected channel beyond checking for messages matching the snitch log format. If no snitch logs are found or if all logs are duplicates, the user will receive a message indicating no new snitches were indexed.

## Key Points

- **Default Reminder**: A reminder is automatically set for 5 days before each snitch's expiration (4 weeks from the current time of indexing).
- **Duplicate Detection**: The command ensures that duplicate snitches (based on coordinates) are not indexed again.
- **Ephemeral Replies**: All replies from the bot are ephemeral, meaning only the user who issued the command can see them.
- **Recursive Fetching**: The bot continues fetching messages until it has processed all available messages in the selected channel.
