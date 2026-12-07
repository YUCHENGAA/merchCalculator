# 周邊計算機 Merch Calculator

一個以 Vue 3 與 Vite 建置的快閃店周邊購物計算工具，支援商品數量調整、金額試算、滿贈及免運門檻提示。

線上版本：https://yuchengaa.github.io/merchCalculator/

## 功能

- 商品列表瀏覽與數量調整
- 點擊商品圖片可開啟放大預覽
- 即時計算購物車商品總額
- 顯示滿贈門檻與免運門檻剩餘金額
- 支援多幣別顯示與商品對照價格
- 針對手機與桌面版提供響應式版面
- 使用 Hash Router，適合部署至 GitHub Pages

## 支援頁面

| 頁面 | 路徑 |
| --- | --- |
| 首頁 | `#/` |
| Bomtoon 2027 Season’s Greetings | `#/bomtoonGreetings` |
| Lezhin 2027 Season’s Greetings | `#/lezhinGreetings` |
| World Tour 2 | `#/worldtour` |
| 女僕系列 2 | `#/salon2` |
| WEFESTA | `#/wefesta` |
| 終熾完結紀念慶典系列 | `#/anniversaryCelebration` |

## 使用技術

- [Vue 3](https://vuejs.org/) - Composition API 與 `<script setup>`
- [Vite](https://vite.dev/) - 開發伺服器與打包工具
- [Vue Router](https://router.vuejs.org/) - Hash 路由
- [Vant 4](https://vant-ui.github.io/vant/) - 步進器、彈窗、抽屜與圖片預覽元件
- [GitHub Actions](https://docs.github.com/actions) - 自動部署至 GitHub Pages

## 開發環境

需求：

- Node.js 22 或以上
- npm

安裝依賴：

```bash
npm ci
```

啟動開發伺服器：

```bash
npm run dev
```

建置正式版本：

```bash
npm run build
```

預覽正式版本：

```bash
npm run preview
```

## 專案結構

```text
src/
  components/       共用商品卡片、購物車摘要與導覽元件
  data/             各活動商品資料與價格
  router/           頁面路由設定
  views/            各快閃店或活動頁面
  assets/           商品圖片與圖示資源
public/             公開靜態資源
.github/workflows/  GitHub Pages 部署流程
```

## 新增活動頁面

1. 在 `src/data/` 新增商品資料檔案。
2. 在 `src/views/` 建立活動頁面。
3. 在 `src/router/index.js` 加入新路由。
4. 在 `src/components/Header.vue` 的選單中加入導覽項目。
5. 執行 `npm run build`確認打包結果。

商品資料通常包含：

- 商品名稱與圖片
- 商品價格與數量
- 韓幣、台幣或日幣對照價格（視活動需求）

## 部署

專案已設定 GitHub Actions，自動流程會在程式碼推送至 `main` 分支時：

1. 安裝 Node.js 依賴
2. 執行 `npm run build`
3. 將 `dist/` 部署至 GitHub Pages

也可以在 GitHub Actions 頁面手動執行 `Deploy Vite App to GitHub Pages` 工作流程。

## 注意事項

本網站計算的金額、滿贈與免運門檻僅供參考；實際規則、價格及庫存請以各官方網站下單時顯示資訊為準。
