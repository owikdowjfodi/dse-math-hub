# HKDSE 數學實戰工作區（零預算 GitHub Pages 靜態網站）

專為 **2026／2027 屆 HKDSE 數學科（必修 20 單位 ＋ M1 ／ M2）** 打造的免登入、零伺服器、零營運成本靜態輔助學習網站。功能結構借鏡 `m2-master`，UI 設計與互動動效全面依 **Taste Skill**、**GreenSock GSAP** 與 **Impeccable** 規範重構，並完整納入經雙模型交叉核實的 2026／2027 考綱修訂與考場實務。

## 核心功能
- **首頁目標分流與三垂線即時體驗**：一鍵切換 4 組目標等級路線（保底 Lv 2–3、穩 4、衝 5、衝 5*/5**），並直接在首屏操作 GSAP 驅動的 2026 新增三垂線定理立體構作演示器。
- **倒數十天實戰衝刺與七類錯因本**：完整 Day 10 至 Day 1 任務打卡（支援「精簡清單／詳盡步驟與防伏」雙模式）與隔日（D+1）／三日後（D+3）錯題重做追蹤，全部存於 `localStorage` 並支援 JSON 匯出／匯入。
- **2026／2027 課程大綱與 2012–2025 舊卷避坑篩選器**：標註已刪（極坐標、離差單項插刪、公式累積誤差）、增潤（十六進制）與新增（三垂線定理、2027 M1/M2 甲部簡易短題），採零侵權題號索引與 GSAP Flip 流暢篩選。
- **公式條件記憶卡與三大 GSAP 互動實驗室**：本地打包 KaTeX 嚴格渲染、遮蓋公式／條件自測模式，搭配「三垂線定理」、「M1 標準正態 $A(z)$ 查表」與「圓方程直線交點 $\Delta$」互動實驗室。
- **原創實戰題庫與工具雷達**：100% 原創合規變式題（鍵盤 `1–4` 選答＋節奏計時）、65:35 必修加權計分器（區分完整卷與刪題診斷卷）、Casio fx-3650P II（`BASE 3`、`SD 4`）／fx-50FH II 分型號驗證卡與 A4 可列印考前裝備表。

## 本地開發與驗證
先解壓 `dse-math-hub-github-ready.zip`，再進入解壓後包含 `package.json` 嘅資料夾。

```bash
npm ci
npx tsc --noEmit   # 檢查 TypeScript
npm run build      # 產出相對路徑靜態檔至 dist/
npm run preview    # 本地預覽建置結果
```

## GitHub Pages
網站網址：https://owikdowjfodi.github.io/dse-math-hub/

`main` 分支更新後，GitHub Actions 會解壓原始碼、檢查 TypeScript、建置網站並發佈。亦可從 **Actions → Deploy HKDSE Math Hub to GitHub Pages → Run workflow** 手動重新部署。更新網站時，修改解壓後嘅專案檔案，再以相同檔名上載更新後嘅 ZIP。
