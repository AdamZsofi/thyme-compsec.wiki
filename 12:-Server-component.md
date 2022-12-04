# Project structure
We implemented the server component with Spring technology.
There are three main packages, one for the repositories, one for the domain and one for the controller (as it is recommended by the Spring documentation.)

## Repositoty
In the repositories we mainly use the auto-generated queries. In the `UserDataRepository` there is a `findUserDataByUsername` manually implemented query, but this is not a native query, but solved with the Spring `@Query()` annotation.

## Domain
The domain of the server contains the database entities, the parser handler and the security part of the server.

There are three entities in the database: `UserData`, `CaffFile` and `CaffComment`.
Each entity has a table representation in the database.
The `UserData` entity contains a `password` field, but note that the passwords are not stored in this database, this is only for receiving password over API calls.
One user can have own files (`ownFiles`) and downloadable files (`downloadableFiles`).
Files are represented in the database as a `CaffFile` table, which contains the path to the file and a public file name to the file and a join columnt to the `CaffComment` table.

The parser can be accessed via the `ParserController` class, which have public static methods for these purposes.
The built parser is in the `resources` folder.
The parsed files are saved into the storage folder represented by the `StorageFolder` component (this can be given as environment variable at the start of the server (`THYME_STORE`)).
Other information about the parser can be found in its [readme file]().

The `security` package contains a password encoder, which uses `BCryptPasswordEncoder` and an enumeration for the user roles in the application (`USER` and `ADMIN`).
The security configuration can be found here as well.
For the user management we user `InMemoryUserDetailsManager`, which is responsible for the user management (adds, removes, stores passwords via the password encoder etc).
The http security is configured here.
We use [`csrf`](https://docs.spring.io/spring-security/reference/features/exploits/csrf.html) for all the API calls (except, of course for the login requests).
The authorization is configured here (and at the controller part as well, when we have deviations from these main rules), we accept only authenticated requests.
We decided to use form login (instead of http basic), which is configured here (url, handlers etc) alongside the logout and exception handling.
All the necessary repositories and the user details manager is autowired here.

## Controller
The controller part contains four main controllers.
All the controllers contain exception handlers as well, which block all the messages.
In case of failures or errors, only `BAD REQUEST` status code is sent.
The `CrsfController` is responsible for the CRSF token handling.

The `CaffApiController` REST controller is responsible for the generic caff handling.
In most cases the response is a JSON value.
In case when this JSON value is an implemented entity (e.g. a `CaffComment`), the corresponding fields (e.g. the join columns) are annotated with `@JsonIgnore`.
But there are cases when the JSON is created for the response (e.g. when searching comments, because the tags shall be extracted from the CAFF files.
When the requests contain an `id` field, it is just a path variable, but when a file shall be uploaded, or a comment shall be added, we use request parameters as well.

The `UserController` is responsible for the user handling.
Users can ask if they are logged in or are admins (`amiAdmin` is answered only in case when the client has the role `ADMIN`).
At registering time, the (in body) received password is validated (numbers, upper case characters etc) and registering is handled by the `InMemoryUserDetailsManager`.
It is checked, if the user exists, then created.

The `ManagementApiController` contains all the end points for the administration purposes, so all of these are annotated to check if the client has the role `ADMIN`.
When a file or a user is deleted, the connected table values (e.g. the comments) are deleted as well.
The password is checked here as well by the modification as before at the registering.
All users can be queried here as well, only the `id` and `username` columns are present in the JSON response (and the users which have the role `ADMIN` are omitted here as well.