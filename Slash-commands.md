The bot allows you to create reminders that will be sent in a specific channel in your server.

<div align="center>
<a href="https://github.com/user-attachments/assets/ae232745-2a57-4498-b22e-c1de022e6ec6" target="_blank" rel="noopener">
<img width="500" alt="Using PingThing with slash commands" src="https://github.com/user-attachments/assets/ae232745-2a57-4498-b22e-c1de022e6ec6" />
</a></div>

## Creating reminders
To create a reminder, run `/ping create` and attach the following parameters:

- `when` *(required)*: When to send the reminder
    - Format: ISO or `yyyy-mm-dd hh:mm`
- `repeat` *(required)*: How often to repeat the reminder
    - Options: `none`, `daily`, `weekly`, `monthly`
- `message` *(required)*: The reminder content
- `channel` *(required)*: Which channel to send the reminder in

Example:
```
/ping create when:2025-10-22 20:00 repeat:daily message:Work out before going to bed! channel:#general
```

## List reminders
To list all active reminders in the current server, run `/ping list`.

This command will list the active reminders together with their details:
- Reminder message
- Target channel
- Next run time
- Schedule type
- Reminder ID

## Delete reminders
To delete a reminder, run `/ping delete` followed by its specific ID. You can get its ID from the list output.

## Customizing slash commands
You can customize the slash commands however you want to before deploying the server.

To customize the commands, edit [**./scripts/register-commands.ts**](https://github.com/v0idsh/pingthing/blob/main/scripts/register-commands.ts), which is where they are registered. You'll also need to update all `route.ts` files if you change many things.

Don't forget to re-run the command registration once you're done!
```bash
npx tsx scripts/setup.ts
```