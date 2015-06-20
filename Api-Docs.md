# Welcome to the distributed library rails api

## Api Documentation

### Login Api

Request:
Url: '/sessions', Type: 'Post', params: user['email'], user['password']

Response:

Success:
{info: 'Logged in', username: 'user.username', email: 'user.email', user_id: 'user.id', token: 'token'}

Failure:
{success: false, errors: {email: 'error message', password: 'error message'}}


### Sign up Api

Request:
Url: '/registrations', Type: 'Post', params: user['email'], user['username'], user['password'], user['password_confirmation']

Response:

Success:
{info: 'Sign up', username: 'user.username', email: 'user.email', user_id: 'user.id', token: 'token' }

Failure:
 {errors: {email: 'error message', password: 'error message', username: 'error message', password_confirmation: 'error message'}}