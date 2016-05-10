**迷宮遊戲**

* Objective

利用三軸加速器偵測方向，然後用該方向控制在網頁上的物體，最終可以使該物體走出網頁上的迷宮。

同時，利用車子上的距離感測器偵測離牆壁的位置，並試圖走出迷宮。

兩者比較速度。

* List of software or hardware components

三軸加速器

Nitrogen6x

車子

html

Javascript

gcc 等。

* Schematic or flow diagram of your system

midterm： 轉動三軸加速器 -> 用code處理三軸加速器傳來的資料，將其換算成判斷資訊 -> 顯示在網頁上。

final: 車子偵測到牆壁 -> 發出蜂鳴聲警告 -> 中文語音念出車子轉彎的方向 -> 車子轉彎(持續沿著迷宮的其中一面牆壁前進) -> 走出迷宮。
