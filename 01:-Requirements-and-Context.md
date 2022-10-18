# Requirements and Context
## Functional Requirements
1.1. The users shall be able to log in/register.

1.2. The administrator shall be able to log in.

1.2. The users shall be able to download/upload/search CAFF files.

1.3. The users shall be able to add comments for CAFF files.

1.4. The administrator shall be able to modify user data.

1.5. The administrator shall be able to remove user.

1.6. The administrator shall be able to remove CAFF files.

Note: Removing a CAFF file also removes the comments added to it earlier.

### User Management Use Cases

User management use cases based corresponding to functional requirements:

![user management use cases](https://github.com/AdamZsofi/thyme-compsec/blob/main/doc/img/usecases-1.png)

### Functional Use Cases

Functional use cases based corresponding to functional requirements:

![functional use cases](https://github.com/AdamZsofi/thyme-compsec/blob/main/doc/img/usecases-2.png)
## System Context

![system context](https://github.com/AdamZsofi/thyme-compsec/blob/main/doc/img/system-context.png)
## Safety Requirements
### Confidentiality
2.1. The users shall not be able to see each other's passwords.

2.2. The users shall not be able to see other's downloads.

2.2. The users shall not be able to see other's search history.

2.3. Only administrators shall be able to see the logs.

### Integrity
3.1. Only administrators shall be able to remove user.

3.2. Only administrators shall be able to modify user data.

3.3. Only administrators shall be able to remove CAFF files.

3.4. Comments on CAFF files shall not be modified.

3.5. Uploaded CAFF files shall not be modified.

### Availability
4.1. Users can add new CAFF files at any time.

4.2. Administrators can remove new CAFF files at any time.

### Authentication
5.1. Users are only able to do anything else after logging in.

5.2. Users are able to register themselves.

(Note: administrator accounts shall be created artificially before starting the service.)

### Authorization

6.1. Every feature shall be bound to roles. _(user or administrator)_

### Auditing
7.1. User activities shall be logged.

7.2. Administrator activities shall be logged.

## Security Goals
- access control (both for user/administrator roles)
- secure data storage (for user data and CAFF files)
- logging