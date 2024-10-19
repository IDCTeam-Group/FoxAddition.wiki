# 🔑 Permissions
- **foxac.notifications** - See the notify message.
- **foxac.command** - Permission used to use any commands of **FoxAddition**.
- **foxac.bypass.<category>** - Bypass a category of checks, you can use `*` to bypass all checks. For ex. **foxac.bypass.\*** (bypass all checks) or **foxac.bypass.badpackets** (bypass all badpackets check).

# 🌴 Commands
- **/foxaddition notify** - Send a notify to all users with the permission `foxac.notifications`.
- **/foxaddition verbose** - Enable/Disable the verbose output.
- **/foxaddition reload** - Reload configuration files.  `(Only Legacy: if you use FileWatcher, this reload automatically)`
- **/foxaddition discordtest** - Test DiscordSRV hook to see if this works correctly. `(Only Legacy)`