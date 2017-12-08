Each log message has an associated log level, and which messages are actually stored in the "log" table is determined by the "log_level" value in the "config" table.

There are 6 log levels in decreasing severity.
EMERGENCY = 0
ERROR = 1
WARNING = 2
DEBUG1 = 3
DEBUG2 = 4
AUDIT = 5

So, if you want to see every little message, set "log_level" to 5.
If you want to see only EMERGENCY, set the log_level to 0.

Standard operation should be level 2, so you get warnings, errors, and emergencies.

The higher levels are useful for debugging the server code.
