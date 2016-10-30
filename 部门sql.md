```sql
CREATE  TABLE department(
id INT(11) PRIMARY KEY  NOT NULL AUTO_INCREMENT,
dpt_num INT(11) NOT NULL  COMMENT '部门编号',
dpt_name VARCHAR(20) NOT NULL  COMMENT  '部门名称',
sup_dpt_num INT(11) COMMENT '上级部门编号',
is_delete INT DEFAULT '0'  NOT NULL  COMMENT '0存在1删除'
);
  CREATE  UNIQUE  INDEX department_id_uidex ON department(id);
```