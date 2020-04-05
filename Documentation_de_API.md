# User
## Register User
Registers a new user.
Returns data about the created user and a token to temporarely uniquely authenticate the user.

URL : `auth/register`

Method : `POST`

Data :
```
{
username="[string]",
email="[string]",
password="[string]"
}
```
### Success Response :
Code : `200 OK`

Content :

```json
{
"user": {
	"id":  1,
	"email":  "toto@toto.ch",
	"username":  "toto",
	"steamid":  null,
	"date_joined":  "2020-04-05T13:33:54.412045Z",
	"user_item_set":  [] 
	},
"token":  "f649241cbec737106f3de9b575bbf0cfb7a869f7ce6d3a124400e03b5c71f4bd"
}
```
 
### Error Response :
Context : A user with the given email already exists 

Code : `400 BAD REQUEST `

Content : 
 
```json
{
"email":["cs ruby_ user with this email address already exists."]
}
```

### Sample Call :
```javascript
axios.defaults.xsrfCookieName = 'csrftoken';
axios.defaults.xsrfHeaderName = 'X-CSRFToken';

axios({
  method: 'post',
  url: '/auth/register',
  data: {
	 username: 'toto',
	 email: 'toto@toto.ch',
	 password: 'totototo' }
}).then((response) => {
  if (response.status === 200) {
    ...
  }
}).catch((error) => {
  if (error.response) {
    ...
  }
});
```

## Login User
Login an existing user. Returns data about the logged in user and a token to temporarely uniquely authenticate the user.

URL : `auth/login`

Method : `POST`

Data :
```
{
email="[string]",
password="[string]"
}
```
### Success Response :
Code : `200 OK`

Content :

```json
{
"user": {
	"id":  1,
	"email":  "toto@toto.ch",
	"username":  "toto",
	"steamid":  null,
	"date_joined":  "2020-04-05T13:33:54.412045Z",
	"user_item_set":  [] 
	},
"token":  "f649241cbec737106f3de9b575bbf0cfb7a869f7ce6d3a124400e03b5c71f4bd"
}
```
 
### Error Response :
Context : Logged in with wrong email/password

Code : `400 BAD REQUEST `

Content : 
 
```json
{
"non_field_errors": ["Incorrect credentials"]
}
```

### Sample Call :
```javascript
axios.defaults.xsrfCookieName = 'csrftoken';
axios.defaults.xsrfHeaderName = 'X-CSRFToken';

axios({
  method: 'post',
  url: '/auth/login',
  data: {
	 email: 'toto@toto.ch',
	 password: 'totototo' }
}).then((response) => {
  if (response.status === 200) {
    ...
  }
}).catch((error) => {
  if (error.response) {
    ...
  }
});
```

## Logout User
Logout a logged in user (a user with a valid token). Returns nothing.

URL : `auth/logout`

Method : `POST`

Data :
```
{
email="[string]",
password="[string]"
}
```

### Header constraints : 
To log out a user a valid token must be passed to the `Authorisation` header in the form of `Token {token}`
### Success Response :
Code : `204 NO CONTENT`

Content : `{}`
 
### Error Response :
Context : Wrong token given

Code : `401 UNAUTHORIZED `

Content : 
 
```json
{
"detail":  "Invalid token."
}
```

### Sample Call :
```javascript
let token = 'f649241cbec737106f3de9b575bbf0cfb7a869f7ce6d3a124400e03b5c71f4bd'
axios({
  method: 'post',
  url: '/auth/login',
  headers: { 'Authorization': 'Token ' + token }
}).then((response) => {
  if (response.status === 204) {
    ...
  }
}).catch((error) => {
  if (error.response) {
    ...
  }
});
```

## Get authenticated user
Get the authenticated user using the authentication token. Returns information about the authenticated user.

URL : `auth/user`

Method : `GET`

URL Parameters : - 

### Header constraints : 
To log out a user a valid token must be passed to the `Authorisation` header in the form of `Token {token}`

### Success Response :

Code : `200 OK`

Content : 
```json
{
"id":  20,
"email":  "toto5@toto.ch",
"username":  "toto",
"steamid":  null,
"date_joined":  "2020-04-05T13:33:54.412045Z",
"user_item_set":  []
}
```
 
### Error Response :
Context : Wrong token given

Code : `401 UNAUTHORIZED `

Content : 
 
```json
{
"detail":  "Invalid token."
}
```

### Sample Call :
```javascript
let token = 'f649241cbec737106f3de9b575bbf0cfb7a869f7ce6d3a124400e03b5c71f4bd'
axios({
  method: 'get',
  url: '/auth/user',
  headers: { 'Authorization': 'Token ' + token }
}).then((response) => {
  if (response.status === 200) {
    ...
  }
}).catch((error) => {
  if (error.response) {
    ...
  }
});
```

## Reset password
Send a reset password email to a user.

URL : `auth/resetPassword`

Method : `PATCH`

Data :
```
{
email="[string]"
}
```

### Success Response :

Code : `200 OK`

Content : 
```json
{
"user":  null
}
```

### Sample Call :
```javascript
axios({
  method: 'patch',
  url: '/auth/resetPassword',
  data: {'email': 'toto@toto.ch'}
}).then((response) => {
  if (response.status === 200) {
    ...
  }
}).catch((error) => {
  if (error.response) {
    ...
  }
});
```

## Get a user
Get the user identified by an id. Returns data about the user.

URL : `auth/user/{id}`

Method : `GET`

URL Parameters : id=[integer] where id is a unique identifier of the user

### Success Response :

Code : `200 OK`

Content : 
```json
{
"user":  {
	"id":  4,
	"email":  "test@test.ch",
	"username":  "test",
	"steamid":  null,
	"date_joined":  "2020-03-31T19:14:14.366810Z",
	"user_item_set":  [],
	"items_to_buy":  null,
	"items_to_sell":  null,
	"favorite_items":  null
	}
}
```

### Error Response :
Context : No user with given id exists

Code : `500 INTERNAL SERVER ERROR `

Content : 
 
```json
{
"detail":  "User not found."
}
```

### Sample Call :
```javascript
let user_id = 1 
axios({
  method: 'get',
  url: '/users/' + user_id,
}).then((response) => {
  if (response.status === 200) {
    ...
  }
}).catch((error) => {
  if (error.response) {
    ...
  }
});
```