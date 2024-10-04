## Scenario 1, the Forward Tunnel

Our first scenario involves a target based web server listening only to localhost.  We do have SSH access as a limited user to that host but cannot browse directly to the vulnerable web service.

We will use an SSH forward tunnel to make this happen.

SSH into a server using creds, in this case we are sshing into rocky 

after this create a new directory, go into it and create some html content. After that launch a webserver using python 3 on a random high port, such as this: 

![image](https://github.com/user-attachments/assets/092a058c-fb41-4828-b535-78c7c39e5e33)

In order to use port forwarding on this server in order to retrieve the content that was created in the html file, do the following 

![image](https://github.com/user-attachments/assets/0bc4bc3e-99c3-43e9-8d58-50098edcca53)

this is a ssh command that does port forwarding on the target machine. The -N flag says do not execute a remote command and the -L flag binds kali local address 0.0.0.0 port 8100 to remote address 10.0.17.200 port 8100

run this command and then go to another terminal in kali and run this: 

![image](https://github.com/user-attachments/assets/00fe528f-521b-4301-a5d8-417709a22708)


## Scenario 2, the Reverse Tunnel



