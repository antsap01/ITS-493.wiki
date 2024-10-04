## Scenario 1, the Forward Tunnel

Our first scenario involves a target based web server listening only to localhost.  We do have SSH access as a limited user to that host but cannot browse directly to the vulnerable web service.

We will use an SSH forward tunnel to make this happen.

SSH into a server using creds, in this case we are sshing into rocky 

after this create a new directory, go into it and create some html content. After that launch a webserver using python 3 on a random high port, such as this: 

![image](https://github.com/user-attachments/assets/092a058c-fb41-4828-b535-78c7c39e5e33)




## Scenario 2, the Reverse Tunnel


