# 职脉雷达 JobRadar · Internship Discovery & Scoring Dashboard

**多源实习岗位发现、真实性核验与薪资×难度可视化分析工作台**  
*Multi-Source Internship Discovery, Authenticity Check &amp; Salary-Difficulty Quadrant Dashboard*

<p>
  <a href="https://victorious-water-04fc89b00.4.azurestaticapps.net"><img src="https://img.shields.io/badge/%E2%96%B6%20Live%20Demo-Azure%20(%E5%9B%BD%E5%86%85%E7%9B%B4%E8%BF%9E)-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" /></a>
  <img src="https://img.shields.io/badge/Dataset-710%2B%20Public%20Roles-0F766E?style=flat-square" />
  <img src="https://img.shields.io/badge/Tech-PWA%20%7C%20ECharts%20%7C%20Serverless-334155?style=flat-square" />
</p>

## 界面预览 / Preview

![JobRadar Dashboard](./preview.png)

## 关键功能 / Key Features

- **数据管道与质量核验**：A/B/C 三级真实性核验、**SHA-256 去重**、0–100 规则评分，支持 CSV / JSON 双引擎导出。
- **薪资 × 要求难度四象限分析**：横轴月薪中位数（K/月）、纵轴综合要求难度（1–10 分），一眼锁定「黄金性价比」岗位。
- **多维联动筛选**：支持赛道、城市、学历、校招/实习属性与热门技能标签（`Python` / `Agent` / `RAG` / `SQL` / `MCP`）实时联动筛选。
- **国内直连托管**：公开看板部署于 **Azure Static Web Apps**，支持移动端 PWA 离线浏览。

> **隐私与安全说明**：本仓库不含任何个人私有 Token、Cookie 或账号配置文件，仅展示脱敏后的公开岗位分析方案。
