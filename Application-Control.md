## login

*  The login function takes the username and password as input
*  It creates a user object, checks the password and if found ok, returns the object
*  if passwords do not match, then it should raise an exception

## register

* takes username and password as input
* checks whether the username already exists
* uses the add_user function from user_control
* returns a user object

## get_all_channels

* takes no input
* returns a list of all channels currently supported by the application

## select_channel

* takes a list of channels and a user object as input
* adds the channels in the input to the selected_channels list(this list is passed as a parameter to User.send_message)
* should check whether each channel in the input is present in the registered_channels of the user, if not add_channel should be called.

## view_selected_channels

* return the selected_channels list

## deselect

* takes a channel name as input
* removes a channel from selected_channels list