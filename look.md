# look Command

The `look` command is one of the ways to check any reminders that are on a channel. It provides information about the reminders including the message and some detail of the time.

## Arguments

* All arguments to this command are optional, and order of arguments does not matter

### channel
*optional*

A mention of the channel to check reminders from. Defaults to the channel the command was used in

### count
*optional*

A number specifying the number of reminders to show. Defaults to show all reminders

### enabled
*optional*

By writing `enabled`, the command will only display enabled reminders

### time
*optional*

By writing `time`, the command will show the exact time rather than the displacement from now

## Notes
* No notes yet

## Bugs
* There is a known issue where the displacement will be incorrect. Please report occurances of this issue with screenshots of the reported displacement and the actual time