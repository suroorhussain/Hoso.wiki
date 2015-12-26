The following guidelines should be followed while creating a social media class in the channels.py file

* Each class should have three public methods- get_credentials, authenticate and broadcast.

* the get_credentials function should implement a method to collect the information required for authentication of the particular channel function and return a dictionary containing information for authentication.

* The authenticate function must take only one input, which should be a dictionary of the authentication information needed for the particular social media.

* authenticate should include some way to check the validity of the authentication information and should raise an error if found invalid.

* If the authentication information is valid, the function should set those values to some attributes of the class so that they can be accessed using the self.attribute syntax.

* authenticate should not return anything.

* The broadcast function should take only the message as its input. all other information is set to the class by the authenticate function and can be accessed by self.attribute syntax


(please include an edit message when making changes)