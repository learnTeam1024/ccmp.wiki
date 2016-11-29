```sql
CREATE TABLE approve(
  id int (11) PRIMARY KEY  not NULL AUTO_INCREMENT,
  people_name VARCHAR(20) NOT NULL  COMMENT '申请人名字',
  approve_name VARCHAR(20) NOT NULL  COMMENT '物品名字',
  approve_brand VARCHAR(32) DEFAULT  '' NOT NULL  COMMENT '物品品牌' ,
  approve_price DOUBLE  NOT NULL  COMMENT '价格',
  approve_num INT DEFAULT 1 NOT NULL  COMMENT '数量',
  first_check VARCHAR(20) DEFAULT '等待审批' COMMENT '部门领导审批结果',
  second_check VARCHAR(20) DEFAULT '等待审批' COMMENT '财务专员审批结果',
  three_check  VARCHAR(20) DEFAULT '等待审批' COMMENT '财务主管审批结果',
  all_check VARCHAR(32) DEFAULT  ''    COMMENT '总进度',
  create_time DATETIME  NOT NULL  COMMENT '申请时间'
);
```