# Welcome to the distributed library rails api

## Api Documentation

### Login Api

Request:
Url: '/sessions', Type: 'Post', params: user['email'], user['password']
Header: 'Accept: application/json; version=1'

Response:

Success:
{info: 'Logged in', username: 'user.username', email: 'user.email', user_id: 'user.id', token: 'token'}

Failure:
{success: false, errors: {email: 'error message', password: 'error message'}}


### Sign up Api

Request:
Url: '/registrations', Type: 'Post', params: user['email'], user['username'], user['password'], user['password_confirmation']
Header: 'Accept: application/json; version=1'

Response:

Success:
{info: 'Sign up', username: 'user.username', email: 'user.email', user_id: 'user.id', token: 'token' }

Failure:
 {errors: {email: 'error message', password: 'error message', username: 'error message', password_confirmation: 'error message'}}

### Groups Api

#### All groups

Request: 

Url: '/groups', Type: 'Get'
Header: 'Accept: application/json; version=1', 'Authorization: Bearer {token}'

Response:

{id: 'group.id', name: 'group.name', owner_id: 'group.owner_id'}

#### Delete groups

Request: 

Url: '/groups/:id', Type: 'Delete'
Header: 'Accept: application/json; version=1', 'Authorization: Bearer {token}'

Response:

status: 204

#### User groups

Request: 

Url: '/usergroups', Type: 'Get'
Header: 'Accept: application/json; version=1', 'Authorization: Bearer {token}'

Response:

{id: 'group.id', name: 'group.name', owner_id: 'group.owner_id'}