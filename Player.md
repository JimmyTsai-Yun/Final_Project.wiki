# 一、目標
建立第一人稱視角控制

[<img width="1000"  src="https://user-images.githubusercontent.com/101856449/172118764-0534bcb2-20a1-40fc-8cd6-b357c19d8dd2.png">](https://youtu.be/IsGHsQXh03k)

# 二、內容
* 角色行動、視窗控制

<img width="600"  src="https://user-images.githubusercontent.com/101856449/172119840-eaa233af-e9da-419b-854c-8acea8717647.png">

首先要先幫Player這個物件加上Unity內建的Character Controller，這樣就能使用一些已經建立好的Method來操縱玩家的移動行為

<img width="600"  src="https://user-images.githubusercontent.com/101856449/172120436-6c38268c-4426-4682-a18b-9ab6d437dc9c.png">

圖中的isGround是一個bool值，用於確定玩家是否站在地面上，而velocity.y是用於給玩家一個向下的速度，以確保玩家走路時會保持在地面上

movement則是決定了玩家的移動方向，這邊使用Unity預設的方向及按鍵，也就是用WASD四個按鍵來控制，決定了方向後再用Character Controller的.Move的Method來使玩家移動

我們這邊設定了兩種移動形式，預設為走路，按住左邊的Shift則是跑步，因此會有兩種不同的移動速度

Character Controller中還有更多的設定可以使用，如：腳色跳躍、上樓梯等等，因為我們的遊戲用不到所以就沒有進一步增加玩家的移動方式

* 角色手電筒設計
* 角色走路晃動
* 角色腳步聲
# 完成
