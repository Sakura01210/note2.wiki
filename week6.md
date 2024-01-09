# 連線到testvpc db虛擬機
sh 到 testvpc(記得.pem檔位置)
```html
ssh -i "myawsclass.pem" ec2-user@34.200.232.190
```
再開一個視窗ssh到testvpc在連線到db
```html
ssh -i "myawsclass.pem" ec2-user@34.200.232.190

ssh -i "myawsclass.pem" ec2-user@192.168.1.187

mysql -u root -p
```
db(資料庫)===>table(資料表)===>record(資料表裡面的資料)===>field(資料欄位col)
```html
/* 顯示目前有的資料庫 */
show databases;   
/* 創建資料庫 */
create database testdb;   
/*  使用資料庫 */
use testdb;  
/* 創建資料表 */
create table addrbook(name varchar(50) not null, phone char(10));
/* 加入資料 */
insert into addrbook(name, phone) values ("tom", "0912123456");
insert into addrbook(name, phone) values ("mary", "0912123567");
/* 選擇資料 */
select name,phone from addrbook;
/* */
update addrbook set phone="0987465123" 
```