## Routes Reference
### Page Routes
| Method | URL | Desc. |
|:------:|:---:| :----:|
| GET | /new | Splash page |
| GET | /login | Login form modal |
| GET | /sign-up | Sign-up form modal |
| GET | /channels/@me | User home server |
| GET | /channels/@me/:channelId | private message channel |
| GET | /channels/:serverId/:channelId | specific server chat channel |
| GET | /login | Login form modal |
| GET | /sign-up | Sign-up form modal |

## API Reference
### Users

| Method | URL | Desc. |
|:------:|:---:| :----:|
| GET  | /users/:id | User details |
| POST | /channels/:serverId/:channelId/:id | send message to channel |
| POST | /login | log user in to their account |
| POST | /logout | log user out |
| POST | /users | Store user credentials |
| PATCH | /users/:id | Update user details |
| DELETE | /users/:id | Destroy user |