# Application Routes

## `/login`

### Log in page

This page displays a login form with an option to redirect to the signup page.

* `GET /login`
* `POST /login`

## `/signup`

This page displays a signup form with the option to redirect to the sign in.

### Sign up page

* `GET /signup`
* `POST /signup`

## `/`

### Home Page

This will display the main homepage with information about the site and links to navigate to the login page and sign up page. 

* `GET /`

## `/new_server`

### New Server Modal

This route will be a modal that appears and allows logged in users to create a new server.  Will Generate a server_url uppon successful creation.

* `POST /new_server`

## `/:server_url/new_channel`

### New Channel Modal

This route will be a modal that authorized users will be able to use to create a new channel within a server.

* `POST /:server_url/new_channel`


## `/:server_url/:channel_id`

### Server Channel Display

This will display a channel within a server and all of it's contents

* `GET /:server_url/:channel_id`

This will update a channel's name/description.

* `PUT /:server_url/:channel_id`

## `/:channel_id/message`

### Channel Message Input

This will create a new message within a channel from a simple text form input.

* `POST /:channel_id/message`

## `/:message_id`

### Channel Message Edit/Delete

This will update a specific message.

* `PUT /:message_id`

This will delete a specific message.

* `DELETE /:message_id`