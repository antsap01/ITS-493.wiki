## File Inclusion Vulnerabilities 

Create a PHP webserver named index.php in order to begin to understand this vulnerability. Put this inside the index.php file 

![{17A20474-AAFE-4F36-B043-B8D52B6FF245}](https://github.com/user-attachments/assets/42ce5aca-5f37-4735-ab32-350facc0805e)

Once this is created, create 3 pages called page1.html, page2.html, and page3.html (they don't need to be special)

next open up a webserver using php by running the following command `php -S 127.0.0.1:9000`

this will allow you to see those html files you created as well as how the php file works

## Exploitation 

In this case, the server is vulnerable towards file inclusion which means we can easily inject a command within the url of the webserver to grab files on the webserver. An example of this are in the pictures below 

![{A5B08D22-A8C2-4CED-80A3-1D89E8F6CA6B}](https://github.com/user-attachments/assets/ee79510e-63ca-4eb7-a332-81e32809302a)

![{77D49EC3-8491-467F-8525-560A25C8EF50}](https://github.com/user-attachments/assets/96151f49-a58c-403a-9dfd-05d6ea1ccdb1)

Another way this could be exploited is by passing another webserver into the url to access a remote webserver. 

To do this create a webserver using python: this can be done by doing the following. `python3 -m http-server 8000`

this will create another webserver which can be used to run remote shell commands onto the host server of the php server. 

to do this go into the php.ini file and turn on allow_url_include 

![{55A2D844-9853-4C7B-B438-4907FC2DFCD8}](https://github.com/user-attachments/assets/293db1c8-1977-4bc7-b2f0-285e57ba4661)

after this create another php file called rfi.php and add a php file that runs any command of your choice against the vulnerable webserver. an example of a rfi.php file can be something like this: 

![{9136C941-7D78-4E31-A913-1AF38B761DFC}](https://github.com/user-attachments/assets/7a8abeed-dacd-419d-b218-c09c9352c837)

once this is created, do the following in the url of the php server

![{076BAFC9-3883-483E-AE3E-943D6EB3CED6}](https://github.com/user-attachments/assets/5a01faf6-bac8-4ec9-832e-2a590de1073a)

doing this will run the php file and execute it on the webserver that is hosting the vulnerable php file. 

 



