## Architecture Design
### Interfaces
The system consists of multiple components. The system provides multiple interfaces for the users and administrator(s).
- Registration
- Login: Users can login into their account.
- Upload image: Users can upload CAFF files through this interface.
- Download Image: Users can download CAFF files through this interface.
- Commenting: Users can add comments to the CAFF files.
- Browsing: Users can search for the files by name.
- Buy image: Users can buy CAFF files through this interface.
- Modify data: Administrators can modify some data. 
- Delete data: Administrators can delete some data.
### Component Diagram
![szambizt-Component](https://user-images.githubusercontent.com/37505930/196490557-3364acc0-e816-4753-9c2a-1787a802c5b7.jpg)

### Sequence Diagrams
> markdown teszt, drawio seq diagram jobb lesz
```mermaid
sequenceDiagram
A-->B: asd
A->>B: ASD2
B--xA: AASD3
C-->>A: ASD4
A-xC: asd5
```
### Register
![szambizt-Seq-register](https://user-images.githubusercontent.com/37505930/196490856-af853dad-e44e-4714-a175-2d78ad39fbbc.jpg)

### login

![szambizt-Seq-login](https://user-images.githubusercontent.com/37505930/196490952-7edefcfe-5b83-4112-8381-e46fa3713c6f.jpg)

### upload file

![szambizt-Seq-upload](https://user-images.githubusercontent.com/37505930/196491038-c11b2791-ee28-464d-a90d-be009bdc4c31.jpg)

### download file

![szambizt-Seq-download](https://user-images.githubusercontent.com/37505930/196491111-252dfb44-ddc2-4198-9671-172977e8ae89.jpg)

