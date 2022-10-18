# Architecture Design
## Interfaces
The system consists of multiple components. The system provides multiple interfaces for the users and administrator(s).
- Register: A user can register new account.
- Login: Users can login into their account.
- Modify user data: Administrators can modify user data. 
- Remove user: Administrators can manually remove users.
- Upload image: Users can upload CAFF files through this interface.
- Download image: Users can download CAFF files through this interface. (payment included)
- Search image: Users can search images.
- Get all images: Users can see the preview of the images.
- Comment: Users can write comments to the CAFF files.
- Delete image: Administrators can delete images and their comments.
## Component Diagram
![szambizt-Component (1)](https://user-images.githubusercontent.com/37505930/196500273-7ef8581b-3858-4421-a159-76edc29fa1f6.jpg)

We store the users data in a User database. To query this data, we will implement a separate logical component. The image storing and handling will be implemented in a similar manner.
As some of the operations (e.g. commenting) require both the files and the user as well, we introduced ann interfaces between the logical components.
Based on the privileges, the image handler should decide whether the operation is allowed or not, to do this, it needs to know the privileges of the users. There is an other dedicated  interface to query the role.


## System behavior - Sequence Diagrams
We created sequence diagrams to the most important use-cases.

### Register

Possible outcomes: 
 - Success
 - Failure, in case of conflicting data.

![szambizt-Seq-register](https://user-images.githubusercontent.com/37505930/196490856-af853dad-e44e-4714-a175-2d78ad39fbbc.jpg)

### login

Possible outcomes: 
 - Success
 - Failure, in case of wrong password/username.

![szambizt-Seq-login](https://user-images.githubusercontent.com/37505930/196490952-7edefcfe-5b83-4112-8381-e46fa3713c6f.jpg)

### Upload file

Possible outcomes: 
 - Success
 - Failure, in case of invalid accesstoken.

![szambizt-Seq-upload](https://user-images.githubusercontent.com/37505930/196491038-c11b2791-ee28-464d-a90d-be009bdc4c31.jpg)

### Download file

Possible outcomes: 
 - Success
 - Failure, in case of invalid accesstoken.

![szambizt-Seq-download](https://user-images.githubusercontent.com/37505930/196491111-252dfb44-ddc2-4198-9671-172977e8ae89.jpg)

### Search image
Possible outcomes: 
 - at least 1 image found --> returning a list of preview images
 - no matching found in filenames --> empty list, no preview in the frontend

![szambizt-Search image (1)](https://user-images.githubusercontent.com/37505930/196508889-e1f2008a-7dea-40ab-8ba4-de4910c35ea8.jpg)


### Commenting

Possible outcomes: 
 - Success
 - Failure: no comment, because of invalid user or image.

![szambizt-Seq-download (1)](https://user-images.githubusercontent.com/37505930/196511516-41258fda-068e-45a6-9c85-95f203a34a74.jpg)

