---
title: AI 時代的軟體工程
description:
author: Denny Huang
keywords: AI, 軟體工程, 軟體危機, 軟體開發生命週期, SDLC, DevOps
url: https://denny.one/SITCON-Camp-2026-SE/
paginate: true
---

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-SJL6EQRW3V"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-SJL6EQRW3V');
</script>
<!-- _paginate: false -->

<style>
.image-credit {
  color: #666;
  font-size: 0.4em;
  line-height: 1.3;
  margin-top: 0.4em;
  text-align: right;
}
.image-credit--corner {
  bottom: 30px;
  margin: 0;
  position: absolute;
  right: 70px;
}
.image-credit--corner a {
  color: inherit;
}
section.photo-grid-bg[data-marpit-advanced-background="background"] > div[data-marpit-advanced-background-container] {
  display: grid !important;
  grid-template: repeat(2, 1fr) / repeat(2, 1fr);
}
.photo-grid-credit {
  background: rgba(0, 0, 0, 0.5);
  bottom: 28px;
  color: #fff;
  font-size: 0.32em;
  left: 32px;
  line-height: 1.3;
  margin: 0;
  padding: 0.35em 0.55em;
  position: absolute;
  right: 78px;
  text-align: left;
}
.photo-grid-credit a {
  color: inherit;
}
.footnote-link {
  color: #666;
  font-size: 0.42em;
  line-height: 1.3;
  margin-top: 1.2em;
}
.closing-report {
  align-items: center;
  display: grid;
  gap: 1.5em;
  grid-template-columns: 1fr auto;
  margin-top: 1.4em;
}
.closing-report p {
  margin: 0;
}
.closing-report strong {
  color: #555;
  display: block;
  font-size: 0.55em;
  margin-bottom: 0.35em;
}
.closing-report span {
  color: #666;
  display: block;
  font-size: 0.46em;
  line-height: 1.45;
}
.closing-report > a {
  font-size: 0.52em;
  font-weight: 700;
  white-space: nowrap;
}
.closing-credits {
  display: grid;
  gap: 1.8em;
  grid-template-columns: 1fr 1fr;
  margin-top: 1.8em;
}
.closing-credit h2 {
  color: #555;
  font-size: 0.55em;
  margin: 0 0 0.8em;
}
.closing-credit p {
  align-items: center;
  display: flex;
  font-size: 0.55em;
  gap: 0.55em;
  line-height: 1.3;
  margin: 0.5em 0;
}
.closing-credit img {
  height: 42px;
  width: 60px;
  object-fit: contain;
}
</style>

# AI 時代的軟體工程

SITCON Camp 2026 主線課程

<div class="title-meta">

## Denny Huang
### 2026/07/09

</div>

---

# Denny Huang

- <a href="https://sitcon.org/" target="_blank">SITCON 學生計算機年會</a> 共同發起人
- <a href="https://coscup.org/" target="_blank">COSCUP 開源人年會</a> 長期志工
- <a href="https://hitcon.org/" target="_blank">HITCON 台灣駭客年會</a>  長期志工
- GDG Cloud Taipei Organizer
- 曾任雷亞遊戲（Rayark Inc.） 資料分析團隊主管
- <a href="https://denny.one/" target="_blank">About me</a>

---

# 資訊「工程」

---

# 手機很快沒電怎麼辦？

---

## 流程
- 觀察與分析
- 設計方案
- 測試與改進
- 實現解決方案

---

# 科學方法

---

![bg contain](./img/The_Scientific_Method.svg)

<p class="image-credit image-credit--corner">圖片來源：<a href="https://commons.wikimedia.org/wiki/File:The_Scientific_Method.svg" target="_blank">Wikimedia Commons</a></p>

---

# [軟體工程](https://zh.wikipedia.org/zh-tw/%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B)？

---

- 系統性
- 規格化
- 可定量
- 程序化方法

---

# [軟體危機](https://zh.wikipedia.org/zh-tw/%E8%BD%AF%E4%BB%B6%E5%8D%B1%E6%9C%BA)

