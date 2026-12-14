---
name: jd-price-scraping-skill
description: 京东商品价格抓取。抓京东详情页价格、做价格监控/降价提醒、影刀RPA抓京东价、抓到的价格为0或明显不对（抓到优惠金额/原价/拼数）、判断商品下架/售完时使用。Use when scraping JD.com product prices, building price monitors, or debugging wrong/zero JD prices.
---

# 京东价格抓取（jd-price-scraping-skill）

2026-12-14 在影刀 RPA + 京东详情页上实测总结。核心一句话：**像人看页面一样抓价——价格是标题下方字号最大、红色的金额；没下架却抓到 0，立刻停。**

## 先决条件

- **必须登录。** 京东未登录不显示价格，页面只有“登录查看价格”，抓到的全是 0。在实际抓取用的那个浏览器里登录（影刀自带浏览器和 Chrome 会话不互通，在哪个浏览器抓就在哪个登录），登录态会保留。
- 抓之前先人工打开页面看一眼：大红字价格是多少、下架还是售完。机器人看到的必须和人看到的一致，抓完逐项对账。

## 价格长什么样（判断规则）

1. **先看下架**：标题下方明确写「商品已下架 / 商品已下柜 / 该商品已下架」→ 标记已下架，**不抓价格**，页面下方推荐商品的价格也不能抓。
2. **没下架，价格 = 标题下方第一个大红字 ¥ 金额**，旁边常标「国补领后价 / 补贴领后价 / 首单到手价 / 查看到手价」。这就是要抓的到手价。
3. **不能抓的数字**（页面上到处都是，抓错全是它们）：
   - 划线原价（小字、灰色、删除线，如 ¥4999、¥1144.62）
   - 「领后减¥X / 首购礼金可减X元」的优惠金额（如 500、154.52）——最常见的误抓
   - 「最高返X京豆」「企业会员6000元补贴」「累计评价X万+」
   - 推荐商品、首页优惠的价格
4. **「此商品暂时售完」≠ 下架**：价格照样显示、照样记录，状态记已缺货。下架判断只能认「商品已下架」这类明确文案，不能用页面出现「无货」就判定——在售页面里也有“无货”字样，会误标。

## 为什么常规抓法会失败

- 旧选择器 `.itemInfo-wrap .summary-price-wrap .dd .p-price` 等在京东新版页面已不命中，只能当第一优先级试，不能只靠它。
- **¥ 和数字是拆开的两个元素**：带 ¥ 的父元素字号小（继承正文），纯数字元素字号大但没有 ¥。所以“文本正好是 ¥金额”的匹配落空，“带¥的短文本+大字号”也落空。
- ¥ 有全角 `￥` 和半角 `¥` 两种，京东页面两种都出现，正则必须写 `[¥￥]`。
- 全文正则扫第一个数字必错（优惠金额、评价数在前面）；把多个价格元素文本拼起来会拼出天文数字。
- 抓取前滚动过页面，价格元素的 `getBoundingClientRect().top` 会变负，位置过滤会把它排除；抓之前先 `window.scrollTo(0,0)`。

## 可靠抓法（已验证的 JS）

在商品页执行，返回 JSON `{price, stock, dbg}`。逻辑：首页跳转保护 → 下架判断 → 旧选择器试抓 → 兜底找「页面上部、大字号、短文本含¥金额」或「大字号(≥20)红色纯数字」元素，取字号最大、位置最靠上者。优惠金额/原价字号小，天然排除；纯数字靠红色+大字号锁定大红字价格。

```javascript
() => { window.scrollTo(0,0); const t=document.body.innerText||''; const idx=t.search(/[¥￥]/); const dbg=(document.title+' | '+(idx>=0?t.slice(Math.max(0,idx-60),idx+120):t.slice(0,200))).replace(/\s+/g,' '); if(document.title.indexOf('京东(JD.COM)')===0) return JSON.stringify({price:0, stock:'链接失效', dbg:dbg}); if(/商品已下架|商品已下柜|该商品已下架/.test(t)) return JSON.stringify({price:0, stock:'已下架', dbg:dbg}); let price=0; const sels=['.itemInfo-wrap .summary-price-wrap .dd .p-price','.summary-price-wrap .p-price','.summary-price .p-price']; for(const sel of sels){ const e=document.querySelector(sel); if(e){ const m=(e.innerText||'').replace(/,/g,'').match(/([0-9]+(?:\.[0-9]{1,2})?)/); if(m){ price=parseFloat(m[1]); if(price>0) break; } } } if(!(price>0)){ let best=null; const els=document.querySelectorAll('div,span,strong,p'); for(const e of els){ const txt=(e.innerText||'').trim().replace(/\s+/g,' '); if(txt.length>30) continue; let m=txt.match(/[¥￥]\s*([0-9,]+(?:\.[0-9]{1,2})?)/); const pure=txt.match(/^([0-9,]+(?:\.[0-9]{1,2})?)$/); if(!m&&!pure) continue; const r=e.getBoundingClientRect(); if(r.top<-50||r.top>1200||r.width<20||r.height<10) continue; const cs=getComputedStyle(e); const fs=parseFloat(cs.fontSize)||0; if(m){ if(fs<18) continue; } else { if(fs<20) continue; const rgb=(cs.color||'').match(/\d+/g); if(!rgb||+rgb[0]<150||+rgb[0]<+rgb[1]+50) continue; m=pure; } if((cs.textDecorationLine||'').indexOf('line-through')>=0) continue; const cand={price:parseFloat(m[1].replace(/,/g,'')), fs:fs, top:r.top}; if(!best||cand.fs>best.fs||(cand.fs===best.fs&&cand.top<best.top)) best=cand; } if(best) price=best.price; } let stock='未知'; if(/暂时售完|已售完|暂时无货/.test(t)) stock='缺货'; else if(/加入购物车|立即购买/.test(t)) stock='有货'; return JSON.stringify({price:price, stock:stock, dbg:dbg}); }
```

