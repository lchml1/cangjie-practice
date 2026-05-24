# ⌨️ 倉頡練習 · Cangjie Practice

A simple HTML-based Cangjie typing practice web app. 
這是一個純靜態、免安裝的倉頡輸入法練習網頁，點開連結就能立刻在手機或電腦上開始練習！

> 🤖 **Project Status:** A hobby project born from vibe coding with Claude.
> 一個純粹靠感覺與 Claude 一起「Vibe Coding」敲出來的趣味成果。

---

## 💡 特色功能 (Features)

* **⚡ 點開即玩，免下載安裝**：利用 GitHub Pages 託管，無論是 Windows、Mac 還是手機瀏覽器，點擊連結秒速載入。
* **📚 動態雙模式字典**：
    * *線上模式*：自動從開源 RIME 倉頡五代字庫獲取 20,000+ 字的完整字典。
    * *離線模式*：若網路載入不順，會自動觸發限時令，秒速切換至內建常用字 mini-dict，絕對不卡死。
* **🎨 高質感暗黑風 UI**：精緻的虛擬鍵盤、字首/字尾動態提示、實時正確率（Accuracy）與打字數統計。
* **🎉 完成與激勵機制**：內建隨機古文句子練習，打完會隨機掉落專屬鼓勵金句與煙火 Emoji 慶祝！

---

## 🛠️ 技術棧 (Tech Stack)

純粹、輕量、無依賴：
* **Frontend:** HTML5 / CSS3 (套用 Noto Serif TC 與 JetBrains Mono 優雅字體)
* **Logic:** Vanilla JavaScript (Async/Await, Fetch API, AbortController 逾時控制)

---

## 🚀 快速上手 (How to Run)

1. 點擊專案的正式發布網址（請自行替換成你的 GitHub Pages 網址）：
   `https://<你的GitHub帳號>.github.io/cangjie-practice/`
2. 看著畫面上的提示漢字，在鍵盤上敲擊對應的倉頡字母。
3. 答對時鍵盤會閃爍綠燈，答錯則會貼心顯示正確拆碼提示。

---

## 🤝 鳴謝 (Credits)

* **Dict Source:** 倉頡五代字庫源自開源項目 [rime/rime-cangjie](https://github.com/rime/rime-cangjie)。
* **AI Pair Programmer:** Powered by **Claude**, thanks for the perfect vibe coding experience! ✨
