# 医美设备外贸网站 · 建站方案 + Claude Code 执行指令

> 品类：Diode Laser（激光脱毛）/ IPL / EMS 身体塑形等
> 目标市场：欧美为主（英文站）
> 核心目标：**SEO 带来自然流量 → 沉淀高意向询盘 → 促成经销/采购成交**
> 站点规模：完整多页企业站（产品线 + 关于 + 联系 + 博客）

---

## 一、战略结论（建站前必须锁定的 5 件事）

这几条是本次调研国际同行（Alma、BTL、Cutera 高端品牌 + Liton、Stelle、Newangie、SEA HEART 等出口型厂商）+ B2B 外贸 SEO 最佳实践后得出的，直接决定网站能不能带来询盘：

1. **技术栈必须服务端渲染（SSR/SSG）。** 用 Next.js（App Router）。产品参数表、认证信息等最值钱的内容必须服务端渲染成 HTML，纯客户端 JS 渲染会导致 Google 抓不到 → SEO 直接失败。
2. **产品筒仓结构（Silo）。** 每个品类独立成页、独立 URL、独立参数表、独立应用场景与 FAQ。不要把所有产品堆在一页。
3. **打高意向长尾词，不打大词。** 目标词是带采购意图的：`diode laser hair removal machine manufacturer` / `808nm diode laser machine for sale` / `EMS body sculpting machine wholesale` / `IPL SHR machine supplier`。避开纯消费者大词。
4. **信任信号前置。** FDA / CE / ISO13485 / RoHS 认证、工厂实力、成立年份、出口国家数、before/after 对比、OEM/ODM 能力，要在首页和每个产品页显著位置出现。
5. **询盘入口多且轻。** 每个产品页都要有内嵌表单 + WhatsApp 浮标 + "Request a Quote" 按钮，不是只在联系页放一个表单。

---

## 二、目标受众（两类，页面要分别照顾）

| 受众 | 诉求 | 页面对策 |
|---|---|---|
| **海外经销商 / 批发商** | 利润空间、OEM/ODM、起订量、独家代理、供货稳定 | 独立 "Distributors / OEM" 页；首页强调工厂、产能、贴牌 |
| **诊所 / Med Spa / 沙龙** | 临床效果、认证、售后培训、投资回报 | 产品页强调 before/after、认证、培训与质保 |

---

## 三、网站地图（Sitemap）

```
/                             首页 Home
/products                     产品总览（按品类分组）
  /products/diode-laser-hair-removal      激光脱毛（核心品类，重点做）
  /products/ipl-shr-machine               IPL / SHR
  /products/ems-body-sculpting            EMS 身体塑形
  /products/[其他品类...]                  （Pico / ND:YAG / RF / HIFU 等按需扩展）
  /products/[product-slug]                单品详情页（每个型号一页）
/applications                 应用/适应症总览
  /applications/hair-removal
  /applications/skin-rejuvenation
  /applications/body-contouring
/about                        关于我们（工厂 + 实力 + 时间线）
/why-us / /oem-odm            OEM/ODM 与经销合作
/certifications               认证与合规（FDA/CE/ISO13485/RoHS）
/resources | /blog            博客（SEO 内容引擎）
  /blog/[post-slug]
/contact                      联系/询盘
/request-a-quote              询盘落地页（可与 contact 合并）
```

**URL 规则**：全小写、连字符分词、语义化、层级清晰（`example.com/products/diode-laser-hair-removal`），禁止参数化乱码 URL。

---

## 四、逐页内容模块（Claude Code 按此搭建）

### 1. 首页 Home
- **Hero**：一句话价值主张（如 "Professional Diode Laser, IPL & EMS Systems — FDA & CE Certified Manufacturer"）+ 主 CTA "Request a Quote" + 副 CTA "View Products"
- **信任条**：FDA / CE / ISO13485 / RoHS logo 横条 + "20+ Years" / "Exported to 80+ Countries" / "OEM/ODM Available" 数据块
- **核心品类卡片**：Diode Laser / IPL / EMS 三张卡，各自跳转品类页
- **为什么选我们**：工厂自产、美国进口激光源、质保、售后培训（图标 + 短文案）
- **Before/After 对比**（真实案例，若有）
- **应用场景**：脱毛 / 嫩肤 / 塑形
- **客户与出口地图** / 展会露出（Dubai、Düsseldorf 等）
- **询盘区块**（内嵌表单）+ 底部 CTA

