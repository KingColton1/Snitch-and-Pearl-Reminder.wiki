# /showreminder Command

The `/showreminder` command allows users to retrieve a specific reminder about a **snitch** or **pearl** they have previously set using the bot. The user can look up reminders by name, and if needed, by the coordinates of a snitch (to distinguish between multiple snitches with the same name).

## Command Structure

`/showreminder`

### Options:

1. **name** (required):  
   - The name of the snitch or pearl reminder you want to look up.  
   - Example: `/showreminder name: MySnitch`

2. **coordinate** (optional):  
   - The coordinates of the snitch you want to look up, useful if you have multiple snitches with the same name.  
   - Example: `/showreminder name: MySnitch coordinate: -100,64,250`

## Example Usage:
 
```bash
/showreminder name: PearlRemind
```

This will return the details of the reminder with the name `PearlRemind`.

```bash
/showreminder name: MySnitch coordinate: -100,64,250
```

This will return details of the snitch reminder called `MySnitch` at coordinates `-100,64,250`.

## Command Behavior:

1. **User Input Matching**:  
   The command retrieves all reminders stored in the bot's database and decrypts them. It compares the provided input (`name` and optionally `coordinate`) with the stored data to find a match.

2. **Reminder Details**:  
   If a match is found, the reminder details are formatted into a response and sent back to the user. The bot checks if the reminder is set to send a message to a specific channel or as a DM.

3. **Output Example**:  
   If the user has a valid reminder for a snitch or pearl, the message will display the following information:  
   - The **name** of the reminder.  
   - The **type** of reminder (either **snitch** or **pearl**).  
   - The **expiration time** relative to the current time.  
   - Where the user will receive the reminder (in a specific **channel** or via **DM**).

4. **Example Response**:  
   - For a snitch reminder:  
     "`MySnitch` snitch at coordinates (-100, 64, 250) is expiring in 2 days, you will be reminded in `#reminders-channel`."
   - For a pearl reminder:  
     "`PearlName` pearl is expiring in 3 hours, you will be reminded in your DM."

5. **Error Handling**:  
   - If no matching reminder is found:  
     "`SnitchName` is not found, please try again (double check what you typed)."
   - If the user provides both name and coordinates and no match is found:  
     "`SnitchName` and `-100, 64, 250` coordinate are not found, please try again (double check what you typed)."