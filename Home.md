# 2019/2/23 Renger EX 試飛 預備報告

## 目的
1. 為未來控制組團隊建立足夠搭載外加系統之穩定測試平台
2. 以QGC控制定翼機 Runway takeoff with landing gear

## 參與人員
陳威瀚、唐嘉宏、龔一桓、洪晟鈞、池昭賢

## 地點
安定飛行場

## 步驟
1. 在飛行現場 calibrate 飛控
2. 以手動方式控制飛機到跑道起飛位子
3. 載入預先設置之飛行任務
4. 起飛測試

## 飛行任務細節
* **Gazebo 中預定飛行路徑**(GPS地圖非實際飛行地點)

  * Waypoint 1 : Takeoff_50m
  * Waypoint 2 : Waypoint_100m
  * Waypoint 3 : Waypoint_100m
  * Waypoint 4 : Waypoint_100m
  * Waypoint 5 : Waypoint_25m
  * Waypoint 6 : Waypoint_25m
  * Waypoint 7 : Land

![Gazebo 中預定飛行路徑](https://i.imgur.com/K76HioE.png)

* 特別調校之參數

  * **Runway takeoff with landing gear**相關參數
![RWTO](https://i.imgur.com/RYReLiN.png)

  * **ARM門檻之調整**(因事前準備時，無法成功ARM，如影響飛行則視情況改之)
![ARM_IMU](https://i.imgur.com/thv0a5E.jpg)


# 2019/2/23 Renger EX 試飛 結果報告

## STEP1 : 飛行前準備

### 飛控的校準
* 電腦與Pixhawk連線後，依照指示進行MAG Compass和Accelerometer的校準
* 對Pixhawk解鎖，然後Arm
  Arm過程中，若遇到**MAG Sensor Inconsistent**或者**EKF**的警告訊息，依下列步驟處理之
  1. 讓所有產生高磁場的物品遠離磁羅盤，包含變壓器、Pixhawk和天線等等
  2. 固定磁羅盤的位置
  3. 調整**ARM門檻**到最寬鬆，如下所示
     COM ARM IMU ACC = 1.0 m/s/s
     COM ARM MAG = 0.50 Gauss

### 任務上傳
* 上傳預報中的內容至Pixhawk之前，若出現**Adjust approach landing**，代表Waypoint Land (降落點) 和它的上一個Waypoint距離太近，將該Waypoint的距離拉遠或高度調低即可

### 飛行前檢查 (以後請依下表檢查)
* 360 Check 
  * 重心 ----- 正確位置，請依照手冊
  * 所有酬載 (天線、數傳、飛控、配重等等) ----- 完成固定
  * 螺旋槳 ------ 字朝前面
  * 座艙罩 ------ 蓋上
  * 機翼、Servo和控制面 ------ 鎖緊
  * 起落架支架 ------ 鎖緊
  * 起落架輪子 ------ 確認所有輪子鬆緊度一致、不會左右晃動
* 檢查電池和電腦的電量 
* 上電
* 和電腦連線
* 解鎖
* 校準飛控 
* 用遙控器Arm
* Flight Control Check  (Radio Calibration)
  * 若操縱面移動方向相反，則從Parameter中調整
  * 確定操縱面偏移量正常
    若太大或太小，則調整Servo連桿，或者調整Parameter
* ESC推力校正 (請參考第一次飛行)
* 飛控校準 (依照前述)
* 推力測試 ----- 請人固定飛機，油門全推
  * 確認推力方向是否正確
  * 確認推力大小是否足夠
* 上傳任務 (依照前述) ----- As required
* 飛機移至跑道 
* Runway and Airspace ------ Clear

## STEP2 : 任務結果與討論

### 飛場和天氣
安定飛場，兩條東西向跑道 (09-27)。飛場天氣晴朗，能見度8km，風向正北，風速約3m/s。

### 第一次飛行
手動五邊飛行的過程中，發現**推力不足**，我們認為是電子變速器缺乏校正，造成無法輸出最大電流 (推力)

解決方法 : **Power** - > **ESC PWM Minimum and Maximum Calibration**
將Pixhawk用USB連接電腦，然後按下Calibrate
![](https://i.imgur.com/mmE2iCl.jpg)

### 第二次飛行
手動起飛後，切至任務模式，飛行軌跡如下圖，符合預期

### 第三次飛行
嘗試用任務模式起飛，當系統提高飛機推力輸出時，飛機會向前翻覆，並且向左邊大幅轉向。我們認為飛機轉向原因是強烈側風，以及左右兩個機輪鬆緊不一致造成。而向前翻覆是推力線過高造成。

解決方法 : 
* 確實鎖緊機輪和起落架支架 (本程序已加入飛行前檢查表)
* 使用南北向跑道，正對風起飛
* 調整起飛最大推力輸出至80% :
  在Parameter搜尋欄輸入rwto，找到有關Max power的數據

## STEP3 : 飛行後檢討
1. 編寫飛行檢查表以及其他SOP
2. 還有很多參數要調整 (?
3. 飛行前先想像整個任務過程，試圖從中先找出可能遇到的問題
4. (其他)

## STEP4 : 未來展望
1. **裝上空速計**，因為精確的飛控需要正確的空速資訊，而GPS只能提供地速資訊，在風大的情況下，空速和地速將相差許多，引響飛控精確度
2. **跑到滑行指令新增**，使飛機以適當的加速度到達可升空速度再升空。
3. 裝上電腦 (?
4. (其他)










