# Requirements and Context
## Functional Requirements
1.1. The users shall be able to log in/register.

1.2. The users shall be able to download/upload/search CAFF files.

1.3. The users shall be able to add comments for CAFF files.

1.4. The administrator shall be able to modify/delete TODO data.

TODO modify diagram based on decision on admin stuff

![use cases](https://github.com/AdamZsofi/thyme-compsec/blob/main/doc/img/use-cases-1.png)
## System Context

![system context](https://github.com/AdamZsofi/thyme-compsec/blob/main/doc/img/system-context.png)
## Safety Requirements
TODO use cases döntéstől az adminok adatos cuccairól függ némelyik req

### Confidentiality
TODO are we going to use passwords?

2.1. The users shall not be able to see each other's passwords.

2.2. The users shall not be able to see other's downloads.

2.2. The users shall not be able to see other's search history.

2.3. Only administrators shall be able to see the logs.

### Integrity
3.1. Only administrators shall be able to remove TODO data.

3.2. Only administrators shall be able to modify TODO data.

### Availability
TODO depends on admin modify data thing

4.1. Administrators can add new CAFF files at any time

4.2. Administrators can remove new CAFF files at any time

4.3. Administrators can modify new CAFF files at any time

### Authentication
5.1. Users are only able to do anything else after logging in.

5.2. Users are able to register themselves.

5.3. Administrator rights shall only be given by other administrators.

(Note: For 5.3., an "original" administrator account shall be created artificially)

### Authorization

TODO ???
6.1. 

### Auditing
7.1. User activities shall be logged.

7.2. Administrator activities shall be logged.

## Security Goals
- access control (both for user/administrator roles)
- secure data storage (for user data and CAFF files)
- logging