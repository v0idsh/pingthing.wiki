The bot allows you to create reminders that will be sent in a specific channel in your server.

<div align="center">
<a href="https://github.com/user-attachments/assets/ae232745-2a57-4498-b22e-c1de022e6ec6" target="_blank" rel="noopener">
<img width="500" alt="Using PingThing with slash commands" src="https://github.com/user-attachments/assets/ae232745-2a57-4498-b22e-c1de022e6ec6" />
</a></div>

## Creating reminders
To create a reminder, run `/ping create` and attach the following required parameters:

- `when`: When to send the reminder
    - Use `yyyy-mm-dd hh:mm` or ISO for exact dates,
    - or relative times *(in 5 minutes, tomorrow 9pm, saturday 10pm)*
- `repeat`: How often to repeat the reminder
    - Options: `none`, `daily`, `weekly`, `monthly`
- `message`: The reminder content
- `channel`: Which channel to send the reminder in

You'll get both a message in the channel, and a toast notification.
<div align="center">
<a href="https://github.com/user-attachments/assets/6da1f20d-5b6f-4882-b85d-f09e8dbbd40f" target="_blank" rel="noopener">
<img width="700" alt="PING PING PING" src="https://github.com/user-attachments/assets/6da1f20d-5b6f-4882-b85d-f09e8dbbd40f" />
</a></div>

Examples:
```
/ping create when:saturday 10pm repeat:weekly message:Clean cat litter box! channel:#general
/ping create when:2025-11-25 13:45 repeat:daily message:Work meeting channel:#work
/ping create when:in 5 minutes repeat:none message:Turn off stove! channel:#general
```

## List reminders
To list all active reminders in the current server, run `/ping list`. The active reminders will be listed in the following format:

| Index ID | Reminder message | Target channel | Next run time    | Schedule type | 8-digit Preview of Supabase ID |
|----------|------------------|----------------|------------------|---------------|--------------------------------|
| 1        | PING PING PING   | #general       | Nov 29, 11:54 PM | (daily)       | 9eb11665                       |

<div align="center">
<a href="https://github.com/user-attachments/assets/afa8467a-3b41-4b2f-b665-a401827ba44b" target="_blank" rel="noopener">
<img width="500" alt="List reminders" src="https://github.com/user-attachments/assets/afa8467a-3b41-4b2f-b665-a401827ba44b" />
</a></div>

## Delete reminders
To delete a reminder, run `/ping delete` followed by its index ID from the above generated list. Upon deleting, you'll get a message with a confirmation.

## Customizing slash commands
You can customize the slash commands however you want to before deploying the server.

To customize the commands, edit [**./scripts/register-commands.ts**](https://github.com/v0idsh/pingthing/blob/main/scripts/register-commands.ts), which is where they are registered. You'll also need to update all `route.ts` files if you change many things.

Don't forget to re-run the command registration once you're done!
```bash
npx tsx scripts/setup.ts
```