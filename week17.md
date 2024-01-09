https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/instance

### 設定VPC

```
cd test_terraform/

mkdir project2

cd project2/

vim main.tf

provider "aws" {
  region = "us-east-1"
}

resource "aws_vpc" "myvpc"{
    cidr_block="192.168.0.0/16"
    tags = {
        Name = "myvpc"
    }
}
:wq

terraform init

terraform plan

terraform apply
```



結果

![image](https://private-user-images.githubusercontent.com/79733353/293677336-4bb6f66d-b4be-4da5-af29-e85be03ceb7e.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MDQ4MDEyNzMsIm5iZiI6MTcwNDgwMDk3MywicGF0aCI6Ii83OTczMzM1My8yOTM2NzczMzYtNGJiNmY2NmQtYjRiZS00ZGE1LWFmMjktZTg1YmUwM2NlYjdlLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDAxMDklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwMTA5VDExNDkzM1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTlmY2U3ZjlhOWZmZTE5ZjdmNjc4YTUxMjUwMWFhMmExZTM1ZDFmMzNjNTNiNzI0OTdhZDRiODhhOTYzNjcxMzEmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.C8YvVBQWInXjmimmjbk4vOviSiHVtCXWadH9hab7OwE)

### 設定子網路

```
vim main.tf

resource "aws_subnet" "myvpc-web" {
    vpc_id = "${aws_vpc.myvpc.id}"
    cidr_block = "192.168.1.0/24"
    availability_zone = "us-east-1a"
    tags = {
        Name = "myvpc-web"
    }
}

:wq

terraform apply
```



結果 ![image](https://private-user-images.githubusercontent.com/79733353/293678953-2451deaa-dfea-4f41-87f7-476a31c2d2d5.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MDQ4MDEyNzMsIm5iZiI6MTcwNDgwMDk3MywicGF0aCI6Ii83OTczMzM1My8yOTM2Nzg5NTMtMjQ1MWRlYWEtZGZlYS00ZjQxLTg3ZjctNDc2YTMxYzJkMmQ1LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDAxMDklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwMTA5VDExNDkzM1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTUyZDY5YmZjMTYwZjZjMzI2ZWExMDM1NmQ5OWYxMzg0Mjg2NTg1ZjNhMWQ1MDYzNzY4MmZhYzUyZWQzYTczZDQmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.IOrLPW_wlyr2PVPdlUkulhG2cwNs90jNyK_u8HJOoqA)

### 設定Internet gateways

```
vim main.tf

resource "aws_internet_gateway" "igw" {
    vpc_id="${aws_vpc.myvpc.id}"
    tags = {
        Name = "myvpc-igw"
    }
}
:wq

terraform apply
```



結果 ![image](https://private-user-images.githubusercontent.com/79733353/293679586-99b6e2ee-e25a-4978-afe9-3a3795afd4de.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MDQ4MDEyNzMsIm5iZiI6MTcwNDgwMDk3MywicGF0aCI6Ii83OTczMzM1My8yOTM2Nzk1ODYtOTliNmUyZWUtZTI1YS00OTc4LWFmZTktM2EzNzk1YWZkNGRlLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDAxMDklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwMTA5VDExNDkzM1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWY3NjM3YWE3M2Q5NmUxYzcyNDIwNjFjZjEyYTk5YzRjM2JlNTA0ZGMxMjlkZmVhYWIyZDk3YzI2NTlmMGE1MzImWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.hzKcudTTdTi_NPeyEs_6lQspNyuzlwI7V0YEKvLSCvM)

### 設定Route tables

```
vim main.tf

resource "aws_route_table" "myrt" {
    vpc_id="${aws_vpc.myvpc.id}"

    route {
        cidr_block="0.0.0.0/0"
        gateway_id = "${aws_internet_gateway.igw.id}"
    }

    tags = {
        Name = "myvpc-rt"
    }
}
:wq

terraform apply
```



結果 ![image](https://private-user-images.githubusercontent.com/79733353/293680925-06140ea4-4ea8-4714-9ce3-28c096c4d949.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MDQ4MDEyNzMsIm5iZiI6MTcwNDgwMDk3MywicGF0aCI6Ii83OTczMzM1My8yOTM2ODA5MjUtMDYxNDBlYTQtNGVhOC00NzE0LTljZTMtMjhjMDk2YzRkOTQ5LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDAxMDklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwMTA5VDExNDkzM1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTJlMjQxMDc2YTNiY2FjMTk5MDNjNDk3NDk2NTQxMTgzNmNlNjI5Y2RiNGQ3NjcwODAyOWFiYjA4YWM2MmI1MzAmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.lsG6pf4ascYjYeQLfv68rHCMTyKoVDbdsoD3cNcCzj8)

### 設定aws_route_table_association

```
vim main.tf

resource "aws_route_table_association" "myrt_assoc" {
    subnet_id = aws_subnet.myvpc-web.id
    route_table_id = aws_route_table.myrt.id
}
:wq

terraform apply
```



結果

![image](https://private-user-images.githubusercontent.com/79733353/293682159-090fbe38-592b-4df8-a9dd-bf62c1e1a534.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MDQ4MDEyNzQsIm5iZiI6MTcwNDgwMDk3NCwicGF0aCI6Ii83OTczMzM1My8yOTM2ODIxNTktMDkwZmJlMzgtNTkyYi00ZGY4LWE5ZGQtYmY2MmMxZTFhNTM0LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDAxMDklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwMTA5VDExNDkzNFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTY5Mjk5NjFlYWE0YmQ5OTE4ZmY5ZjZiNzkwYmFjZmRhNDViYzMxNjAwMTA4YzU5ZjQ4ZTdhNDZjOGEyMjUzZTgmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.aQ9jN-r0_IdiH5ezhANstx8xoLvdy-77GbBPP-5tF1s)

### 設定prot號

```
vim main.tf

resource "aws_security_group" "sg_myvpc" {
    name = "sg_myvpc"
    description="security group for myvpc"
    vpc_id="${aws_vpc.myvpc.id}"

    ingress {
       description = "HTTPS traffic"
       from_port = 443
       to_port = 443
       protocol ="tcp"
       cidr_blocks = ["0.0.0.0/0"]   
    }

    ingress {
       description = "HTTP traffic"
       from_port = 80
       to_port = 80
       protocol ="tcp"
       cidr_blocks = ["0.0.0.0/0"]   
    }

    ingress {
       description = "SSH traffic"
       from_port = 22
       to_port = 22
       protocol ="tcp"
       cidr_blocks = ["0.0.0.0/0"]   
    }

    egress {
        from_port = 0
        to_port = 0
        protocol ="-1"
        cidr_blocks= ["0.0.0.0/0"]  
    }

    tags = {
        Name = "sg_myvpc"
    }
}



:wq

terraform apply
```



結果

![image](https://private-user-images.githubusercontent.com/79733353/293683584-f28c1082-c10b-415a-a0a9-f6ddef3b8387.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MDQ4MDEyNzQsIm5iZiI6MTcwNDgwMDk3NCwicGF0aCI6Ii83OTczMzM1My8yOTM2ODM1ODQtZjI4YzEwODItYzEwYi00MTVhLWEwYTktZjZkZGVmM2I4Mzg3LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDAxMDklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwMTA5VDExNDkzNFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTVjNmFkODFlYTlmNDFjZTg3YTMyNjAwYTMyNzRjM2YxYjkyNGUxMmM0ZWM3YTYyY2JlYzBiZDBlMmIxMmYzYTUmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.F4iCIMGA7ys1S2q8IUt4BA4DWzsHtU2degLc5eoCnls)

### 設定Elastic IP addresses

```
vim main.tf

resource "aws_network_interface" "webserver-nic" {
    subnet_id = aws_subnet.myvpc-web.id
    private_ips=["192.168.1.100"]
    security_groups = ["${aws_security_group.sg_myvpc.id}"]  
}

resource "aws_eip" "web-eip" {
    vpc = true
    network_interface = aws_network_interface.webserver-nic.id
    associate_with_private_ip = "192.168.1.100"
    depends_on = [aws_internet_gateway.igw] 
}
:wq

terraform apply
```



結果

![image](https://private-user-images.githubusercontent.com/79733353/293684777-d0e75a65-6f7f-429e-a1b5-46baf3abefd7.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MDQ4MDEyNzQsIm5iZiI6MTcwNDgwMDk3NCwicGF0aCI6Ii83OTczMzM1My8yOTM2ODQ3NzctZDBlNzVhNjUtNmY3Zi00MjllLWExYjUtNDZiYWYzYWJlZmQ3LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDAxMDklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwMTA5VDExNDkzNFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWY3M2Q4NDI1ZTRjMDkyZTFiNzc5MTE0NWRhMWZhYzI4ODRmNGNlYmIyMzE4Zjg0ODQyMzdmZmFmMDdhMWIzMjgmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.LSFfQJwdYPa_i_4AQEkJULNmLRDVh_1kuw1EMWqes1o)

### 設定

```
vim main.tf

resource "aws_instance" "webserver" {
  ami="ami-0c7217cdde317cfec"
  instance_type = "t2.micro"
  availability_zone = "us-east-1a"
  key_name = "myawsclass"

  network_interface {
    device_index = 0
    network_interface_id = aws_network_interface.webserver-nic.id
  }
  
  user_data = <<-EOF
              #!/bin/bash
              sudo apt update -y
              sudo apt install apache2 -y
              sudo systemctl start apache2
              sudo bash -c 'echo your very first web server > /var/www/html/index.html'
              EOF   
  tags ={
    Name = "web-server"
  }
}
:wq

terraform apply

ssh -i ./myawsclass.pem ubuntu@107.23.181.39
```



結果 

![image](https://private-user-images.githubusercontent.com/79733353/293689506-b4314f49-ce6b-44f8-b54a-fe1130e1ac0b.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MDQ4MDEyNzQsIm5iZiI6MTcwNDgwMDk3NCwicGF0aCI6Ii83OTczMzM1My8yOTM2ODk1MDYtYjQzMTRmNDktY2U2Yi00NGY4LWI1NGEtZmUxMTMwZTFhYzBiLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDAxMDklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwMTA5VDExNDkzNFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTg3YmFmMGExNjgyYWVlMWMyMjE4ZjAwNTY5Yjg4ODdiYjc2NDBkZTdkNmJkOTgxNWRhNjkyMWY4MjYwZGVjMzAmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.nivg5jALZIIIHXiDx6859pRtMyMItf7G1wf15obZUjg)