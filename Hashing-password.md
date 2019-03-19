when encrypting the password please bcrypt.

To install use the following pip package in your python environment:

`$ pip install bcrypt`

Do not send the password via 'GET' method to the backend. Please always use POST method via axios or other methods. Ensure CSRF is checked, etc...