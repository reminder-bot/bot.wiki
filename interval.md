# interval Command

The `interval` command is the most trivial way to set repeating reminders. It works in servers and DMs. Patreon is required on the officially hosted version to use this command.

## Arguments

### user/channel
*optional*

Provide an alternative user or channel to send the reminder to. By default, this is the current channel the command is being performed in.

### time of reminder

The time that the first reminder should be set for. Supports our [displacement format](https://github.com/reminder-bot/bot/wiki/Time-Processing#displacement-format) and [absolute format](https://github.com/reminder-bot/bot/wiki/Time-Processing#absolute-format)

### interval

The time between reminders sending. Supports our [displacement format](https://github.com/reminder-bot/bot/wiki/Time-Processing#displacement-format). Must be greater than 800 seconds

### message

The message to be sent when the reminder occurs

## Notes

* This command is not recommended. Use the newer and more intuitive natural command or the web dashboard instead
* This command is internally identical to the [remind](https://github.com/reminder-bot/bot/wiki/remind) command, except it takes one more parameter

## Bugs

* No bugs yet