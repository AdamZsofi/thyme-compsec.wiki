# Threat Assessment
## Assets
Assets of the system can be divided into three groups

- physical assets: web server, web client
- human assets: user, administrator (?TBD)
- logical assets: see the data flow diagram below

![data_flow](https://user-images.githubusercontent.com/60302461/195169348-29bf26df-65cf-45aa-a7f1-241dca8ec626.png)

There are three separate data sources in our system: one for user data, one for CAFF files and one for CAFF comments.
In case of a HTTP request from the web client, the web server shall check if the user is logged in.
The logging mechanism is supported by an authenticator component, which communicates with the user data handler to know, if the user has account to the service at all.

In case of successful login, the users can do three actions with our three data handlers:

1. view/modify user data (e.g. change username)
2. view/modify CAFF files (users can upload/download/search CAFF files)
3. view/modify comments connected to the CAFF files (e.g. add comment or see other's comments)

These three actions require access control, which is done by the access controller component, which receives access information from the user data.

## Attacker Model
The attacker is being modeled via the STRIDE framework:

1. Spoofing: anyone can pretend to be _another_ user in the system. One user can try to view other users' data or even modify these. More dangerous case is when one normal user wants to pretend that he/she is an administrator (because an administrator has access to most of the data in the system). Other scenario is that user wants to write a comment/upload an image in the name of someone else. But other logical components can be spoofed as well, e.g. the comment handler.
2. Tampering: tampering mostly affects the databases in the system. Lot of data can be tampered in the databases, including the image files, the comments (all the metadata, e.g. the author or the creation date, which is another threat (repudiation)) and the user data as well (e.g. usernames, passwords etc.).
3. Repudiation: repudiation can happen in cases when the logging system does not operates correctly. All user actions shall be logged and the log files shall be not modified by anyone who has no access to them (the case of administrators shall be checked as well, the best would be, when no log file can be deleted at all.).
4. Information disclosure: TBD
5. Denial of service:
6. Elevation of privilege:

## Features for Prevention
TBD
