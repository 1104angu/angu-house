# angu-house

安谷屋：安谷的 RP 作品集網站。網址 https://1104angu.github.io/angu-house/

## 頁面

- `index.html`：首頁的像素房間，也包含走廊畫廊、轉角樓梯、主展間、內心世界（同一頁換場景，音樂不會斷）
- `worlds.html` 世界觀、`games.html` 小遊戲、`about.html` 關於我、`awards.html` 得獎、`links.html` 書籤
- `cards.html`：舊的卡片牆頁面，導覽列已改成直接進畫廊，目前沒有連結指向它

## 平常要改的地方

- 加新卡：在角色卡 Google 試算表加一行並勾「上架」，畫廊會自動多一幅（欄位：上架、卡名、封面、連結、分類、簡介、月份）
- 試算表網址：`cards.js` 第 3 行 `CARDS_SHEET`
- 沙發上的朋友名字與網站：`friends.js`
- 版本號：`i18n.js` 裡的 `SITE_VER`
- 換房間或場景底圖後：把 `index.html` 裡的 `ROOM_VER` 加一，瀏覽器才不會讀舊圖
- 改了 `i18n.js`、`style.css` 這類共用檔：各頁引用網址後面的 `?v=` 要換新

## 資料夾

- `img/room.png`：房間底圖
- `img/scenes/`：走廊、樓梯、主展間、草地底圖與大畫
- `img/sprites/`：安谷、貓、巴克、朋友、相馬等角色圖
- `skills/`：內心世界六隻貓發的 skill 壓縮檔
