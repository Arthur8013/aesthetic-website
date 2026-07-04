# Claude Code 启动包 · 医美设备外贸网站

> 配合《医美设备外贸网站_ClaudeCode执行方案.md》使用。
> 那份是**规格书**，这份是**操作说明 + 可复制的启动指令**。

---

## 一、怎么用（3 步）

1. 新建一个空文件夹（如 `aesthetic-website`），把**这两个 md 文件都放进去**。
2. 在该文件夹里打开 **Claude Code**（终端 `cd` 到该目录后运行 `claude`，或用桌面版打开此文件夹）。
3. 先做一次「第二步」把你的真实信息填好，然后复制「第三步 · Phase 1 启动指令」整段发给 Claude Code，回车即可。

> 素材没齐也能开工：Claude Code 会用占位文案 + 占位图先把结构和 SEO 框架搭出来，标注好哪里要替换，你后续补真实内容即可。

---

## 二、填你的真实信息（强烈建议先填，直接决定站点可信度）

把下面这段填好，**连同 Phase 1 指令一起**发给 Claude Code。不确定的留空，Claude Code 会用占位符并标注。

```
【公司信息】
- 品牌/公司英文名：______
- 成立年份：______（例：2008）
- 出口国家数：______（例：120+）
- 工厂面积/员工数/研发人数：______（可选，例：50,000㎡ / 300员工 / 40研发）
- 专利数 / 资质数：______（可选）
- 认证（有的打√）：FDA [ ]  CE [ ]  ISO13485 [ ]  MDR [ ]  RoHS [ ]  其他：______
- 参展经历：______（可选，例：Cosmoprof Bologna、Dubai Derma）

【主推机型】（至少填 3 个核心：Diode / IPL / EMS 各一）
1. 机型名：______ | 一句卖点：______ | 关键参数：______（波长/功率/光斑/冷却等）
2. 机型名：______ | 一句卖点：______ | 关键参数：______
3. 机型名：______ | 一句卖点：______ | 关键参数：______

【联系方式】
- WhatsApp：______  | Email：______  | 地址：______
- 询盘要发到的邮箱：______
```

---

## 三、Phase 1 启动指令（复制这整段发给 Claude Code）

```
你是资深全栈 + SEO 工程师。请阅读本目录下的《医美设备外贸网站_ClaudeCode执行方案.md》，严格按它执行。这是一个面向欧美市场的 B2B 医美设备外贸企业站（Diode Laser / IPL / EMS 等），核心目标：SEO 自然流量 → 高意向询盘 → 促成海外经销/诊所采购。网站语言为英文。

我的公司信息如下（未填的用占位符并在页面注释里标注 TODO）：
【把上面第二步填好的信息粘贴到这里】

技术要求：
- Next.js（App Router）+ TypeScript + Tailwind CSS。
- 产品页/品类页用 SSG/SSR，正文和参数表必须出现在 HTML 源码里（SEO 关键，禁止纯客户端渲染关键内容）。
- next/image + WebP，优化 Core Web Vitals，移动端优先。
- 每页独立 title / meta description；加 JSON-LD（Organization / Product / FAQPage / BreadcrumbList）；自动生成 sitemap.xml 与 robots.txt；全站面包屑 + 语义化 HTML + 图片 alt。
- 预留 i18n 结构（先英文，hreflang 备用）。
- 询盘表单用 API route 提交并发邮件到我的邮箱（先用可替换的占位实现，如 Resend 或 Formspree，写清楚我要在哪里填 key）。

信息架构（重要，按方案第十一节）：
- 一级导航按「解决方案/适应症」：Hair Removal / Body Contouring (Fat & Muscle) / Skin / Intimate；每个方案下二级列相关机型。
- 每个机型仍是独立页 + 独立参数表（筒仓结构）。

Phase 1 请交付：
1. 项目脚手架 + 全局布局：Header（解决方案优先导航 + 顶部 "Request a Quote" CTA）、右下角常驻 WhatsApp 浮标、Footer（认证 logo 条 + 联系方式）。
2. 首页，模块顺序：Hero（价值主张 + 主/副 CTA）→ 硬实力数字条（年数/国家/认证/台数）→ 三大解决方案卡 → 为什么选我们 → 认证里程碑时间线（标 FDA/CE/ISO13485/MDR）→ before/after → 应用场景 → 出口地图/展会 → 内嵌询盘表单。
3. 三个核心品类页（diode-laser-hair-removal / ipl-shr-machine / ems-body-sculpting），统一模板：H1 含目标关键词 + 原理 + 卖点 + 参数对比表 + 应用部位 + 认证 + FAQ（带 FAQ Schema）+ 本页内嵌询盘表单。
4. About 页（公司故事/工厂/实力/时间线）+ Contact 页。
5. 询盘表单含「I am a…」身份下拉：Distributor / Doctor / Esthetician / Salon or Spa Owner / Clinic Owner / Other；字段：Name / Email / Phone-WhatsApp / Country / I am a… / Message。
6. 全站 SEO 底座（meta、schema、sitemap、robots、面包屑、alt）。

目标关键词（自然融入 H1/正文/meta，不要堆砌）：
diode laser hair removal machine manufacturer/supplier/for sale/wholesale、808nm diode laser machine、755 808 1064 diode laser、IPL SHR machine supplier、EMS body sculpting machine wholesale、HIFEM body contouring machine、aesthetic laser machine manufacturer、OEM laser hair removal machine。

设计风格：干净、医疗级、专业可信；白/浅灰底 + 单一主色（深蓝或青绿）；无衬线字体（如 Inter）；大量留白；参数表清晰易读。

执行方式：先跑通本地开发环境，把上述页面用占位文案/占位图搭出来，清楚标注每处需要我替换的真实素材（产品图、参数、认证、before/after、公司信息）。完成后给我本地预览方式和一份"待替换素材清单"，然后停下来等我确认，再进入 Phase 2。
```