### 2. 产品品类页（模板，每品类一页）
以 `diode-laser-hair-removal` 为样板：
- H1 含目标关键词（"Diode Laser Hair Removal Machine — Manufacturer & Supplier"）
- 技术原理（选择性光热作用简述）+ 卖点（多波长 755/808/940/1064nm、功率档位、蓝宝石冷却、无痛、适配所有肤色）
- **参数对比表**（同品类下多个型号横向对比，服务端渲染）
- 应用部位 + before/after
- 认证与质保
- FAQ（含 FAQ Schema）
- **本页内嵌询盘表单** + WhatsApp
- 相关型号 / 相关博客内链

### 3. 单品详情页（每个型号一页）
- 产品图（多角度）+ 型号名 + 一句卖点
- 规格参数表（波长、功率、光斑、冷却、屏幕、电压等）
- 卖点分点 + 视频（若有）
- OEM 定制说明（外壳/LOGO 定制）
- 认证 + 质保 + 交期
- CTA：Get a Quote / Request Sample / Download Catalog
- Product Schema 标记

### 4. 关于我们 /about
公司故事、成立年份、工厂/产线实拍、研发实力、产能、时间线、团队、愿景。目的是建立 EEAT（经验/专业/权威/可信）。

### 5. OEM/ODM 与经销 /oem-odm
贴牌流程、可定制项、起订量、独家代理政策、供货与物流、合作伙伴支持。面向经销商。

### 6. 认证与合规 /certifications
FDA listing、TUV CE (MDR)、ISO13485、RoHS、EAC 等证书展示 + 质检流程（如 48h 老化测试、可追溯序列号）。

### 7. 博客 /blog（SEO 内容引擎，长期带流量）
选题打高意向 + 决策类关键词：
- "How to Choose a Diode Laser Hair Removal Machine (Buyer's Guide)"
- "755 vs 808 vs 1064nm: Which Wavelength for Which Skin Type"
- "Diode Laser vs IPL for Hair Removal"
- "How EMS Body Sculpting Works: HIFEM Explained"
- "FDA & CE Certification for Aesthetic Devices: What Importers Must Know"
每篇文末强 CTA + 相关产品内链。

### 8. 联系 / 询盘 /contact
表单（Name / Email / Country / Company / Message + 产品下拉选择）+ WhatsApp + Email + 地址 + 地图。表单尽量短，字段越少转化越高。

---

## 五、SEO 技术要求（硬指标，逐条落实）

- **渲染**：Next.js App Router，产品页/品类页用 SSG 或 SSR，确保内容在 HTML 源码中可见。
- **每页独立** `<title>` 与 `meta description`，含目标关键词，长度合规。
- **语义化 HTML**：每页唯一 H1，H2/H3 层级清晰。
- **结构化数据（JSON-LD）**：`Organization`（首页）、`Product`（产品页）、`FAQPage`（含 FAQ 的页）、`BreadcrumbList`。
- **性能 / Core Web Vitals**：图片用 `next/image` + WebP + 懒加载；LCP < 2.5s；移动端优先。
- **`sitemap.xml` + `robots.txt`** 自动生成。
- **内链**：品类页 ↔ 单品页 ↔ 博客互链，形成主题集群。
- **canonical 标签**、**alt 文本**（含关键词）、**面包屑导航**全站覆盖。
- **多语言预留**（i18n 结构，先做英文，后续可加西/法/德/阿语，用 hreflang）。
- **图片文件名语义化**（`diode-laser-808nm-machine.webp` 而非 `IMG_001.jpg`）。

**目标关键词种子清单**（Claude Code 分配到对应页面）：
```
diode laser hair removal machine manufacturer / supplier / for sale / wholesale
808nm diode laser machine  ·  755 808 1064 diode laser
IPL SHR machine manufacturer  ·  IPL photofacial machine supplier
EMS body sculpting machine  ·  HIFEM body contouring machine wholesale
aesthetic laser machine manufacturer China  ·  OEM laser hair removal machine
```

---

## 六、询盘转化设计（把流量变成询盘）

- **全站粘性 CTA**：右下角 WhatsApp 浮标 + 顶部/悬浮 "Request a Quote" 按钮。
- **每个产品页内嵌短表单**（不用跳转到 contact）。
- **信任前置**：表单旁放认证 logo + "We reply within 24h" + 已服务国家数。
- **多种联系方式**：WhatsApp / Email / 表单，照顾不同地区习惯。
- **Lead magnet**：可下载 "Product Catalog PDF" / "Price List"，换取邮箱。
- **表单字段最小化**：Name、Email/WhatsApp、Country、Message、感兴趣的产品（下拉）。
- 表单提交 → 邮件通知到业务员邮箱（用如 Resend / Formspree / 自建 API route）。

---

## 七、设计风格方向

