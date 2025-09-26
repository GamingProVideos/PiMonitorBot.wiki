# Troubleshooting

## Common Issues

1. **Permission Denied with `sudo tee`**
   - Make sure the bot user has sudo permissions for fan control files.

2. **Missing hwmon Files**
   - Fan monitoring may fail if `/sys/class/hwmon/hwmon2/fan1_input` does not exist.

3. **Discord Bot Not Responding**
   - Check your bot token and server permissions.
