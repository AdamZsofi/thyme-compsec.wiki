# Threat Assessment
## Assets
Assets of the system can be divided into three groups

- physical assets: web server
- human assets: user, administrator
- logical assets: see the data flow diagram below

![data_flow_diagram](https://user-images.githubusercontent.com/60302461/196505061-97c06c54-e2e7-41a6-bd1c-52be77335e94.png)

There are three separate data sources in our system: one for user data, one for CAFF files and one for CAFF comments.
In case of a HTTP request from the web client, the web server shall check if the user is logged in.
The logging mechanism is supported by an authenticator component, which communicates with the user data handler to know, if the user has account to the service at all.

In case of successful login, the users/administrators can do three actions with our three data handlers:

1. administrators can view/modify user data
2. users can view/add CAFF files
3. users can view/add comments connected to the CAFF files

These three actions require access control, which is done by the access controller component.

## Attacker Model
The attacker is being modeled via the STRIDE framework:

1. Spoofing: anyone can pretend to be _another_ user in the system. One user can try to view other users' data or even modify these. More dangerous case is when one normal user wants to pretend that he/she is an administrator (because an administrator has access to most of the data in the system). Other scenario is that user wants to write a comment/upload an image in the name of someone else. But other logical components can be spoofed as well, e.g. the databases.
2. Tampering: tampering mostly affects the databases in the system. Lot of data can be tampered in the databases, including the image files, the comments (all the metadata, e.g. the author or the creation date, which is another threat (repudiation)) and the user data as well (e.g. usernames, passwords etc.).
3. Repudiation: log files can be modified.
4. Information disclosure: all information in our system can be disclosed, e.g. passwords, log files or other user data.
5. Denial of service: can happen when the system is attacked with DoS/DDoS attacks, with sending too much HTTP requests.
6. Elevation of privilege: elevated privilege in our system means that one user gains administrator rights, e.g. exploits some kind of vulnerability to gain access to system resources that are protected (e.g. databases). 

## Features for Prevention
- realize authentication (password-based with hashing, salting, password policy) to prevent spoofing attacks
- realize role-based authentication for user and administrator roles
- activities shall be logged
- databases shall be password protected
- prepared statements on the server to prevent SQL injection attacks
- use compiler security features for the native component to make binary exploitation harder (e.g. `-fstack-protector`, `-mshstk`, `fsanitize=cfi`)
- HTML encoding to prevent stored XSS attacks
- bcrypt to safely hash passwords