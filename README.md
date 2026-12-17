# Active Directory Labs

Practical lab notes by **Wahid Pasha**, Network / IT Support Engineer based in Riyadh, Saudi Arabia.

## Topics

### 1. Users & Groups
- Create user accounts with naming standards
- Security groups for departments and permissions
- Add/remove users from groups
- Password reset and account unlock procedure

### 2. Organisational Units (OUs)
- OU structure by department and location
- Move users and computers into correct OUs
- Delegate basic administration where required

### 3. Group Policy (GPO)
- Password policy basics
- Drive mapping and desktop settings
- Apply GPO to OU and verify with `gpupdate /force` and `gpresult /r`

### 4. DNS with Active Directory
- AD-integrated DNS zones
- Client DNS pointing to domain controller
- Verify with `nslookup` and domain join test

### 5. Common Support Tasks
| Task | Check |
|---|---|
| User cannot log in | Account locked, password expired, Caps Lock, network/DNS |
| Drive not mapping | Group membership, GPO applied, permissions |
| PC not joining domain | DNS settings, time sync, credentials, OU permissions |

## Skills Practised
Active Directory · Users & Groups · OUs · Group Policy · DNS · Windows support

## Author
Wahid Pasha — Network Engineer, Riyadh, Saudi Arabia  
GitHub: [@wahidpasha-network](https://github.com/wahidpasha-network)
