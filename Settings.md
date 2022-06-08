#  一、目標
建立遊戲各項設定，包括暫停、音量調整、滑鼠靈敏度、重新開始、回到主頁面，以及相對應UI

# 二、內容
* 遊戲暫停
1. 建立script控制暫停與開始
2. 宣告全域的布林值變數讓其他所需控制可以判斷遊戲是否正在暫停
3. 在update 判斷遊戲是否要暫停，並依條件執行resume與 pause的方法


* 音量調整
1. 設定audio mixer 並 exposed parameter並將怪物的audio sources設定進指定mixer
2. 建立slider UI
3. 利用script去控制slider讀取到的值，再指派給audio mixer
* 滑鼠靈敏度調整
1. 與音量一樣，但將讀取到的值指派給mouselook 中的mouse sensitivity
* 重新開始、回到主頁面、繼續
1. 在暫停的script 中另外寫按鍵的方法並指派
# 完成