---

# 花蓮馬太鞍

---

<!-- _class: photo-grid-bg -->

![bg](img/ey-2025-09-28-guangfu-station-volunteer-crowd.jpg)
![bg](img/ey-2025-09-28-guangfu-volunteers-clean-mud.jpg)
![bg](img/presidentialoffice-54811102008-soldiers-mud-cleanup.jpg)
![bg](img/presidentialoffice-54811191195-loader-street-cleanup.jpg)

<p class="photo-grid-credit">圖片來源：<a href="https://www.ey.gov.tw/Page/9277F759E41CCD91/9611f887-849e-48f1-b6b4-e46c94c04722" target="_blank">行政院全球資訊網（新聞傳播處），2025-09-28，政府資料開放授權條款-第1版</a>；<a href="https://www.flickr.com/photos/presidentialoffice/albums/72177720329175933/" target="_blank">Lin Yen Ting / Office of the President（總統府），2025-09-25，CC BY 4.0</a></p>

---

# [今日專案](https://sitcon.org/camp2026-se-disaster-starter/)

---

# [打開 GitHub 組織](https://github.com/SITCON-Camp-2026/)

---

# repo 命名規則

```text
第 1 小隊 第 1 個人：t1-m1-se-disaster
第 1 小隊 第 2 個人：t1-m2-se-disaster
...
第 2 小隊 第 1 個人：t2-m1-se-disaster
第 2 小隊 第 2 個人：t2-m2-se-disaster
...
第 9 小隊 第 6 個人：t9-m6-se-disaster

```

---

![bg h:100%](./img/starter1.png)

---

![bg h:100%](./img/starter2.png)

---

![bg h:100%](./img/demo-result-xc.png)

---

![](./img/slide.png)
# [https://denny.one/SITCON-Camp-2026-SE/](https://denny.one/SITCON-Camp-2026-SE/)

---

# 光復超人平臺資訊流
![h:500px](./img/ri1.png)

---

# 小蜜蜂平臺資訊流
![h:500px](./img/ri13.png)

---

# 兩種設計方向

| 面向 | 光復超人 | 小蜜蜂 |
|---|---|---|
| 核心定位 | 建立較完整的災後協作平台 | 把重要需求送到可執行的人 |
| 設計重心 | 功能覆蓋、資料結構化、任務追蹤 | 低門檻、人工審核、快速派單 |
| 適合情境 | 任務量大、需要長期追蹤 | 變動快速、需要即時判斷 |

---

# 取捨一：功能完整 vs 聚焦單一流程

| 面向 | 光復超人 | 小蜜蜂 |
|---|---|---|
| 功能範圍 | 志工行前、人力媒合、物資配送、地圖整合 | 需求填單、審核、派單、接案 |
| 優點 | 能支援較完整協作流程 | 流程單純、容易快速上線 |
| 代價 | 系統與角色理解成本較高 | 可處理問題範圍較窄 |

---

# 取捨二：開放輸入 vs 人工審核

| 面向 | 光復超人 | 小蜜蜂 |
|---|---|---|
| 需求進入 | 較開放，需求可快速進入平台 | 需求進入後由人工審核調度 |
| 資料品質 | 較容易出現重複、不完整或不實資訊 | 較能過濾錯誤與可疑資訊 |
| 代價 | 需要後續查核與整理 | 依賴審核者，人力可能成為瓶頸 |

---

# 取捨三：自接任務 vs 調度派單

| 面向 | 光復超人 | 小蜜蜂 |
|---|---|---|
| 任務媒合 | 志工自行瀏覽、主動接案 | 審核後派單，執行者接案 |
| 優點 | 快速、分散、降低管理成本 | 較能確認任務是否合理 |
| 風險 | 熱門任務被搶接，冷門任務沒人處理 | 調度者負擔高，難以擴大 |

---

