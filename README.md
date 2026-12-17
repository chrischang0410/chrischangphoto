# chrischangphoto.com — Chris Chang 攝影作品集

靜態網站，部署於 Cloudflare Pages（專案 `chrischangphoto`，網域 chrischangphoto.com）。
照片清單由 `data.json` 驅動，可透過 `/admin` 後台自行管理，不需改程式碼。

## 倉庫結構

```
index.html      網站主頁（單頁：Home / Works / About / Services / Contact）
data.json       照片資料（主頁精選、四分類相簿、封面）— 後台編輯的就是這個檔
admin/
  index.html    後台管理頁（繁體中文），用 GitHub token 登入後編輯 data.json、上傳照片
about.jpg       About 頁個人照片
sports/         體育照片
music/          音樂照片
portrait/       人像照片
events/         活動照片
```

## data.json 格式

```json
{
  "homepage":   [ { "src": "sports/CHR06524.jpg" },
                  { "src": "music/YII08849.jpg", "figureClass": "land" },
                  { "src": "sports/CHR06991.jpg", "imgClass": "crop-head" } ],
  "categories": { "sports": [ { "src": "sports/..." } ], "music": [], "portrait": [], "events": [] },
  "covers":     { "sports": { "src": "sports/c_13.jpg", "position": "center" }, "...": {} }
}
```

- `figureClass`: 主頁手機版版型 — `land`（橫式 3:2）、`tall`（直式 2:3），省略為預設 4:5。
- `imgClass`: 主頁裁切 — `crop-head`（靠上，保頭）、`crop-feet`（靠下，保腳）。
- `covers.*.position`: Works 封面 `object-position`，如 `center 30%`、`60% 78%`。

## 後台使用（/admin）

1. 在 GitHub 建立 Fine-grained personal access token：只授權本倉庫，權限 Contents: Read and write。
2. 開 `https://chrischangphoto.com/admin`，填 GitHub 帳號、倉庫名稱、token，按「連接並載入照片」。
   Token 只存在該裝置瀏覽器的 localStorage。
3. 分頁：主頁精選 / 體育 / 音樂 / 人像 / 活動 / 封面。可上傳（自動縮到最長邊 1600px、JPEG）、
   刪除（僅從清單移除，檔案仍在倉庫）、拖曳或 ↑↓ 排序、挑封面。
4. 按「儲存到網站」後 commit `data.json`，Cloudflare Pages 自動部署，約 1 分鐘生效。

## 部署

Cloudflare Pages 連接本 GitHub 倉庫，build command 留空，output directory 為根目錄 `/`。
push 到預設分支即自動部署。手動改版面時直接編輯 `index.html` 後 push 即可。
