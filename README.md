# 貨櫃疊疊船｜手機打開就能玩的 3D 物理小遊戲

> Stack swinging shipping containers onto a boat that really floats and tilts. Tap to release, chain perfect drops to inflate the stabilisers, and survive the ferry wake. Buoyancy, crane ropes and collisions run in Rapier; every container adds a music layer in Tone.js. Rendering by three.js. Made by Claude Opus 5.6.

黃昏的港口，點一下放開貨櫃，疊到會晃的船上。船是真的浮在海上，疊歪就會傾斜；連續完美，浮筒會充氣讓船更穩。掉 3 個進海裡就結束。

**直接玩（手機、電腦都可以，不用下載）：https://emilyduet.github.io/rapier-container-stack/**

影片：https://youtu.be/u_Q-k6DnN3E

![大浪打來，整座塔傾斜](media/tilt.jpg)

## 怎麼玩

1. 點一下畫面（或按滑鼠），放開吊車上的貨櫃。
2. 疊得準是「完美」；連續完美，船底的浮筒會充氣，船更穩。
3. 疊歪了船就會歪，掉 3 個進海裡就結束。小心渡輪帶來的大浪。

| 越疊越高 | 手機直式 |
|---|---|
| ![越疊越高](media/stack.jpg) | ![手機直式](media/phone.jpg) |

## 我們的實測

- Claude Opus 5.6 做這一款花了 47 分 52 秒，輸出 143,263 個 token，遊戲程式 405 行。
- 手機尺寸：上船 15 個，11 個完美，疊到 38.9 公尺，1600 分，每秒 60 格，0 個錯誤。
- 電腦尺寸：上船 13 個，8 個完美，疊到 33.7 公尺，1150 分，每秒 60 格，0 個錯誤。
- 放手時機抖動（各 30 場）平均上船：不抖 18.2 個、0.03 秒 21.1、0.06 秒 16.2、0.09 秒 13.4、0.12 秒 10.7。
- 浮筒（各 40 場，抖 0.06 秒）：有浮筒平均 15.9 個，關掉 12.1 個。
- 用電腦模擬的手機觸控（390x844）和滑鼠（1280x720）玩過，沒有在每一種實體手機上測過，有問題歡迎開 issue。

## 踩到的坑

- **貨櫃像溜冰**：船和貨櫃都鎖住 z 軸，摩擦就失效。改成不鎖，用小力拉回中線。
- **貨櫃被甩上天**：改吊車路線時，貨櫃被繩子甩出去。改成先算貨櫃要走的路，再反推吊車位置。
- **疊高看不到船**：電腦版疊高後船跑出畫面，鏡頭改成越疊越高就越拉越遠。

## 自己改

1. 按右上角 Code → Download ZIP，解壓縮。
2. 在資料夾裡開一個本機網站（直接點兩下 index.html 不行，瀏覽器會擋）：有 Python 就執行 `python -m http.server 8000`，再打開 http://localhost:8000 。
3. 把 `prompt.txt` 和 `KIT.md` 貼給 Claude Code，說你想改什麼。

網址加 `?demo=1` 會自動玩，加 `?perf=1` 會顯示 fps 和物理花的時間。

## 裡面有什麼

- `index.html`：整個遊戲
- `vendor/kit.js`：我們寫的小工具，把畫面、物理、聲音接起來（用法看 `KIT.md`）
- `prompt.txt`：給 Claude 的題目原文
- `design-notes.md`：Claude 做完自己寫的筆記
- `vendor/rapier`、`vendor/tone`、`vendor/three`：原專案的檔案和授權

## 授權

我們寫的部分採 [CC BY-NC 4.0](LICENSE)：歡迎玩、改、分享，請標示 EmilyDuet 並附上這個專案的連結，不可以商業使用。

[Rapier](https://github.com/dimforge/rapier.js)（Apache-2.0）、[Tone.js](https://github.com/Tonejs/Tone.js)（MIT）、[three.js](https://github.com/mrdoob/three.js)（MIT）照原專案的授權。這是個人研究作品，跟這三個專案沒有合作關係。

製作：[EmilyDuet](https://www.youtube.com/channel/UC3T-DiCgDp4_JdcTGE6ZIFQ)
