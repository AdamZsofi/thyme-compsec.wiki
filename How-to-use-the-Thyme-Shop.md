## How to try this project
1. Clone this repository
2. In Dockerfile.server change the
```
ENV THYME_USER_PASS=userPass
ENV THYME_ADMIN_PASS=adminPass
```
lines to the passwords you would like to use with the built-in user accounts. (Preferably something stronger - for the non built-in users the site and server won't let you use weak passwords, these users are created for development purposes.)
3. run `docker-compose build`
4. run `docker-compose up`
5. For development purposes the project uses self-signed SSL certificates. These have to be trusted by you browser. For this you have to open `https://localhost:8080` (the server) in your browser and most browsers will ask you if you want to continue and trust this site. Enable this.
6. Now you can open `https://localhost:3000`, trust this site as well and now you have the project ready to use.

## Development
The react frontend was created with nextjs, using visual studio code.
The Spring server is an intellij project and can be opened in Intellij IDEA.