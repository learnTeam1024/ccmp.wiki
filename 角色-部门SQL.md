```sql
CREATE  TABLE  emp_dep(
  id INT (11) PRIMARY KEY  NOT NULL AUTO_INCREMENT,
  user_name VARCHAR(20) NOT NULL COMMENT '员工名字',
  dep_num INT(11) NOT NULL  COMMENT '部门编号',
  is_delete TINYINT(1) DEFAULT '0' COMMENT '0存在1被删除',
  create_time DATETIME NOT NULL  COMMENT '创建时间'
);

CREATE UNIQUE INDEX emp_dep_user_name_uidex ON emp_dep(user_name);
````