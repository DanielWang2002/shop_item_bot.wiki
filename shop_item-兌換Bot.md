# shop_item 兌換Bot

---

## 使用條款

- 此Bot僅供廢土伺服器(mcfallout.net)使用，若使用者將此Bot用於其他伺服器，本人將不負任何責任。
- 使用此Bot時若違反了廢土伺服器使用條款(例如使用Bot騷擾他人)，本人將不負任何責任。
- 此Bot會將您的遊戲ID與使用序號做綁定，並存在資料庫供驗證使用。

---

## 指令說明

### 丟棄身上所有物品並開始兌換
- /m BotID start 兌換ID (兌換ID參考下兩張圖)  
![image] (https://github.com/DanielWang2002/shop_item_bot/blob/main/pic/shop_item1.png)  
![image] (https://github.com/DanielWang2002/shop_item_bot/blob/main/pic/shop_item2.png)

### 停止兌換
- /m BotID stop

### 丟棄身上所有物品
- /m BotID throw

### 自動接受tpa, tpahere
- /tpa BotID
- /tpahere BotID

需搭配卸盒機、盒裝機，可參考 /warp DanielWang__4

---

## 設定檔說明

### config.json

- key: 金鑰，請跟本人(DC: Daniel Wang#0306)購買後取得
- username: 遊戲ID，登入後會確認遊戲ID是否與username相符合，請千萬不要打錯
- ip: 連線至廢土伺服器的ip
- auth: 不用更改(現以無mojang登入方式)
- whitelist: ID白名單，只有在白名單內的ID對Bot發送指令才有回應

### settings.json

- shulkerBox1: 材料盒1的座標，若非兌換海燈籠，所有材料皆放置材料盒1
- shulkerBox2: 材料盒2的座標，若無兌換海燈籠之需求，該座標設為跟1一樣即可
- shulkerBox3: 成品盒的座標，兌換完後會往該處的盒子放置物品
- shopitem_click_delay: 在shop_item中每次點擊兌換的間隔時間，單位為毫秒
- waitfor_next_delay: 每次兌換完放置物品後，所等待的間隔時間，可不用修改，單位為毫秒
- max_check_sb_times: 當材料盒1、材料盒2(僅合成海燈籠時才加入判斷)或成品盒其中一個座標沒有界伏盒時，
確認次數會加1，當次數達到該設定值時，會停止兌換，建議至少要超過3，不然伺服器TPS較低或網路不穩定時，
容易造成誤判，單位為正整數

---

## TPS及延遲設定參考

|  TPS  | shopitem_click_delay |
|:-----:|:--------------------:|
| 15-20 |         500          |
| 10-15 |         1000         |
| 5-10  |         1500         |

我自己是設定為2000，效率較低但相對穩定很多
以上僅供大家參考使用，實際情況以當下客戶端及伺服器網路環境而定