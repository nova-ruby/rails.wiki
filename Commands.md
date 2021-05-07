# Commands

## Palette commands

### Kill Puma Server
A wrapper for `pkill -9 -f 'rb-fsevent|rails|spring|puma'`.

You can use this command for killing al the leftover processes that might cause issues after for example a Nova crash.