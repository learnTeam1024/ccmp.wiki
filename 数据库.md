###创建数据库
```sql
create database db_ccmp;
```

###表列表
1. employee 用户表

###创建用户表
```sql
CREATE TABLE employee
(
    id INT(11) PRIMARY KEY NOT NULL AUTO_INCREMENT,
    user_name VARCHAR(20) NOT NULL COMMENT '账号',
    user_pwd VARCHAR(32) DEFAULT '' NOT NULL COMMENT '密码',
    real_name VARCHAR(20) DEFAULT '' NOT NULL COMMENT '姓名',
    gender TINYINT(1) DEFAULT '1' NOT NULL COMMENT '性别',
    age TINYINT(3) DEFAULT '20' NOT NULL COMMENT '年龄',
    user_phone VARCHAR(20) DEFAULT '' COMMENT '手机号',
    is_delete TINYINT(1) DEFAULT '0' NOT NULL COMMENT '是否被删除 0未被删除 1删除',
    create_time DATETIME NOT NULL COMMENT '创建时间',
    update_time DATETIME NOT NULL COMMENT '更新时间',
    delete_time DATETIME COMMENT '删除时间'
);
CREATE UNIQUE INDEX employee_user_name_uindex ON employee (user_name);
```