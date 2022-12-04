## How to try this project
1. Clone [this](https://github.com/AdamZsofi/thyme-compsec) repository
2. In *Dockerfile.server* (in the root directory of the repository) change the `ENV THYME_USER_PASS=userPass` and `ENV THYME_ADMIN_PASS=adminPass` lines to the passwords you would like to use with the built-in user accounts. _(Preferably something stronger - for the non built-in users the site and server won't let you use weak passwords, but these users are created only for development purposes.)_
3. run `docker-compose build`
4. run `docker-compose up`
5. For development purposes the project uses self-signed SSL certificates. These have to be trusted by you browser. For this you have to open [https://localhost:8080](https://localhost:8080) (the server) in your browser and most browsers will ask you if you want to continue and trust this site. Enable this.
6. Now you can open [https://localhost:3000](https://localhost:3000), trust this site as well and now you have the project ready to use.

First you either have to sign in, either with the username *user* or *admin* with the given passwords or register by clicking on the link for *sign up* and adding your username and password.

When you are logged in, the CAFF files are listed on the main page. You can search based on tags, check the previews and buy and download them by clicking on them. You can also add and read comments. You can also upload your own caff file if you click on *Upload* on the main page.

If you are an admin, you are also able to delete CAFF files while viewing their pages. To modify user passwords or delete users, go to [https://localhost:3000/admin](https://localhost:3000). 

## Development
The react frontend was created with nextjs, using visual studio code. We are using nodejs v16.16.0.

The Spring server is an intellij project and can be opened in Intellij IDEA. We are using Java 17.