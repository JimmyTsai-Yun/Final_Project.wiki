# 一、目標
建立完整的怪物行為，包含動畫、3D模型、AI追蹤
# 二、內容
* ### 模型、動畫
模型與動畫的材料取自Mxamo，裡面包含完整的材質與動畫。將素材丟進unity後設定動畫會無限輪迴即完成
<img width="949" alt="image" src="https://user-images.githubusercontent.com/101797857/172117392-a9b61de6-97e8-4ce3-af68-cf2751099ac3.png">



***

* ### AI追蹤

分為兩種模式，第一種怪物會直直的追蹤玩家，第二種在玩家不在攻擊範圍內時怪物會隨設定的waypoint進行巡邏，若玩家進入攻擊距離則會進行追蹤。

<img width="499" alt="image" src="https://user-images.githubusercontent.com/101797857/172118587-d9de7c02-b9fd-4c08-9ce3-b36cb1daee8c.png">

巡邏的邏輯基本上是先設定目標waypoint，檢查與之的距離並更新新的目標waypoint，然後不停輪迴
<img width="512" alt="image" src="https://user-images.githubusercontent.com/101797857/172122253-edfcba4c-f502-4979-b615-6454c82991db.png">

# 完成
