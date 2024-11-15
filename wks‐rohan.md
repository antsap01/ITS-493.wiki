## Getting to our pivot point

with the loot we have, we can SSH into fw-rivendell 

![{83133930-F1D3-471A-98D1-F5CE72FFCD11}](https://github.com/user-attachments/assets/67e95ba1-2682-4414-916b-0cd5ee75c931)

once in here, we can now ssh into shadowfx with the loot we found in shadowx. 

![{FD6DB040-2CE3-4A12-9256-5D45D85375E1}](https://github.com/user-attachments/assets/1658b659-9d2d-4f54-8071-94c996fd4f78)

the user in shadowfx is theoden 

## Server Enumeration

On elrond@wp-rivendell run this command 

![{386E72B0-FF7B-419D-88B4-BD3CAA5B808F}](https://github.com/user-attachments/assets/aa00eabf-6f6d-47cd-99b7-2ad46110aa0b)

this will give you this output 

![{D02DE589-F4DD-4914-B7FE-1EA74468C00C}](https://github.com/user-attachments/assets/a826ca76-7cc1-4067-8d18-9cb5ed8cf2e3)

with this we see a lot of ports but for now lets focus on the RDP port 3389. Open up a proxy using port forwarding like this 

![{75FF4F68-467A-4BE6-A3F9-480354663D13}](https://github.com/user-attachments/assets/12822357-e0bf-44aa-be94-50ca94f97789)

and then run an nmap command that looks like this 

![{68EBD1E9-5193-4851-B2E3-A56C54763CA9}](https://github.com/user-attachments/assets/6cfd4b2d-b2d3-4b86-ac86-3b4b5739d4fd)

with this we can determine the the windows server is hosting active directory which means that there is an admin user we have to look for in order to get into wks-rohan 

using some logic, we know that the admin user has to be -adm and with some guessing and using previous loot, I can guess that the user would be theoden-adm and the password would be the same password that would get you into shadowfx (password in screenshot bellow)

![{F01952AF-708B-4520-A882-A7B9D41C6CFB}](https://github.com/user-attachments/assets/f099128f-5ab5-491e-8705-8b0c9ac3e4dc)

with this we can ssh into this account from the firewall to get our privilege escalation 

![{CF2BF0FB-358A-4D57-8370-5401C96301C5}](https://github.com/user-attachments/assets/853cd3ed-d2d1-4ae7-82c0-48a5f44153c7)

here is the root flag

![{0752A346-41B3-4C76-A2D4-60654F5C7742}](https://github.com/user-attachments/assets/8bbd37e2-2520-4a4f-a0b2-1ad28da29009)