---

## 四、Phase 1 完成、确认无误后 → Phase 2 指令

```
Phase 1 确认通过。进入 Phase 2：
1. 铺开单品详情页（每个型号一页）：产品图 + 规格参数表 + 卖点 + OEM 定制说明 + 认证/质保/交期 + CTA（Get a Quote / Request Sample / Download Catalog）+ Product Schema。先做我主推的 3 个型号，模板要可复用。
2. OEM/ODM 与经销页（/oem-odm）：贴牌流程、可定制项、起订量、独家代理政策、供货物流、经销商支持。
3. 认证与合规页（/certifications）：FDA/CE/ISO13485/MDR/RoHS 展示 + 质检流程（如老化测试、可追溯序列号）。
4. 博客上线首批 5 篇（含 CTA + 相关产品内链），选题：
   - How to Choose a Diode Laser Hair Removal Machine (Buyer's Guide)
   - 755 vs 808 vs 1064nm: Which Wavelength for Which Skin Type
   - Diode Laser vs IPL for Hair Removal
   - How EMS Body Sculpting Works: HIFEM Explained
   - How to Verify an Aesthetic Device Manufacturer Before You Buy
每篇正文用占位可替换文案，但结构、标题、meta、schema、内链要做全。做完停下来等我确认。
```

---

## 五、Phase 2 完成后 → Phase 3（增长）指令

```
进入 Phase 3：
1. 接入 GA4 + Google Search Console（给我需要填的测量ID/验证方式）。
2. 增加案例/客户见证板块（具体、可信的测评式见证，非泛泛好评）。
3. Events/展会页（含展位号）。
4. 多语言：在英文基础上加西班牙语/法语/德语的 i18n 骨架 + hreflang（内容先占位）。
5. 给我一份持续更新博客的选题日历（每周 1–2 篇）。
```

---

## 六、常用微调指令（按需单独发）

- "把主色从深蓝换成青绿，整体再干净一点，参考医疗品牌调性。"
- "首页数字条改成这几个真实数字：____。"
- "给 diode 品类页的参数对比表加上这几个型号：____。"
- "询盘表单提交后加一个 Thank-you 页，并触发邮件通知到 ____。"
- "帮我把所有占位图替换成我放在 /public/images 里的这些真实图。"
- "跑一次 Lighthouse，把移动端性能/SEO 分数拉到 90+，并列出还需我做的事。"

---

## 七、上线相关（Phase 1 跑通后即可考虑）

- **部署**：让 Claude Code 帮你部署到 Vercel（Next.js 原生支持，免费档够起步）。指令："帮我把这个项目部署到 Vercel，并说明我需要在 Vercel 后台做哪些设置。"
- **域名**：想好品牌域名（.com 优先），在 Vercel 绑定。
- **上线后必做**：提交 sitemap 到 Google Search Console；接 GA4 看哪些关键词/页面带来询盘，再迭代内容。

---

### 一句话提醒
Diode Laser 是你的主力，内容和内链权重优先给它；进欧盟务必确认 **MDR** 并在站上突出展示；询盘邮箱一定要在上线前测试能真正收到。