- **调性**：干净、专业、医疗级信任感（欧美买家吃这一套，避免国内常见的花哨堆砌）。
- **配色**：以白/浅灰为底 + 一个主色（深蓝或青绿，传达医疗+科技），克制使用。
- **排版**：无衬线字体（Inter / Geist 之类），大量留白，参数表清晰易读。
- **图片**：高质量产品图 + 工厂实拍 + before/after，忌用廉价素材图。
- **移动端优先**：欧美 B2B 也大量用手机初筛供应商。
- **响应式 + 无障碍（a11y）**：语义标签、对比度达标、键盘可导航。

---

## 八、你（业务员）需要准备的素材清单

Claude Code 建站需要真实素材才有说服力，请提前准备：
- [ ] 公司名 / Logo / 品牌色（如有）
- [ ] 产品高清图（各型号、多角度）
- [ ] 各型号规格参数（波长/功率/光斑/冷却/电压等）
- [ ] 认证证书图（FDA / CE / ISO13485 / RoHS…）
- [ ] Before/After 真实案例图（脱毛/嫩肤/塑形）
- [ ] 工厂 / 产线 / 团队照片
- [ ] 公司简介（成立年份、产能、出口国家、展会经历）
- [ ] 联系方式（WhatsApp / Email / 地址）
- [ ] 产品目录 PDF（作为 lead magnet，可后补）

> 素材没齐也能先搭：Claude Code 可用占位内容 + 占位图先把结构和 SEO 框架做出来，你后续替换真实素材即可。

---

## 九、分阶段执行

**Phase 1 — MVP（先上线、先能被搜到、先能收询盘）**
首页 + 3 个核心品类页（Diode/IPL/EMS）+ About + Contact + 全套 SEO 技术底座 + 询盘表单。

**Phase 2 — 扩展**
单品详情页铺开 + OEM/经销页 + 认证页 + 博客上线首批 5 篇。

**Phase 3 — 增长**
博客持续更新（每周 1–2 篇）+ 多语言 + 案例/客户见证 + 数据追踪（GA4 + Search Console）。

---

## 十、📋 复制给 Claude Code 的启动指令

> 把下面整段直接发给 Claude Code 作为项目初始指令（可连同本文件一起给它）：

```
我要搭建一个面向欧美市场的 B2B 医美设备外贸企业站，销售 Diode Laser（激光脱毛）、IPL/SHR、EMS 身体塑形等设备。
核心目标：SEO 自然流量 → 收集高意向询盘 → 促成海外经销/诊所采购。请严格按随附的方案文件执行。

技术要求：
- 用 Next.js（App Router）+ TypeScript + Tailwind CSS。
- 所有产品页、品类页用 SSG/SSR，确保正文和参数表在 HTML 源码中可见（SEO 关键）。
- 用 next/image + WebP，优化 Core Web Vitals，移动端优先。
- 每页独立 title/meta description；加 JSON-LD（Organization / Product / FAQPage / BreadcrumbList）；自动生成 sitemap.xml 和 robots.txt。
- 预留 i18n 结构（先做英文，hreflang 备用）。
- 询盘表单通过 API route 提交并发邮件通知（先用可替换的占位实现，如 Resend/Formspree）。

请先做 Phase 1（MVP）：
1. 搭建项目脚手架和全局布局（Header 带导航 + WhatsApp 浮标 + 顶部 "Request a Quote" CTA；Footer 带认证 logo + 联系方式）。
2. 首页：按方案的模块顺序实现（Hero + 信任条 + 三大品类卡 + 为什么选我们 + before/after + 应用场景 + 出口/展会 + 询盘表单）。
3. 三个品类页（diode-laser-hair-removal / ipl-shr-machine / ems-body-sculpting），用统一模板：H1 含目标关键词 + 原理 + 卖点 + 参数对比表 + 应用 + 认证 + FAQ(带Schema) + 内嵌询盘表单。
4. About 页 + Contact 页（含短表单）。
5. 全站 SEO 底座（meta、schema、sitemap、robots、语义化 HTML、面包屑、alt 文本）。

设计风格：干净、医疗级、专业可信；白/浅灰底 + 单一主色（深蓝或青绿）；无衬线字体；大量留白；参数表清晰。
先用占位文案和占位图把结构和 SEO 框架搭出来，标注清楚哪些地方需要我替换真实素材（产品图、参数、认证、before/after、公司信息）。
完成 Phase 1 后停下来让我确认，再做 Phase 2（单品详情页 + OEM/经销页 + 认证页 + 博客）。

目标关键词（分配到对应页面，自然融入 H1/正文/meta，不要堆砌）：
diode laser hair removal machine manufacturer/supplier/for sale/wholesale、808nm diode laser machine、755 808 1064 diode laser、IPL SHR machine supplier、EMS body sculpting machine wholesale、HIFEM body contouring machine、aesthetic laser machine manufacturer、OEM laser hair removal machine。
```