# 軟體開發生命週期（SDLC）
- Request and Analysis Phase（需求與分析階段）
- Design Phase（設計階段）
- Coding Phase （撰寫階段）
- Testing Phase（測試階段）
- Maintenance Phase （維護階段）

---

# DevOps Infinity Loop
![h:500px](./img/devops.svg)
<p class="image-credit">改作自 <a href="https://commons.wikimedia.org/wiki/File:Devops-toolchain.svg" target="_blank"><em>Devops-toolchain.svg</em></a>，原作者 Kharnagy，來源 Wikimedia Commons，採 <a href="https://creativecommons.org/licenses/by-sa/4.0/deed.zh-hant" target="_blank">CC BY-SA 4.0</a> 授權；由 Denny Huang 修改並翻譯，本改作同樣採 CC BY-SA 4.0。</p>

---

![bg](./img/harness.png)

---

# Request and Analysis Phase 需求與分析階段

---

## 找 Agent 來做使用者訪談

---

# 使用 01-interview-kit

---

# Design Phase 設計階段

---

## 用 Mermaid 建立流程圖，幫助人類與 AI 共同理解

```
flowchart LR
  Flickr[Flickr<br/>照片與相簿來源]
  Sheets[Google Sheets<br/>正式照片索引]
  AppsScript[Apps Script<br/>Sheets 內維護輔助]
  Pages[公開搜尋前端<br/>唯讀找圖介面]
  AI[AI 助手與 agent<br/>找圖與標記候選]
  Users[籌備團隊與公開使用者]

  subgraph Project[這個專案提供的能力]
    Rules[資料規則<br/>schema / taxonomy / 欄位文件]
    Intake[匯入與同步工具<br/>相簿盤點 / intake / validation]
    Interfaces[使用介面原始碼<br/>GitHub Pages / Apps Script]
    AIGuide[AI 輔助流程<br/>prompt / run artifact / report]
  end

  Flickr -->|相簿與照片 metadata| Intake
  Rules --> Intake
  Intake -->|候選列與同步計畫| Sheets
  Interfaces -->|clasp deploy| AppsScript
  Interfaces -->|GitHub Actions artifact| Pages
  Rules --> AppsScript
  AppsScript -->|提示與校對| Sheets
  Sheets -->|build-time 公開 CSV / static artifact| Pages
  Sheets -->|公開 photos CSV / Sheet| AI
  AIGuide -->|輸入規則與報表| AI
  AI -->|找圖建議或候選標註| Users
  Pages -->|搜尋與篩選| Users
  Users -->|確認後編輯| Sheets
```

---

## 用 Mermaid 建立流程圖，幫助人類與 AI 共同理解
![w:1100px](./img/finder-project-architecture.svg)

---

# 使用 02-flow-design-kit

---

# 實作！

---

# 交流分享
- 你下了什麼 prompt 特別有用？
- 你 prompt 說了什麼沒有達成目的甚至有反效果？

---

# Q & A

---

# Thanks for listening

<div class="closing-report">
<p><strong>這堂課的成果如何？</strong><span>課程結束後，另外整理了實際課堂、全班成果、Git 紀錄與教學反思。</span></p>
<a href="http://denny.one/SITCON-Camp-2026-SE/report/" target="_blank">查看課程成果報告 →</a>
</div>

<div class="closing-credits">
<section class="closing-credit">
<h2>特別感謝</h2>
<p><img src="./img/moda.svg" alt=""> <a href="https://moda.gov.tw/" target="_blank">數位發展部</a></p>
<p><img src="./img/cloudflare.svg" alt=""> <a href="https://cloudflare.com" target="_blank">Cloudflare</a></p>
</section>
<section class="closing-credit">
<h2>本投影片採用</h2>
<p><img src="./img/by-sa.png" alt=""> <a href="https://creativecommons.org/licenses/by-sa/4.0/deed.zh-hant" target="_blank">CC BY-SA 4.0</a> 釋出</p>
<p><img src="./img/marp.svg" alt=""> <a href="https://marp.app/" target="_blank">Marp</a> 製作</p>
</section>
</div>
