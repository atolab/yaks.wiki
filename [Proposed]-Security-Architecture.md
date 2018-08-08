### Security

For managing the security of YAKS we have the concepts of:

- Group
- User


#### Group

The group rapresent a set of rights on a set of paths, these rights can be:
- Read Only
- Write Only
- Read Write

Groups can be of two types:
- Admin
- Users

Single users belong to one group

#### User
Rapresent a single user that can access YAKS, they are identified by an ID, and can access using the tuple (username,password)
An user inerith the rights from his group, and can create access that allow him to access data following the restrictions coming from the group

##### Examples flow diagram
 
These two flow diagram rapresent two common cases:
- Creating of group and user
- User authentication an interaction with YAKS

Creation of a group and a user
![creation](https://raw.githubusercontent.com/atolab/yaks-docs/master/slides/material/img/diag1.png?token=AEBS0HqYsluS_5UchIlKWrkak7AQXTEFks5bdD2nwA%3D%3D)


User authentication and interaction
![interaction](https://raw.githubusercontent.com/atolab/yaks-docs/master/slides/material/img/diag2.png?token=AEBS0NUjlGny3Hi_LVbp_ZYYGCHtsMmrks5bdD3IwA%3D%3D)

