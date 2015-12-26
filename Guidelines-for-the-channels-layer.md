The following guidelines should be followed while creating a social media class in the channels.py file

* Each class should have three public methods- authenticate, broadcast and add.

* The authenticate function must take only one input, which should be a dictionary of the authentication information needed for the particular social media.
* authenticate should include some way to check the validity of the authentication information and should raise an error if found invalid
* If the authentication information is valid, the function should set those values to some attributes of the class so that they can be accessed using the self.attribute syntax.
* Finally authenticate should set the self.auth_status to True upon a successful authentication
* authenticate should not return anything

* The broadcast function should take only the message as its input. all other information is set to the class by the authenticate function and can be accessed by self.attribute syntax

* the add function should implement a method to collect the information required for authentication of the particular channel and should then check the validity of the information using the authenticate function.
* upon successful authentication, the add function should return a dictionary of the authentication information, which is compatible with the authenticate function of the particular class.

(please include an edit message when making changes)