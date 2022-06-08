# 一、目標
在畫面中建立即時小地圖顯示玩家位置與環境
# 二、內容
* 小地圖UI
1. 建立新的鏡頭位在玩家的頭頂，並設置為Orthographic
2. 建立rander texture 並將拖進鏡頭中的target texture
3. 建立canvas 與raw image，並把rander texture 拖進raw image 的texture 中
 
<img width="957" alt="未命名" src="https://user-images.githubusercontent.com/101797857/172520400-6fe5a474-dbb2-499b-9e34-eb0efa8376c1.png">

* 小地圖鏡頭與光源
1. 為了使小地圖中的元素較為明亮，須將遊戲中的光影與小地圖的光影分開來
2. 建立不同屬性的layer 並將地圖物件分類
3. 在鏡頭與燈源上的culling mask 做篩選，即可達成。


4. 建立script來處理鏡頭會隨玩家轉頭而跟著旋轉地圖。
<img width="381" alt="image" src="https://user-images.githubusercontent.com/101797857/172521038-29dacdf2-5fba-4ae4-8bda-5f3df81b78d8.png">

* 小地圖環境建置
1. 有了鏡頭與光源的辨識後，就可以將原本的場景(給玩家實際看到的)複製出來，或另外做簡化，並設置minimap的layer
<img width="161" alt="未命名" src="https://user-images.githubusercontent.com/101797857/172521563-a2062a46-eadc-4e6d-8b85-0c5b03321f9f.png">


# 完成