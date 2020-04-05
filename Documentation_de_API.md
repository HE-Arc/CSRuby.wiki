# API calls
## Example
This is an example using `axios`, any other method can be used.

```JavaScript
axios({
  method: [method], // the HTTP method (string)
  url: [url], // the endpoint to call
  data: [data], // JavaScript object
}).then((response) => {
  if(response.status === 200) {
    ...
  }
}).catch((error) => {
  if (error.response) {
    ...
  }
});
```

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

Example content :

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

Example content :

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

Example content : 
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

Example content : 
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
## Modify a user
Modify user information. Returns data about the modified user.

URL : `auth/user/{id}`

Method : `PATCH`

URL Parameters : id=[integer] where id is a unique identifier of the user

Data :
```
{
  username="[string]"
  password="[string]"
  steamid="[string]"
}
```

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

## Delete a user
Delete a user. Returns success message if user was delete.

URL : `auth/user/{id}`

Method : `DELETE`

URL Parameters : id=[integer] where id is a unique identifier of the user

### Success Response :

Code : `200 OK`

Content : 
```json
{
"detail": "User was deleted successfully"}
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


# Item
## Item details
Returns data about the item corresponding.

URL : `items/<int:pk>`

Method : `GET`

Data :
```
{
}
```
### Success Response :
Code : `200 OK`

Example content :

```json
{
    "item_id": 1,
    "name": "AK-47 | Fire Serpent (Factory New)",
    "item_image": "/static/csruby_frontend_app/images/ak_47_sep_fire_serpent_prth_factory_new_prth.png",
    "rarity": "COV",
    "lowest_price": 1276.22,
    "lowest_prices": [{"lowest_price": 1252.71},{"lowest_price": 1212.42},...],
    "median_prices": [{"median_price": 1252.71},{"median_price": 1212.42},...],
    "timestamps": [{"timestamp": "2020-02-23T18:39:07Z"},{"timestamp": "2020-02-25T00:09:55Z"},...],
    "buyers": [{
            "id": 1,
            "user__id": 2,
            "user__email": "user@csruby.ch",
            "user__username": "User",
            "buy_created_at": "2020-04-05T15:48:29.930294Z"
            },...],
    "sellers": [{
            "id": 1,
            "user__id": 2,
            "user__email": "user@csruby.ch",
            "user__username": "User",
            "sell_created_at": "2020-04-05T16:09:24.020730Z"
            },...],
    "favorite_users": [{
            "id": 1,
            "user__id": 2,
            "user__email": "user@csruby.ch",
            "user__username": "User"
            },...]
}
```

### Error Response :
Context : A item that doesn't exist.

Code : `404 Not Found `

Content :

```json
{
    "detail": "Not found."
}
```

## Item research
Returns data about the items corresponding to the searching parameters.

URL : `items/search`

Method : `GET`

URL Parameters:
* name="[string]"
* rarity="[string]"
* min_price="[float]"
* max_price="[float]"
* order_by="[string]"
* offset="[int]"
* limit="[int]"

the parameters `rarity` and `order_by` can take the following values:
* rarity
  * COG = Consumer grade
  * ING = Industrial grade
  * MIS = Mil-spec
  * RST = Restricted
  * CLA= Classified
  * COV = Covert
  * EXR = Exceedingly Rare
  * CON = Contraband
  * RES = Remarkable Sticker
  * HGS = High Grade Sticker
  * EXS = Extraordinary Sticker
  * EXG = Extraordinary Gloves
  * CRT = Crate
* order_by
  * name = alphabetical order
  * name_reverse = reverse alphabetical order
  * price = price ascending
  * price_reverse = price descending
  * rarity = rarity ascending
  * rarity_reverse = rarity descending
### Success Response :
Code : `200 OK`

Example content :

```json
[
    {
        "item_id": 100,
        "name": "★ StatTrak™ Ursus Knife | Slaughter (Minimal Wear)",
        "item_image": "/static/csruby_frontend_app/images/star_stattrak_ursus_knife_sep_slaughter_prth_minimal_wear_prth.png",
        "rarity": "COV",
        "lowest_price": 423.03,
        "lowest_prices": [{"lowest_price": 1117.71},{"lowest_price": 1117.71},...],
        "median_prices": [{"median_price": 1117.71},{"median_price": 1117.71},...],
        "timestamps": [{"timestamp": "2020-02-23T18:39:07Z"},{"timestamp": "2020-02-24T00:09:48Z"},...],
        "buyers": [],
        "sellers": [],
        "favorite_users": []
    },
    {
        "item_id": 97,
        "name": "★ StatTrak™ Talon Knife | Forest DDPAT (Battle-Scarred)",
        "item_image": "/static/csruby_frontend_app/images/star_stattrak_talon_knife_sep_forest_ddpat_prth_battle_scarred_prth.png",
        "rarity": "COV",
        "lowest_price": 262.89,
        "lowest_prices": [{"lowest_price": 230.09},{"lowest_price": 259.96},...],
        "median_prices": [{"median_price": 230.09},{"median_price": 259.96},...],
        "timestamps": [{"timestamp": "2020-02-23T18:39:07Z"},{"timestamp": "2020-02-25T00:09:55Z"},...],
        "buyers": [],
        "sellers": [],
        "favorite_users": []
    },
    ...
]
```
## Most expensive item
Returns data about the item most expensive item.

URL : `items/getMostExpensive`

Method : `GET`

### Success Response :
Code : `200 OK`

Example content:

```json
[
    {
        "item_id": 79,
        "name": "★ StatTrak™ Flip Knife | Bright Water (Battle-Scarred)",
        "item_image": "/static/csruby_frontend_app/images/star_stattrak_flip_knife_sep_bright_water_prth_battle_scarred_prth.png",
        "rarity": "COV",
        "lowest_price": 1841.23,
        "lowest_prices": [{"lowest_price": 1749.47},{"lowest_price": 1753.68},...],
        "median_prices": [{"median_price": 1749.47},{"median_price": 1753.68},...],
        "timestamps": [{"timestamp": "2020-02-23T18:39:07Z"},{"timestamp": "2020-02-25T00:09:55Z"},...],
        "buyers": [],
        "sellers": [],
        "favorite_users": []
    }
]
```

## Fetch a trade (buy, sell, favorite)
Fetch the trade of a user and item.
Returns a success message and the trade if it has been found.

URL : `items/action/[int: item's id]/[int: user's id]`

Method : `GET`

### Success Responses :
Code : `200 OK`

Content :

```json
{
"detail": "Row found",
"user_item":
	{
	"id": "[int: trade's id]",
	"item": "[int: item's id]",
	"user": "[int: user's id]",
	"buy_created_at": "[datetime: date of creation]",
	"sell_created_at": "[datetime: date of creation]",
	"buy_item": "[boolean: true or false]",
	"sell_item": "[boolean: true or false]",
	"favorite_item": "[boolean: true or false]"
	}
}
```

Code : `204 NO CONTENT`

Content :

```json
{
"detail": "Row not found"
}
```
 
### Error Response :
Context : Missing / Incorrect parameters or other.

Code : `500 INTERNAL SERVER ERROR`

Content : 
 
```json
{
"detail": "Unexpected error."
}
```

## Create a trade (buy, sell, favorite)
Create the trade on an item for a user.
Returns a success message if the trade has been created.

URL : `items/action`

Method : `POST`

Data :

```json
{
"action": "[string: buy/sell/fav]",
"item_id": "[int: item's id]",
"authed_user": "[int: authed user's id]"
}
```

### Success Response :
Code : `200 OK`

Content :

```json
{
"detail": "Action successul",
"action": "[string: buy/sell/fav]",
}
```
 
### Error Response :
Context : User or item not found.

Code : `500 INTERNAL SERVER ERROR`

Content : 
 
```json
{
"detail": "Trade not found"
}
```

Context : action failed or missing data.

Code: `500 INTERNAL SERVER ERROR`

Content:

```json
{
"detail": "Unexpected error"
}
```
## Modify a trade (buy, sell, favorite)
Modifies the trade on an item for a user.
Returns success message if the trade has been modified.

URL : `items/action`

Method : `PATCH`

Data :
```json
{
"action": "[string: buy/sell/fav]",
"intention": "[string: add/remove]",
"trade": "[int: user_item's id]",
"authed_user": "[int: authed user's id]"
}
```

### Success Response :
Code : `200 OK`

Content :

```json
{
"detail": "[string : success message, depends on the action]",
"action": "[string: buy/sell/fav]",
}
```
 
### Error Response :
Context : trade doesn't exist.

Code : `500 INTERNAL SERVER ERROR`

Content : 
 
```json
{
"detail": "Trade not found"
}
```

Context : action failed or missing data.

Code: `500 INTERNAL SERVER ERROR`

Content:

```json
{
"detail": "Unexpected error"
}
```