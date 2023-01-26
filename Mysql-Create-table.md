CREATE TABLE `inventory_middleware` (
  `DC` varchar(191) DEFAULT NULL,
  `HOSTNAME` varchar(191) DEFAULT NULL,
  `IP` varchar(250) DEFAULT NULL,
  `DEVICE_TYPE` varchar(500) DEFAULT NULL,
  `TAG_NAME` varchar(500) DEFAULT NULL,
  `CLUSTER` varchar(250) DEFAULT NULL,
  `PING_STATUS` int(50) DEFAULT '-1',
  `TYRION_STATUS` int(50) DEFAULT '-1',
  `MAINTAINANCE_STATUS` int(100) DEFAULT '0',
  `MODIFICATION_TIME` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8




user_info | CREATE TABLE `user_info` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `username` varchar(250) DEFAULT NULL,
  `password` varchar(250) DEFAULT NULL,
  `fullname` varchar(250) DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `username` (`username`),
  UNIQUE KEY `fullname` (`fullname`),
  KEY `ix_user_info_id` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=3 DEFAULT CHARSET=latin1