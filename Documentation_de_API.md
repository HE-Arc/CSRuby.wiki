# User
# Verstion 1
## Register User
Registers a new user.
Returns data about the created user and a token to temporarely uniquely authenticate the user.

|    **URL**    | **Method** |     **URL Params**    | **Data Params** |
|:-------------:|:----------:|:---------------------:|:---------------:|
| auth/register |    Post    | **username**=[string] |        -        |
|               |            |   **email**=[string]  |                 |
|               |            | **password**=[string] |                 |

### Request

|             | **Description**                            | **Code** | **Content**                                                                                                                                                                                                                                                     |
|-------------|--------------------------------------------|----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Success** | Create User                                | 200      | "user": {	<br>"id":  1,	<br>"email":  "toto@toto.ch",	<br>"username":  "toto",	<br>"steamid":  null,	<br>"date_joined":  "2020-04-05T13:33:54.412045Z",	<br>"user_item_set":  [] 	<br>},<br>"token":"f649241cbec737106f3de9b575bbf0cfb7a869f7ce6d3a124400e03b5c71f4bd" |
| **Error**   | A user with the given email already exists | 400      | "email":["cs ruby_ user with this email address already exists."]                                                                                                                                                                                               |

### Sample Call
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

# Version 2 (old)
## Register User
Registers a new user.
Returns data about the created user and a token to temporarely uniquely authenticate the user.

* **URL:** auth/register
* **Method:** `POST`
*  **URL Params**
	* None

* **Data Params**
	* **username**=[string]
	* **email**=[string]
	* **password**=[string]

* **Success Response:**
	* **Code**: 200
	*  **Content**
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
 
* **Error Response:**
	* **Context**: A user with the given email already exists 
	* **Code:** 400 BAD REQUEST 
	* **Content**:  
```json
{
"email":["cs ruby_ user with this email address already exists."]
}
```

* **Sample Call:**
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