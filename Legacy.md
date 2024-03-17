Castle Guard is undergoing a significant overhaul to be much more powerful and effective than it was before. The sections below apply to the 1.0 release; however, the 2.0 releases will not work with the below.


## Commands
| Command | Options | Explaination | 
| :----: | :----: | :---:|
| `/castleguard reload` | - | Reload Plugin Config |
| `/castleguard getmode` | - | Gets the current enabled mode and checks if valid |
| `/castleguard getenabled` | - | Returns the enabled status of the custom whitelist |
| `/castleguard version` | - | Current loaded version of the plugin | 
| `/castleguard setenabled` | True/False | Enables/Disables Whitelist |
| `/castleguard setmode` | alpha/beta/whitelist/staff/lockdown | Sets the whitelisting mode (if enabled) |


## Configs
See the [default config](https://github.com/LoungeMC/CastleGuard-Issues/wiki/Configs) page for example configs. Make sure to `/castleguard reload` after it's been updated to take effect.

## Permissions
| Permission| Explaination | 
| :----: | :----: |
| castleguard.admin | Lockdown access and access to `/castleguard` commands |
| castleguard.staff | Access to staff mode whitelisting |
| castleguard.alpha | Alpha access whitelisting |
| castleguard.beta | Beta access whitelisting |
| castleguard.join | General whitelisting | 

## Modes
| Mode | Who Can Join |
| :----: | :----: |
| alpha | alpha, staff, admin | 
| beta | alpha, beta, staff, admin |
| whitelistlist | whitelist, staff, admin |
| staff-only | staff, admin | 
| lockdown | admin |
