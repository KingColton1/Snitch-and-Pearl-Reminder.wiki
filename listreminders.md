The `/listreminders` command is used to display a list of reminders that you have created using the bot. It supports filtering reminders for pearls, snitches, or both. Additionally, when listing snitch reminders, you can filter them by a specific namelayer.

## Command Structure

### Subcommands

The `/listreminders` command includes three subcommands to filter the type of reminders displayed:

- `/listreminders pearl`
  - Displays all reminders related to pearls.
- `/listreminders snitch`
  - Displays all reminders related to snitches.
  - Optionally, you can filter by namelayer using the `namelayer` option.
- `/listreminders all`
  - Displays all reminders, including both pearls and snitches.

### Options

- **namelayer**: You can specify a namelayer to filter snitch reminders by a specific group. (optional for snitch subcommand)

## Example Usage

### Pearl Reminders

```bash
/listreminders pearl
```

This will display a list of reminders related only to pearls.

### Snitch Reminders

```bash
/listreminders snitch
```

This will display all snitch reminders.

## Snitch Reminders Filtered by Namelayer

```bash
/listreminders snitch namelayer: example-group
```

This will display all snitch reminders that are associated with the namelayer `example-group`.

### All Reminders

```bash
/listreminders all
```

This will display all reminders, including both pearl and snitch reminders.

## Features

- **Pagination:** The list of reminders is displayed with a maximum of 5 reminders per page. If the number of reminders exceeds 5, the bot will create multiple pages for navigation.
- **Sorting:** Reminders are automatically sorted by their expiration date, so you can easily see which reminders are about to expire.
- **Embed Response:** The reminders are presented in an embedded message with details like the reminder name, expiration date, and for snitches, their namelayer and coordinates.

## Response Format

Depending on the subcommand used, the bot will display reminders in an embedded format:

- **Name:** The name of the reminder (pearl name or snitch name).
- **Expiration:** A human-readable timestamp indicating when the reminder will expire.
- **Namelayer & Coordinates (for snitch reminders only):** Displays the namelayer and coordinates of the snitch.

If the user does not have any reminders, the bot will respond with a red-colored embed notifying the user that their reminder list is empty.