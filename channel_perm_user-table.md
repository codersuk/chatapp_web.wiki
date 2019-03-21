This channel_perm_user table holds permission tables between a user and a channel. This is to allow certain users permission to view/read/etc...

```
CREATE TABLE `channel_perm_user` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `userid` int(11) unsigned NOT NULL,
  `channelid` int(11) unsigned NOT NULL,
  `perm` varchar(128) NOT NULL DEFAULT 'none' COMMENT 'none=nothing full CRUD; deny=blocked;readonly=read only;private = full crud and only shown when enabled to that user; private_readonly = readonly of a hidden channel',
  `created_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `updated_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  KEY `c2c` (`channelid`),
  KEY `u2cperm` (`userid`),
  CONSTRAINT `c2c` FOREIGN KEY (`channelid`) REFERENCES `channels` (`id`) ON DELETE NO ACTION ON UPDATE NO ACTION,
  CONSTRAINT `u2cperm` FOREIGN KEY (`userid`) REFERENCES `users` (`id`) ON DELETE CASCADE ON UPDATE NO ACTION
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

```