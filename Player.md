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

先前有提到我們宣告了一個Vector3叫做velocity，並讓velocity.y小於0使角色保持在地上

現在我們則寫了兩個Method令velocity.y一下子大於0一下子小於0，並且持續呼叫這兩個Method來達到讓角色走路時會上下晃動的效果，使得走路的樣子更加真實

<img width="600"  src="https://user-images.githubusercontent.com/101856449/172325906-dd7b7107-5952-4645-b5d0-d5e6fa8bc7c1.png">

ShakeCharacter會使velocity.y大於0，這時角色會往上浮，上浮後ShakeCharacter2則會讓角色往下掉，只要能持續呼叫這兩個Method就能達到我們要的效果了

<img width="600"  src="https://user-images.githubusercontent.com/101856449/172326618-cbe5b06e-b503-4cf1-807c-61cd0c2b30d7.png">

我們在走路及跑步時給兩個InvokeRepeating不同的時間差，使走路時晃動較慢，跑步時晃動較快，就能做出兩者的區別

* ### 角色腳步聲

在網路上找好適合的走路及跑步的腳步聲後，接著要使用Script來控制哪時後要讓哪個聲音播放

<img width="600"  src="https://user-images.githubusercontent.com/101856449/172327160-4768c67d-f5ad-4efa-8ed8-fec79c30ee93.png">

先宣告一個AudioSource的陣列，接著在宣告走路及跑步的腳步聲

<img width="600"  src="https://user-images.githubusercontent.com/101856449/172329038-1b80aef3-b835-4340-920e-44995b7ffd1f.png">

記得在Start裡面要抓到這個Components才能使用音源

<img width="600"  src="https://user-images.githubusercontent.com/101856449/172329630-7aa339db-9b35-4c0b-837e-c2757e2ad2a0.png">

然後在用到跑步或走路的按鍵時，控制哪個聲音要播放或停止即可

<img width="600"  src="https://user-images.githubusercontent.com/101856449/172330024-8826638b-2a4b-4535-83a7-2f5ee2b9f3ed.png">

腳步聲的AudioSource是掛在玩家上的，記得把Play On Awake關掉並把Loop開啟才能讓音效不會直接播放也不會跑一跑沒聲音

由於這個場景內不只一個Camera在運作，因此要把除了玩家以外的Camera中的Audio Listener都關掉，才不會發生錯誤

# 完成