---

## 十一、国内出海标杆对标（ADSS / PZLASER / SANHE / 上海阿波罗）

对标国内头部出海同行后，提炼出以下可直接借鉴的打法。这几家高度一致，等于验证了"什么有效"。

> ⚠️ 注意：做激光的 ADSS 正确域名是 **adss.com.cn**（www.adss.com 是同名的阿联酋外汇券商，别抓错参考对象）。

**1. 一级导航按「解决方案 / 适应症」分，机型作二级。**
PZLASER 的一级导航是 Hair / Fat & Muscle / Skin / Intimate / All-Inclusive——诊所买家是按"我想开什么项目"找的，不是按机型找。建议采用：
```
一级（Solutions，按适应症）：Hair Removal / Body Contouring (Fat & Muscle) / Skin / Intimate
二级（每个方案下列相关机型）：如 Hair Removal → Diode Laser / IPL-SHR
```
产品筒仓（每机型独立页 + 独立参数表）依然保留，只是入口从"解决方案"进，更贴近买家心智，也更利于按适应症长尾词做 SEO。

**2. 首页硬实力数字条（必做）。**
参考 PZLASER：`20 Years` / `79 Patents` / `60 Certifications` / `100,000 Units Sold` / `200+ Countries`；ADSS：`Exported to 160+ Countries` / `160,000㎡ Facility` / `In-house Power Supply & Control System`。用你自己的真实数字替换，放首页显著位置。

**3. 发展历程时间线，重点标认证里程碑。**
一年一年列出成立、拿下 FDA / CE / ISO13485 / **MDR** 的节点。**MDR（欧盟医疗器械法规）是现在进欧盟的硬门槛，务必单独强调**。时间线既显longevity又强化合规信任。

**4. 询盘表单带「I am a…」身份下拉。**
选项：`Distributor / Doctor / Esthetician / Salon or Spa Owner / Clinic Owner / Other`。一个字段同时解决"经销商 vs 诊所"两类客户区分，还帮销售预判来单质量。字段建议：Name / Email / Phone-WhatsApp-WeChat / I am a… / How can we help。

**5. 多常驻联系入口。**
在线客服（如 Tawk.to）+ WhatsApp 浮标 + 表单 + 邮箱，全部常驻可见。海外买家分区域偏好不同渠道。

**6. 「如何挑选/辨别供应商」教育型内容（SEO + 信任双赢）。**
ADSS 有 Shopping Guide 教买家验厂验证书，SANHE 有 Buyer's Guide。这类内容截住"调研阶段"买家，且天然带你的卖点。博客选题加入：
- "How to Verify an Aesthetic Device Manufacturer Before You Buy"
- "OEM vs ODM Laser Machines: What Distributors Should Know"

**7. 展会 / Events 页要显眼。**
列出 Cosmoprof Bologna、Dubai Derma、Beauty Istanbul、ASLMS（美国）等参展信息（含展位号）。海外买家常在展会见过后上网复查，展会露出是强背书。

**8. OEM/ODM 贴牌能力前置。**
外壳定制、LOGO、私牌、起订量、独家代理政策——很多海外买家是想做自有品牌的经销商，这块要在首页和 OEM 页讲清楚。

**9. 客户见证要具体、可信。**
不用泛泛好评，用带细节的：具体到机型表现、对比体验、服务响应速度（参考 SANHE 的真实测评式见证）。

**10. 头部爆款做独立微站（进阶，Phase 3）。**
PZLASER 给 EOSICE、CoolSlimming 等爆款各建独立域名做 SEO。你可在主力型号跑出来后，给 1–2 个爆款单独建站放大流量。

> **给 Claude Code 的补充指令**：把首页导航改为"Solutions 优先（按适应症）+ 机型二级"；首页加"硬实力数字条"和"认证里程碑时间线"两个区块；询盘表单加"I am a…"身份下拉；预留 Events/展会页与"供应商选购指南"博客分类；常驻 WhatsApp + 在线客服入口。

---

### 备注
- 本方案基于对国际同行 + 国内头部出海同行（ADSS / PZLASER / SANHE / 上海阿波罗）网站结构与 B2B 外贸 SEO 最佳实践的调研整理，可直接执行。
- Diode Laser 是你的核心品类，建议内容和内链权重优先给它。
- 认证方面，进欧盟务必确认 **MDR** 状态并在站上突出展示。
- 上线后务必接入 Google Search Console + GA4 观察哪些词带来询盘，再迭代博客选题。
