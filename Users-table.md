This is the users' table

The table contains the following column:

* **id** autoincrement

* **username** varchar maximum length of 128 characters

* **password** varchar max length of 256 characters. Please Hash using bycrypt. See [[hashing password]]

* **email** varchar max length of 128 char. Please do not push email via json. See [[handling email via json rules]]
* **created_at** this is a datetime field which is automatically assigned on creation
* **updated_at** this is a datetime field which is automatically assigned on creation + update

See other related pages:
[[users2group table]]