影刀里用「执行 JavaScript」指令调用，code 必须包装成 `() => {...}` 箭头函数。其他工具（Playwright、浏览器控制台）去掉最外层箭头函数即可。

## 硬规则（防错、防风控）

1. **没下架价格肯定不为 0。** 第一个商品抓到 0 就立刻停整个流程，不继续刷后面的，更不能拿 0 判断“已降价”。0 说明抓法错了，先排查再跑。
2. **链接失效会跳京东首页**（标题变成「京东(JD.COM)-正品低价…」），首页能抓到“5元优惠”这类假价格。检测到首页标题就按链接失效停，不要把首页数字当商品价。搜索结果里的旧链接经常失效，优先用自营 `100...` 开头的 SKU。
3. **拟人节奏防 403**：打开页面随机等 5–10 秒、滚动浏览、停留 2 秒再抓；商品之间随机间隔 20–60 秒；只跑一轮不重试、不并发、不批量调价格接口（`p.3.cn/prices/mgets` 未登录返回空且更易风控）。连续多轮探查会触发 403，价格元素全空。
4. **为 0 时打印页面片段排查**：日志输出 `document.title` + 第一个 ¥ 附近 180 字文本（上面 JS 的 `dbg` 字段）。片段能直接区分：没登录（登录查看价格）、跳首页、已下架、还是价格在文本里但元素没命中——不用猜。
5. **状态优先级**：已下架 > 抓取失败(0价停) > 已缺货(售完但记价) > 已降价(价<目标价) > 正常。
6. **换商品验证通用性**：修好后先拿一个清单外的新商品单测（如京东京造充电宝 ¥89.7 首单到手价），对了再跑全量。清单里的商品名要和链接实际商品核对，搜索摘要会张冠李戴。

## 目标价与降价判断（2026-12-14 用户定，已实测）

- **目标价 = 上一次抓到的价格**，不要自己编示例目标价。清单第一次跑可以先填估价，跑完立刻换成实抓价。
- **当前价严格低于目标价才标「已降价」**（`<`，不是 `≤`）：价格没变不算降价，否则每轮都误报。
- **每跑完一轮，清单目标价自动更新为本轮价格**，这样下一轮推送日报里的目标价就是上一次价格，降价判断永远是跟上一次比。
- **已下架的商品保留原目标价**，不更新（没抓到价）；暂时售完但有价格的，照常记录并更新目标价。
- 已验证（2026-12-14 随机换 5 个跑一轮）：华为 GT6 Pro 1495.15、乐高繁花 273.8（已缺货）、海尔冰箱 501Pro 4478.65 跑完后清单目标价已自动变成这三个数；科沃斯扫地机器人、乐高宝马摩托已下架，目标价保留原值。

## 实测样本（2026-12-14，用户截图确认）

| 商品 | 页面状态 | 正确价格 | 常见误抓 |
|---|---|---|---|
| 漫步者W820NB耳机 | 暂时售完 | 372.00 | 18 |
| 华为Mate 80 | 国补领后价 | 3799 | 500（领后减）、拼数 |
| 小米手环10 NFC | 商品已下架 | 无 | 推荐价 |
| 达尔优DK100键盘 | 商品已下架 | 无 | 67.5（推荐价） |
| 飞利浦牙刷HX9912 | 补贴领后价 | 875.64 | 154.52（优惠金额） |
| 京东京造充电宝 | 首单到手价 | 89.7 | 129（日常价）、35（补贴） |
| 奥克斯电推子 | 补贴领后价 | 65.9 | 77.53（原价） |
