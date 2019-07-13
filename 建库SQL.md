
```sql
CREATE TABLE `user` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT COMMENT '自增ID',
  `username` varchar(45) NOT NULL COMMENT '用户名',
  `password` varchar(200) NOT NULL COMMENT '密码',
  `birthday` datetime NOT NULL DEFAULT '1970-01-01 00:00:00' COMMENT '生日',
  `gender` int(11) NOT NULL DEFAULT '1' COMMENT '性别',
  `created_by` varchar(45) NOT NULL DEFAULT '' COMMENT '创建人',
  `created_on` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `updated_by` varchar(45) NOT NULL DEFAULT '' COMMENT '更新人',
  `updated_on` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  `remark` varchar(200) NOT NULL DEFAULT '备注',
  PRIMARY KEY (`id`),
  KEY `idx_username` (`username`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```
