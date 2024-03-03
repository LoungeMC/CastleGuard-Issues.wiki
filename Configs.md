# Configs
## Default Config
Last Updated for 1.0 Release

```yaml
config-version-dont-change: '1'
enabled: false
mode: whitelist
kick-messages:
  default: You are not whitelisted on this server.
  whitelist: You are not whitelisted on this server.
  alpha: Server in Closed Alpha.
  beta: Server in Closed Beta.
  staff-only: Server is limited to staff-only.
  lockdown: Server is in admin-only lockdown.
extras:
  verbose: false
```
## Example Configs
### Admin-only access (lockdown) and enabled

```yaml
config-version-dont-change: '1'
enabled: true
mode: lockdown
kick-messages:
  default: You are not whitelisted on this server.
  whitelist: You are not whitelisted on this server.
  alpha: Server is in Closed Alpha.
  beta: Server is in Closed Beta.
  staff-only: Server is limited to staff-only.
  lockdown: Server is in admin-only lockdown.
extras:
  verbose: false
```

### Beta access to a new server that you're testing semi-publicly
```yaml
config-version-dont-change: '1'
enabled: true
mode: beta
kick-messages:
  default: You are not whitelisted on this server.
  whitelist: You are not whitelisted on this server.
  alpha: Server is in Closed Alpha.
  beta: Server is in Closed Beta.
  staff-only: Server is limited to staff-only.
  lockdown: Server is in admin-only lockdown.
extras:
  verbose: false
```
