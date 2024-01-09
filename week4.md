# VPC&subnet&IGW&EC2&NAT_GW
## 延續上禮拜的架構，這禮拜主要安裝 mariadb到 testvp-private(SQL) 網路，透過 testvpc-public (apache+php) 連線到外面
![](https://github.com/stereomp3/note/raw/main/linux/112semester01/picture/VPCStruct.png)
## 先到 VPC
![](https://github.com/stereomp3/note/raw/main/linux/112semester01/picture/VPCNetworkEnable01.png)
## 點 Edit subnet settings
![](https://github.com/stereomp3/note/raw/main/linux/112semester01/picture/VPCNetworkEnable02.png)


點了這格後，以後創建 EC2 instance 就會自動有 public IP address

創建一個 private VPC的 EC2 instance

使用instance>Launch Instance建立一台EC2虛擬機，取名為db-testvpc-private；軟體映像檔(AMI)選擇Amazon Linux；硬體(Instance type)選擇t2.micro；雲端連線(key pair)選擇之前的testkey；編輯網路設定(Network setting)，VPC選擇testvpc，Subnet選擇testvpc-private，Create security group，輸入名稱(sg_testvpc_private_ssh_mysql)和輸入規則 (記得加入MYSQL，MYSQL/Aurora，port 3306)，最後其他都預設。

在虛擬機中開新終端，傳送檔案，把 key 傳到 www 的虛擬機上，讓他可以連線到 DB

```html
scp -i /home/user/testkey.pem testkey.pem ec2-user@44.200.55.107:/home/ec2-user/
```

先利用虛擬機連線到雲端 EC2

```html
ssh -i /home/user/testkey.pem ec2-user@44.200.55.107
```

利用public連線到private裡面

```html
ssh -i /home/ec2-user/testkey.pem ec2-user@192.168.0.109  # private IP
```

再創一個虛擬機連到 public

```html
ssh -i /home/user/testkey.pem ec2-user@44.200.55.107
```

因為private EC2 虛擬機沒有對外的通道，所以需要建立 NAT Gateway(建立在 testvpc-public裡面)，連到 IGW，並創建路由表

```html
route -n  # 查看路由表，也可以使用 ip route show
ping 8.8.8.8  # 無法連線
```

`0.0.0.0 `是內定路由，Gateway `192.168.1.1 `連線到內網，所以 ping 不出去，無法連上網路