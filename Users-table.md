This is the users' table

The table contains the following column:

* **id** autoincrement

* **username** varchar maximum length of 128 characters

* **password** varchar max length of 256 characters. Please Hash using bycrypt. See [[hashing password]]

* **email** varchar max length of 128 char. Please do not push email via json. See [[handling email via json rules]] This is Unique!
* **created_at** this is a datetime field which is automatically assigned on creation
* **updated_at** this is a datetime field which is automatically assigned on creation + update

```
CREATE TABLE `users` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `email` varchar(128) NOT NULL DEFAULT '',
  `username` varchar(32) DEFAULT '',
  `password` varchar(256) NOT NULL DEFAULT '',
  `created_at` date DEFAULT NULL,
  `update_at` date DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `email` (`email`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

```


See other related pages:
[[users2group table]]

