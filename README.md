# Active Directory Home Lab

## Overview
A fully functional Windows Server 2022 Domain Controller with a Windows 10 client joined to the `corp.local` domain. Demonstrates OU design, user/group management, and domain joining.

## Architecture
- **DC01** (192.168.56.10): Windows Server 2022 - Domain Controller + DNS
- **Win10-Client** (192.168.56.11): Windows 10 Pro - Domain Member

## OUs and Structure
| OU | Purpose |
|---|---|
| OU=Users &gt; OU=IT | IT department accounts |
| OU=Users &gt; OU=HR | HR department accounts |
| OU=Groups | Security groups for access control |

## Users Created
| Name | Username | Department | Groups |
|---|---|---|---|
| John Doe | jdoe | IT | VPN-Access |

## Key Skills Demonstrated
- AD DS installation and forest creation
- DNS configuration for domain services
- OU design for enterprise organization
- User and security group management
- Domain joining and client configuration

## Screenshots
*(Add your screenshots here)*

## How to Reproduce
1. Install Server 2022 on DC01
2. Run the PowerShell script in `/scripts/Install-ADDS.ps1`
3. Create OUs and users as documented above
4. Join Win10-Client to `corp.local`
