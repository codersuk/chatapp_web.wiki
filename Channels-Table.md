The channels Table holds the sub-category/containers that holds the messages.
Each group can have many channels but a channel can only belong to one group.  This is a 1 to Many relationship from group to channels.

Permissions can be placed per channel but we'll look into this via the join tables in this project.

* ID - auto increment int 11 char long
* Name - 128 varchar 
* Description - Text
* GroupID