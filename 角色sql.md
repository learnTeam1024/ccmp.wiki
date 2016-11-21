```sql
CREATE  TABLE role(
  id INT(11) PRIMARY KEY  NOT NULL AUTO_INCREMENT,
  role_name VARCHAR(20) NOT NULL  COMMENT  '姓名',
  role_power VARCHAR(20) NOT NULL  COMMENT  '角色管理',
  role_rank INT(11) NOT NULL  COMMENT '管理等级',
  is_delete INT DEFAULT '0'  NOT NULL  COMMENT '0存在1删除',
  create_time DATETIME NOT NULL  COMMENT '创建时间'
);

CREATE  UNIQUE  INDEX role_id_uidex ON department(id);
```