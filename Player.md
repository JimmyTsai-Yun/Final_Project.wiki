# 一、目標
建立第一人稱視角控制

[<img width="1000"  src="https://user-images.githubusercontent.com/101856449/172118764-0534bcb2-20a1-40fc-8cd6-b357c19d8dd2.png">](https://youtu.be/IsGHsQXh03k)

# 二、內容
* ### 角色行動、視窗控制

<img width="600"  src="https://user-images.githubusercontent.com/101856449/172119840-eaa233af-e9da-419b-854c-8acea8717647.png">

首先要先幫Player這個物件加上Unity內建的Character Controller，這樣就能使用一些已經建立好的Method來操縱玩家的移動行為

<img width="600"  src="https://user-images.githubusercontent.com/101856449/172120436-6c38268c-4426-4682-a18b-9ab6d437dc9c.png">

圖中的isGround是一個bool值，用於確定玩家是否站在地面上，而velocity.y是用於給玩家一個向下的速度，以確保玩家走路時會保持在地面上

movement則是決定了玩家的移動方向，這邊使用Unity預設的方向及按鍵，也就是用WASD四個按鍵來控制，決定了方向後再用Character Controller的.Move的Method來使玩家移動

我們這邊設定了兩種移動形式，預設為走路，按住左邊的Shift則是跑步，因此會有兩種不同的移動速度

Character Controller中還有更多的設定可以使用，如：腳色跳躍、上樓梯等等，因為我們的遊戲用不到所以就沒有進一步增加玩家的移動方式

* ### 角色手電筒設計
### 手電筒閃燈

<img width="600"  src="https://user-images.githubusercontent.com/101856449/172123172-f0d74f7e-498b-40d9-ae9b-44665072e5e1.png">

首先在玩家下方加一個Spotlight的子物件並調整位置以及角度、光線強度或顏色等等基本設定

接著新增一個flashlight的Script來使手電筒的光會像壞掉一樣閃燈

<img width="600"  src="https://user-images.githubusercontent.com/101856449/172125568-847cfe2b-8541-439b-b702-ce9c0a4d3cce.png">

我們使用Random Integer來控制燈的開關，在lightcontrol這個數字<=3的時後使燈閃一下，其餘時間保持開著

而lightcontrol的範圍設為1-30之間，這樣就能閃燈的頻率不會太高

最後在Update中用InvokeRepeating的方式呼叫FlashingLight這個Method就能達到效果了
### 手電筒延遲效果

為了讓手電筒更加逼真，因此嘗試使手電筒光線移動的速度比鏡頭(玩家視角)移動的慢一些，以達到仿真的目的

<img width="600"  src="https://user-images.githubusercontent.com/101856449/172130261-c1369999-196f-4af3-859e-ad3181a0d00e.png">

利用玩家鏡頭(Camera)和手電筒的位置相減，接著訂定一個手電筒轉動的速度

最後在Update中使手電筒在轉動時會往玩家鏡頭轉動的方向旋轉，並用固定的速度轉過去即可完成


* ### 角色走路晃動
* ### 角色腳步聲
# 完成
