## Command Injection vulnerabilities

To understand how to use this vulnerability we need to create a page that has search properties. Something like this php file will work 

![{E2D18E7F-7CB8-489E-A2F2-71A4CDFD7F33}](https://github.com/user-attachments/assets/51f25656-3d62-4fa1-bc9e-eb069746112c)

this php file is connected to rockyou.txt so when you search a term, a list of possible passwords that are associated with the word appear. Such as this: 

![{E8C3058D-10AD-4AEC-9E35-11246754A0A9}](https://github.com/user-attachments/assets/1610900e-8b3b-405c-94dd-ec29c0b83580)

However, do to this being a vulnerable website, we can use the ; symbol to pass our own command that will run on the host server after the search term. Such as this: 

![{21FF4500-64AC-4BA9-9CC4-F888F2AD0263}](https://github.com/user-attachments/assets/bd4f4115-cbd6-4bcc-8f73-0f8998a6c6ee)

having this semicolon is basically a command separator and since the first search term is technically a command ran against the webserver, the ; will be able to have multiple commands pass to the webserver 