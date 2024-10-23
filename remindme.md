# /remindme Command

**/remindme** is a command used by a user to create a new reminder for a pearl or snitch in a Discord server or the bot's direct messages (DM). This command allows users to set up reminders for important game events, such as when a pearl or snitch is about to expire. The reminders can be sent as DM or posted to a specified channel.

## Command Structure

The `/remindme` command has two subcommands:
- Pearl Reminder (`/remindme pearl`)
- Snitch Reminder (`/remindme snitch`)

### /remindme pearl

This subcommand is used to create a reminder for a pearl. Users must provide:

- **Pearl Name:** A descriptive name for the pearl (required).
- **Expiration Time:** When the pearl is set to expire (required, format: `DD/MM/YYYY HH:MM`).
- **Schedule Reminder:** The interval before expiration when the reminder should be sent (required, with multiple options such as `5 days before`, `1 hour before`).
- **DM Option:** Whether the reminder should be sent via DM (required).
- **Channel:** If the DM option is set to `false`, the user must specify a channel where the reminder will be posted.

### /remindme snitch

This subcommand is used to create a reminder for a snitch. Users must provide:

- **Snitch Name:** A descriptive name for the snitch (required).
- **Namelayer:** The namelayer (or group) the snitch belongs to (required).
- **Coordinates:** The in-game coordinates of the snitch (required).
- **Expiration Time:** When the snitch is set to expire (required, format: `DD/MM/YYYY HH:MM`).
- **Schedule Reminder:** The interval before expiration when the reminder should be sent (required, with multiple options such as `1 week before`, `1 day before`).
- **DM Option:** Whether the reminder should be sent via DM (required).
- **Channel:** If the DM option is set to `false`, the user must specify a channel where the reminder will be posted.

## Command Workflow

Upon executing the command, the following steps occur:

1. **User Input:** The user selects either `pearl` or `snitch` and provides the required details based on the subcommand chosen.
2. **Expiration Validation:** The command checks the expiration time format using `timeConverter` function. If the format is incorrect, an error message is returned.
3. **Schedule Calculation:** The command calculates the reminder schedule using `calculateSchedule` function, ensuring the reminder is triggered at the correct time before the expiration.
4. **Data Encryption:** The user's inputs, such as user ID, server ID, and reminder details, are encrypted using `encryptData` function to securely store them in the database.
5. **Database Storage:** The encrypted data is stored in the database by calling `addRow` function.
6. **Confirmation:** The user receives a confirmation message upon successful reminder creation.

## Example

### Pearl Reminder Creation

```bash
/remindme pearl 
    name: "My Pearl" 
    expiration: "15/12/2024 18:00" 
    schedule-reminder: "1 day before" 
    dm: true
```

This command sets up a reminder for "My Pearl" to be sent as a DM 1 day before the expiration time on 15th December 2024, 18:00.

### Snitch Reminder Creation

```bash
/remindme snitch 
    name: "Snitch A" 
    namelayer: "Group Alpha" 
    coordinate: "-250, 64, 102" 
    expiration: "20/11/2024 14:30" 
    schedule-reminder: "2 days before" 
    dm: false 
    channel: #snitch-alerts
```

This command sets up a reminder for "Snitch A" located at coordinates `-250, 64, 102`, belonging to "Group Alpha". The reminder will be posted in the `#snitch-alerts` channel 2 days before the expiration time on 20th November 2024, 14:30.

## Error Handling

If there is an issue with the expiration format, such as an incorrect date or time format, the command responds with:

`There is a problem with expiration format, please follow DD/MM/YYYY HH:MM format. For example: 20/04/2025 15:20`

If there is an error saving the reminder in the database, the user is notified with an error message:

`Error creating reminder, try again later.`

## Notes

- The reminders are securely encrypted before being stored in the database.
- The bot supports reminders both through DM and in specific channels.