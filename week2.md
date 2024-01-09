# 監控帳單

## Create SNS topic

![](https://github.com/stereomp3/note/raw/main/linux/112semester01/picture/CreateTopic.png)

## Topic 有分兩種

* FIFO: 很嚴謹，有順序性和即時性，但需要付費
* Standard: 一般規格
## Name 和 display name 各自填入 BillSNS
![](https://github.com/stereomp3/note/raw/main/linux/112semester01/picture/CreateTopic01.png)

![](https://github.com/stereomp3/note/raw/main/linux/112semester01/picture/CreateSub.png)

## 我們使用email進行通訊，寫入email信箱

![](https://github.com/stereomp3/note/raw/main/linux/112semester01/picture/CreateEmail.png)

## 到email接受訂閱

![](https://github.com/stereomp3/note/raw/main/linux/112semester01/picture/PubMes00.png)

## 傳送email到信箱

![](https://github.com/stereomp3/note/raw/main/linux/112semester01/picture/PubMes.png)

## 輸入標題以及內文

![](https://github.com/stereomp3/note/raw/main/linux/112semester01/picture/PubMes02.png)

## 最後可以成功讓目標郵件收到信件

![](https://github.com/stereomp3/note/raw/main/linux/112semester01/picture/PubMes03.png)

## 接下來是CloudWatch，利用裡面的Alarm，配合SNS，就可以監控帳單

## 上面需要選擇N. Virginia，如果Billing沒出現，地區重選，就需要重做上面的步驟(建立SNS)

![](https://github.com/stereomp3/note/raw/main/linux/112semester01/picture/SelectMetric00.png)

## Create Alarm and Select metric

![](https://github.com/stereomp3/note/raw/main/linux/112semester01/picture/SelectMetric.png)

![](https://github.com/stereomp3/note/raw/main/linux/112semester01/picture/BillingSetting.png)

## 設定按照原本的設，錢設定超過一元美金就通知

![](https://github.com/stereomp3/note/raw/main/linux/112semester01/picture/BillingSetting01.png)

## 把警告送到指定的SNS主題

![](https://github.com/stereomp3/note/raw/main/linux/112semester01/picture/BillingSetting02.png)

## 接下來就可以next下一步

## Add name and description，可以寫內容，給一個名字，不太重要

![](https://github.com/stereomp3/note/raw/main/linux/112semester01/picture/BillingSetting03.png)

## 顯示Insufficient data表示需要一點時間量測data (6Hr)

![](https://github.com/stereomp3/note/raw/main/linux/112semester01/picture/BillingSetting04.png)

# LinuxToAWS

## 使用WinSCP把PEM檔案(Key)給到Linux機器，並改權限

```html
chmod 400 testkey.pem # 擁有者只有讀的權利
ssh -i testkey.pem ec2-user@3.236.187.57  # ssh Linux連線
exit # 退出
```
```html
echo "test" >> test.txt
scp -i testkey.pem test.txt ec2-user@3.236.187.57:/tmp  # 拷貝檔案到雲端上
```
## 連線到EC2，看看有沒有把檔案丟進去

```html
ssh -i testkey.pem ec2-user@3.236.187.57
cat /tmp/test.txt  # 查看裡面的檔案
```

![](https://github.com/stereomp3/note/raw/main/linux/112semester01/picture/SSHLogin.png)