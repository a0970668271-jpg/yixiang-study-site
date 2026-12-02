# 一相居士｜讀書與簡報作品集網站

純靜態高質感東方書房風作品集網站（HTML + CSS + Vanilla JS），無需後端伺服器，直接開瀏覽器或上傳 GitHub Pages／Netlify／Cloudflare Pages 即可公開分享。

## 專案結構
- `index.html`：主頁（書房扉頁、分類篩選書架、互動《致富心態》測驗、關於書房）
- `styles.css`：宣紙米白 × 玄黑 × 青銅古金 × 硃砂印記視覺樣式
- `app.js`：作品資料庫、精讀預覽 Modal 與 5 題互動測驗邏輯
- `assets/downloads/`：供訪客直接下載的簡報與研究報告
  - 已內建：`秦始皇陵兵馬俑_深度研究簡報.pptx`、`兵馬俑深度研究報告.md`、`十年後不被AI取代的工作與行動藍圖_一相居士.pptx`

## 如何補上先前歸檔的 3 套檔案啟用下載
將下列檔案複製進 `assets/downloads/`，並在 `app.js` 對應作品的 `downloadUrl` 填入 `./assets/downloads/檔名` 即可：
1. `致富心態_精華簡報.pptx`
2. `被討厭的勇氣_30頁完整簡報.pptx`
3. `致敬巴菲特_20條省思金句紀念冊.pdf`

## 本機預覽
```bash
python3 -m http.server 8080
```
接著用瀏覽器開啟 `http://localhost:8080`。

## 免費部署成公開網址（30 秒）
- **Netlify Drop**：直接把整個 `yixiang-study-site` 資料夾拖進 Netlify Drop 即可獲得 HTTPS 網址。
- **GitHub Pages / Cloudflare Pages**：推送至 GitHub 倉庫後啟用 Pages 即可永久免費託管。
