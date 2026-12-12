# trending-in-one

> 本仓库基于上游项目 [huqi-pr/trending-in-one](https://github.com/huqi-pr/trending-in-one)
> 及其持续更新分支整理，补全了历史归档数据；内容由 GitHub Actions 自动抓取、归档并维护。

[![ci](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml/badge.svg)](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/izukuuuu/trending-in-one)](https://github.com/nateafish/trending-in-one/blob/main/LICENSE)

今日头条热搜、知乎热搜榜、知乎热门话题、微博热搜榜；记录从 2020-11-29
日开始的热搜。每小时抓取一次数据，按天[归档](./archives)。知乎视频热榜已下线（2025-05
起停更），不再抓取，仅保留历史数据。

<!-- BEGIN ZHIHUCOOKIE -->

**知乎热榜 Cookie**：✅ 有效 ｜ 最近刷新：2026-08-07 13:14 ｜ 最近检测：2026-12-12 19:09:33

<!-- END ZHIHUCOOKIE -->

## 相关项目

- [知乎热门视频](https://github.com/justjavac/zhihu-trending-hot-video)
- [知乎热搜榜](https://github.com/justjavac/zhihu-trending-top-search)
- [知乎热门话题](https://github.com/justjavac/zhihu-trending-hot-questions)
- [微博热搜榜](https://github.com/justjavac/weibo-trending-hot-search)

## 知乎 Cookie 维护

知乎热榜接口自 2025-05 起要求登录态，抓取依赖有效的 `z_c0` 会话 cookie。cookie 保存在 GitHub Actions Secret
`ZHIHU_COOKIE` 中（不写入代码库）。本仓库每小时抓取时都会自动检测 cookie 有效性，并在此 README 顶部显示状态：

- `✅ 有效` —— 热榜数据正常抓取；
- `❌ 已失效` —— 需要重新扫码获取新 cookie。

**刷新步骤**（每次 cookie 失效时执行一次）：

```bash
# 1. 扫码登录并验证新 cookie
deno run -A scripts/refresh-zhihu-cookie.ts

# 2. 把新 cookie 更新到仓库 Secret
gh secret set ZHIHU_COOKIE -R nateafish/trending-in-one \
  --body "$(cat /tmp/zhihu_new_cookie.txt)"

# 3. 手动触发一次抓取，验证 README 顶部状态变为 ✅
gh workflow run "zhihu-questions update" -R nateafish/trending-in-one
```

首次使用需安装 playwright 浏览器：`npx playwright install chromium`。

## 今日头条热搜

<!-- BEGIN TOUTIAO -->
<!-- 最后更新时间 Sat Dec 12 2026 14:05:21 GMT+0800 (China Standard Time) -->

1. [中国航展秒变演唱会现场](https://so.toutiao.com/search?keyword=中国航展秒变演唱会现场)
1. [航展现场特战队员右手碰拳左手捂枪口](https://so.toutiao.com/search?keyword=航展现场特战队员右手碰拳左手捂枪口)
1. [明年经济怎么干？把握重点是关键](https://so.toutiao.com/search?keyword=明年经济怎么干？把握重点是关键)
1. [故宫工作人员用长杆清理屋檐冰锥](https://so.toutiao.com/search?keyword=故宫工作人员用长杆清理屋檐冰锥)
1. [直击多地降雪](https://so.toutiao.com/search?keyword=直击多地降雪)
1. [冬天洗澡3件事叠加或诱发心血管急症](https://so.toutiao.com/search?keyword=冬天洗澡3件事叠加或诱发心血管急症)
1. [绿军力克马刺NBA杯首夺冠](https://so.toutiao.com/search?keyword=绿军力克马刺NBA杯首夺冠)
1. [本轮最大降雪量预计在河南](https://so.toutiao.com/search?keyword=本轮最大降雪量预计在河南)
1. [以称除以军外没人能解除哈马斯武装](https://so.toutiao.com/search?keyword=以称除以军外没人能解除哈马斯武装)
1. [华为昇腾2026年发货量突破百万](https://so.toutiao.com/search?keyword=华为昇腾2026年发货量突破百万)
1. [人血白蛋白能增强免疫力？假的](https://so.toutiao.com/search?keyword=人血白蛋白能增强免疫力？假的)
1. [湖北最大积雪深度可达25厘米以上](https://so.toutiao.com/search?keyword=湖北最大积雪深度可达25厘米以上)
1. [幼儿园要招2岁娃了](https://so.toutiao.com/search?keyword=幼儿园要招2岁娃了)
1. [2026年度个人养老金缴存月底截止](https://so.toutiao.com/search?keyword=2026年度个人养老金缴存月底截止)
1. [河南驻马店下起鹅毛大雪](https://so.toutiao.com/search?keyword=河南驻马店下起鹅毛大雪)
1. [农村白事办席提前5天报备引质疑](https://so.toutiao.com/search?keyword=农村白事办席提前5天报备引质疑)
1. [特朗普谈死刑执行：子弹极其管用](https://so.toutiao.com/search?keyword=特朗普谈死刑执行：子弹极其管用)
1. [中央气象台发布暴雪蓝色预警](https://so.toutiao.com/search?keyword=中央气象台发布暴雪蓝色预警)
1. [秦慧珠：卢秀燕未必能赢韩国瑜侯友宜](https://so.toutiao.com/search?keyword=秦慧珠：卢秀燕未必能赢韩国瑜侯友宜)
1. [湖北原省长王晓东被双开](https://so.toutiao.com/search?keyword=湖北原省长王晓东被双开)
1. [国家医保局：已追回医保基金312亿](https://so.toutiao.com/search?keyword=国家医保局：已追回医保基金312亿)
1. [歼16女飞行员回应被称90后女战神](https://so.toutiao.com/search?keyword=歼16女飞行员回应被称90后女战神)
1. [梅婷与冯远征宋佳等人合影](https://so.toutiao.com/search?keyword=梅婷与冯远征宋佳等人合影)
1. [女子回收2斤废鹅毛自制羽绒服](https://so.toutiao.com/search?keyword=女子回收2斤废鹅毛自制羽绒服)
1. [辅助生殖进医保一年多生30万个娃](https://so.toutiao.com/search?keyword=辅助生殖进医保一年多生30万个娃)
1. [学子拍下中国空间站掠过钱学森雕像](https://so.toutiao.com/search?keyword=学子拍下中国空间站掠过钱学森雕像)
1. [华为手机单周市场份额超苹果5.3个点](https://so.toutiao.com/search?keyword=华为手机单周市场份额超苹果5.3个点)
1. [国家医保局：坚决杜绝大病保险赤字](https://so.toutiao.com/search?keyword=国家医保局：坚决杜绝大病保险赤字)
1. [梅德韦杰夫批评日本踏上军事化道路](https://so.toutiao.com/search?keyword=梅德韦杰夫批评日本踏上军事化道路)
1. [睡眠是健康的头等大事](https://so.toutiao.com/search?keyword=睡眠是健康的头等大事)
1. [华为徐直军：AIDC将迎来全面发展](https://so.toutiao.com/search?keyword=华为徐直军：AIDC将迎来全面发展)
1. [华为MateX8镜头下的珠海航展高光](https://so.toutiao.com/search?keyword=华为MateX8镜头下的珠海航展高光)
1. [湖北多地下雪](https://so.toutiao.com/search?keyword=湖北多地下雪)
1. [全国大学英语四六级笔试开考](https://so.toutiao.com/search?keyword=全国大学英语四六级笔试开考)
1. [当年看航展的男孩28年后驾驶战机归乡](https://so.toutiao.com/search?keyword=当年看航展的男孩28年后驾驶战机归乡)
1. [1.5亿个养老金账户为什么大多躺平了](https://so.toutiao.com/search?keyword=1.5亿个养老金账户为什么大多躺平了)
1. [河南巩义多条路段因雨雪冰冻断行](https://so.toutiao.com/search?keyword=河南巩义多条路段因雨雪冰冻断行)
1. [张萌回应孟子义身体状况](https://so.toutiao.com/search?keyword=张萌回应孟子义身体状况)
1. [明天是南京大屠杀死难者国家公祭日](https://so.toutiao.com/search?keyword=明天是南京大屠杀死难者国家公祭日)
1. [WTT总决赛国乒新增5胜1负](https://so.toutiao.com/search?keyword=WTT总决赛国乒新增5胜1负)
1. [8条军犬光荣退役寻找领养人](https://so.toutiao.com/search?keyword=8条军犬光荣退役寻找领养人)
1. [歼16扶摇直上涡流映出七彩祥云](https://so.toutiao.com/search?keyword=歼16扶摇直上涡流映出七彩祥云)
1. [张水华丹霞山马拉松获半马亚军](https://so.toutiao.com/search?keyword=张水华丹霞山马拉松获半马亚军)
1. [暴雪后机器人扫雪表现如何](https://so.toutiao.com/search?keyword=暴雪后机器人扫雪表现如何)
1. [一场选举过后德国为何欢呼与悲伤并存](https://so.toutiao.com/search?keyword=一场选举过后德国为何欢呼与悲伤并存)
1. [雪天路滑学企鹅步防摔](https://so.toutiao.com/search?keyword=雪天路滑学企鹅步防摔)
1. [金价跌到3700美元能抄底了吗](https://so.toutiao.com/search?keyword=金价跌到3700美元能抄底了吗)
1. [早期投资人已经后悔投资Anthropic](https://so.toutiao.com/search?keyword=早期投资人已经后悔投资Anthropic)
1. [平顶山致信全体市民应对雨雪天气](https://so.toutiao.com/search?keyword=平顶山致信全体市民应对雨雪天气)
1. [一席杀猪饭一寨团圆情](https://so.toutiao.com/search?keyword=一席杀猪饭一寨团圆情)

<!-- END TOUTIAO -->

历史归档 [./archives/toutiao-search](./archives/toutiao-search)

## 知乎热搜榜

<!-- BEGIN ZHIHUSEARCH -->
<!-- 最后更新时间 Sat Dec 12 2026 11:18:32 GMT+0800 (China Standard Time) -->

1. [OpenAI发布GPT-6.3 Astra](https://www.zhihu.com/search?q=OpenAI%E5%8F%91%E5%B8%83GPT-6.3%20Astra)
1. [波司登旗舰店撤掉谷爱凌封面](https://www.zhihu.com/search?q=%E6%B3%A2%E5%8F%B8%E7%99%BB%E6%97%97%E8%88%B0%E5%BA%97%E6%92%A4%E6%8E%89%E8%B0%B7%E7%88%B1%E5%87%8C%E5%B0%81%E9%9D%A2)
1. [纽约游民杀害62岁华裔妇女](https://www.zhihu.com/search?q=%E7%BA%BD%E7%BA%A6%E6%B8%B8%E6%B0%91%E6%9D%80%E5%AE%B362%E5%B2%81%E5%8D%8E%E8%A3%94%E5%A6%87%E5%A5%B3)
1. [官方回应学生盛2碗米饭被批违纪](https://www.zhihu.com/search?q=%E5%AE%98%E6%96%B9%E5%9B%9E%E5%BA%94%E5%AD%A6%E7%94%9F%E7%9B%9B2%E7%A2%97%E7%B1%B3%E9%A5%AD%E8%A2%AB%E6%89%B9%E8%BF%9D%E7%BA%AA)
1. [英伟达芯片改售为租](https://www.zhihu.com/search?q=%E8%8B%B1%E4%BC%9F%E8%BE%BE%E8%8A%AF%E7%89%87%E6%94%B9%E5%94%AE%E4%B8%BA%E7%A7%9F)
1. [网友喊话茶百道下架苹果糖](https://www.zhihu.com/search?q=%E7%BD%91%E5%8F%8B%E5%96%8A%E8%AF%9D%E8%8C%B6%E7%99%BE%E9%81%93%E4%B8%8B%E6%9E%B6%E8%8B%B9%E6%9E%9C%E7%B3%96)
1. [26英语四级考试](https://www.zhihu.com/search?q=26%E8%8B%B1%E8%AF%AD%E5%9B%9B%E7%BA%A7%E8%80%83%E8%AF%95)
1. [腾讯音乐被曝流失6400万月活](https://www.zhihu.com/search?q=%E8%85%BE%E8%AE%AF%E9%9F%B3%E4%B9%90%E8%A2%AB%E6%9B%9D%E6%B5%81%E5%A4%B16400%E4%B8%87%E6%9C%88%E6%B4%BB)
1. [高校通报师生互扇巴掌](https://www.zhihu.com/search?q=%E9%AB%98%E6%A0%A1%E9%80%9A%E6%8A%A5%E5%B8%88%E7%94%9F%E4%BA%92%E6%89%87%E5%B7%B4%E6%8E%8C)
1. [曝OpenAI解散数学团队](https://www.zhihu.com/search?q=%E6%9B%9DOpenAI%E8%A7%A3%E6%95%A3%E6%95%B0%E5%AD%A6%E5%9B%A2%E9%98%9F)
1. [黄仁勋年薪被降至1美元](https://www.zhihu.com/search?q=%E9%BB%84%E4%BB%81%E5%8B%8B%E5%B9%B4%E8%96%AA%E8%A2%AB%E9%99%8D%E8%87%B31%E7%BE%8E%E5%85%83)
1. [中央决定明年继续提高养老金](https://www.zhihu.com/search?q=%E4%B8%AD%E5%A4%AE%E5%86%B3%E5%AE%9A%E6%98%8E%E5%B9%B4%E7%BB%A7%E7%BB%AD%E6%8F%90%E9%AB%98%E5%85%BB%E8%80%81%E9%87%91)

<!-- END ZHIHUSEARCH -->

历史归档 [./archives/zhihu-search](./archives/zhihu-search)

## 知乎热门话题

<!-- BEGIN ZHIHUQUESTIONS -->
<!-- 最后更新时间 Sat Dec 12 2026 19:09:33 GMT+0800 (China Standard Time) -->

1. [网友喊话茶百道下架苹果糖，称苹果糖工艺繁琐却不给员工加薪，你觉得这算不算品牌跟风营销翻车了？](https://www.zhihu.com/question/2114986194962609200)
1. [如何看待电影《狂徒末路》伪造公章、违规调用警力，公安部新闻传媒中心严正声明？](https://www.zhihu.com/question/2115084253331583200)
1. [如何看待华为今年营收有望首次突破万亿元，为何这几年华为发展如此迅速?](https://www.zhihu.com/question/2115033746873247200)
1. [蔚来交出史上最好看的季报反而遭遇股价暴跌，背后原因是什么？](https://www.zhihu.com/question/2112337823734961000)
1. [日本 25 岁自卫队员参加模拟被俘拷打私训后死亡，暴露出自卫队哪些监管漏洞？](https://www.zhihu.com/question/2114514849917056500)
1. [如何看待演员胡军儿子胡皓康选择不进娱乐圈，而是想当战斗机飞行员的梦想？](https://www.zhihu.com/question/2114728640000832800)
1. [珠海华发债务逾期后，信用债市场出现多年来最大规模抛售，投资者为何担忧风险蔓延？](https://www.zhihu.com/question/2114297231058794500)
1. [其实冷冻也可以杀菌为什么大家都在喝高温杀菌的水，很少有人喝冷冻杀菌的水？](https://www.zhihu.com/question/2086966898676315000)
1. [国家电网通报招考撞题，已报案并将重新组织电工类招考，如何看待此处理？若查实，涉事者将承担哪些法律责任？](https://www.zhihu.com/question/2115142214062041000)
1. [唐僧为什么是师父，肩不能扛，脚不能走，还不能教授徒弟什么?](https://www.zhihu.com/question/5352566830)
1. [国际油价跳水，单日跌超 7%，受哪些因素影响？哪些信息值得关注？](https://www.zhihu.com/question/2114861969903769300)
1. [各地街头苹果糖悄然走红，改良传统糖葫芦痛点且适合拍照出片，你觉得这种网红甜品能火多久？](https://www.zhihu.com/question/2113215075091858000)
1. [舟山马拉松选手「喷水哥」因不文明行为被禁赛两年，如何看待马拉松赛事中的跑者文明与体育精神？](https://www.zhihu.com/question/2113271043569874200)
1. [Anthropic宣布推迟训练下一代模型6周，为什么这时候选择给竞争对手追赶时间？](https://www.zhihu.com/question/2111655786501902600)
1. [如果我用一个月的时间从厦门出发徒步走到喀什，那我的身体素质是什么水平？](https://www.zhihu.com/question/12978613928)
1. [B站因电诈问题被约谈，被指反诈主体责任落实不力、涉诈风险持续外溢，什么情况？诈骗分子是如何实施诈骗的？](https://www.zhihu.com/question/2114786999534215400)
1. [凡人修仙传动漫204集观众满意吗？](https://www.zhihu.com/question/2108535127538131000)
1. [怎么看《西游记》金鱼精灵感大王吃童男童女，背后是观音授权的？](https://www.zhihu.com/question/1984993217171723300)
1. [最近为什么很多博主开始考古《还珠格格》和《情深深雨蒙蒙》了？](https://www.zhihu.com/question/2113298382139700500)
1. [数十名挑山工合力抬 1.5 吨变压器沿泰山陡峭石阶上山，这项作业有哪些难点？有更好的运输方式吗？](https://www.zhihu.com/question/2112185248595366700)
1. [为什么年轻人都挤破头皮去大厂当螺丝钉，而不是去中小企业全面锻炼自己的能力?](https://www.zhihu.com/question/2104662232210715000)
1. [英伟达复产 RTX3070Ti 显卡仅限中国大陆销售，该卡值得消费者入手吗？](https://www.zhihu.com/question/2114406861415903700)
1. [陕西一职校女生遭多人扇耳光踢打，警方通报 7 人被处以治安拘留，遭遇此类校园霸凌该如何维权？](https://www.zhihu.com/question/2114996944825275600)
1. [如何看待烟台科技学院“师生互扇巴掌”事件中，外聘女教师被解除劳务合同？教师维持课堂秩序的边界在哪里？](https://www.zhihu.com/question/2114343212479529200)
1. [ArtificialAnalysis 榜单中国大模型全部跌出前十，中美差距为何再度拉大？](https://www.zhihu.com/question/2113740144238923800)
1. [高速上遇到障碍物时，正确的处理方式是什么？我和岳父因此争执，应该怎么判断谁的做法更合理？](https://www.zhihu.com/question/2112215297834984000)
1. [2026WTT香港总决赛，孙颖莎4-1桥本帆乃香，晋级4强，如何评价本场比赛？](https://www.zhihu.com/question/2115095458083254500)
1. [如何看待AI开始全面向教育行业渗透，会产生哪些深远影响？](https://www.zhihu.com/question/2114809316142273000)
1. [中欧论坛讨论「中国冲击」双方各执一词，中欧贸易顺差该如何客观解读？](https://www.zhihu.com/question/2113577801207096000)
1. [如何评价 2026 年 12 月英语六级考试？你考得怎么样？](https://www.zhihu.com/question/2115098671079617800)
1. [纽约游民入室杀害62岁华裔妇女，为何纽约作为世界级城市，接连被曝出极为恶劣的针对华裔暴力事件？](https://www.zhihu.com/question/2114356895775584800)
1. [山东阳谷供暖延误超20天，十余万居民受影响，为何迟迟未能供暖？目前当地情况怎么样？](https://www.zhihu.com/question/2113970988941587700)
1. [男子离职时，手机突然被公司远程格式化，数据资料全部丢失，公司称员工应自行承担后果，这个说法站得住脚吗？](https://www.zhihu.com/question/2114726022436463400)
1. [中餐82项申遗里广东只有4项入选，粤菜在这波申遗里为什么掉队了？](https://www.zhihu.com/question/2112531006611780400)
1. [同一个医院同一个医生，挂他的专家号要300，普通号只要30。二者有什么区别？](https://www.zhihu.com/question/2110488010412265700)
1. [女子雨夜驾车在高速上逆行近 50 公里，车速飙至 136 km/h，最终获刑三年，如何从法律角度解读？](https://www.zhihu.com/question/2114745933741168000)
1. [Anthropic 内部模型 Model 7 能自主研发 AI，官方上调灾难性风险评估，这意味着什么？](https://www.zhihu.com/question/2114669405368076000)
1. [中央决定明年继续提高养老金，具体将如何施行？对农村居民养老将产生哪些影响？](https://www.zhihu.com/question/2114655610922914600)
1. [马斯克警告「数据中心债务危机已经来了」，折射出哪些信号？](https://www.zhihu.com/question/2114660127559251200)
1. [大厂新年礼盒被员工低价转卖，为什么公司和员工对「好福利」的理解不同？](https://www.zhihu.com/question/2114724748320172000)
1. [如何看待Anthropic首席执行官达里奥当选《时代》周刊2026年年度人物？](https://www.zhihu.com/question/2114469144280183600)
1. [梁杰财案 15 岁嫌犯所受指控降格为袭击未遂，依据是什么？怎样从法律角度解读？](https://www.zhihu.com/question/2114723168946612200)
1. [魏建军提示出海车企警惕海外「孤儿车」风险，这一提醒有哪些现实参考意义？](https://www.zhihu.com/question/2114174075044099000)
1. [梅赛德斯-奔驰与劳工达成协议，工人无酬每周多干 2.5 小时换德国工厂保留，该方案的落地难点在哪？](https://www.zhihu.com/question/2113375627562718000)
1. [如何评价谍战剧《疾风劲草》大结局？](https://www.zhihu.com/question/2114697048259876400)
1. [网友称家人服用靶向药后将尿液收集作农家肥，家中孩子长期食用施肥蔬菜，会影响食品安全吗？](https://www.zhihu.com/question/2114009969280540700)
1. [如何看待 Minimax 发布 M4 以来疯狂给重置卡的行为？](https://www.zhihu.com/question/2113255480915187000)
1. [如何看待LobsterAI的引擎从OpenClaw 换到“DSH”，网易要站队DeepSeek了吗？](https://www.zhihu.com/question/2114381379853211400)
1. [外卖大战最后的结果是不是京东出局？京东的战略转型失败了吗？](https://www.zhihu.com/question/2111297818770011000)
1. [看到很多人说职场苦「mean 人」和「厌蠢文化」久矣，真的吗？但为什么感觉这种人设在职场里还是很吃香？](https://www.zhihu.com/question/2113657747719975400)
1. [老版《三国演义》电视剧为什么那么好看？](https://www.zhihu.com/question/659627464)
1. [杜锋称外教只想完成赛季成绩，本土教练对梯队建设更有责任与情怀，这一说法合理吗？](https://www.zhihu.com/question/2113725322315285500)
1. [如何评价高市早苗被《福布斯》评为「全球最具影响力女性」榜首，却被日媒和日本网友群嘲？](https://www.zhihu.com/question/2114360448929764400)
1. [中央经济工作会议重申降息，并维持适当财政赤字，明年宏观经济政策有哪些看点？](https://www.zhihu.com/question/2114433001144838100)
1. [标榜「全网唯一真吃」的吃播博主邓炫疯，被线下粉丝拍到假吃铁证，你怎么看吃播行业屡禁不止的「假吃」乱象？](https://www.zhihu.com/question/2113569864786957300)
1. [为什么人们会对AI生成的文章产生厌恶感？](https://www.zhihu.com/question/2084297424378640400)
1. [女子证件照放置两个月后面部晕染变形，直呼「像女鬼一样」，从业人员分析是墨滴移位，这是啥原理？](https://www.zhihu.com/question/2110794693432943400)
1. [2026 年，你最喜欢的游戏角色是谁？为什么？](https://www.zhihu.com/question/2111863779160020500)
1. [如何看待《燕云十六声》成为继《原神》《星穹铁道》后，第三款斩获TGA年度「最佳移动游戏」的国产游戏？](https://www.zhihu.com/question/2114682906866095000)
1. [如今上班为何越来越心力交瘁？](https://www.zhihu.com/question/2098162950410450400)

<!-- END ZHIHUQUESTIONS -->

历史归档 [./archives/zhihu-questions](./archives/zhihu-questions)

## 知乎热门视频

> ⚠️ 知乎视频热榜已下线（2025-05 起停更），抓取已在 workflow 中停用；本节为历史数据。

<!-- BEGIN ZHIHUVIDEO -->
<!-- 最后更新时间 Tue May 06 2025 09:19:13 GMT+0800 (China Standard Time) -->

1. [赵心童夺得斯诺克世锦赛冠军，成为中国首位，也是亚洲首位斯诺克世锦赛冠军，如何评价他的比赛表现？](https://www.zhihu.com/question/1902560709012878096)
1. [2025 五一档票房 7.43 亿，不及去年同档期票房一半，这一现象原因是什么？](https://www.zhihu.com/question/1902835234510214480)
1. [南京明孝陵石兽遭涂鸦「到此一游」，景区称已进行修补保护，涉事游客可能出于什么心理？将受到哪些处罚？](https://www.zhihu.com/question/1902762657548821705)
1. [孩子幼儿园，早上起不来，是该强行拖起来，还是让她睡够了再去幼儿园？](https://www.zhihu.com/question/13172991603)
1. [阿诺德将在赛季结束后离开利物浦加盟皇家马德里，如何评价这一举措？](https://www.zhihu.com/question/1902785483890755051)
1. [如何看待阿维塔再回应网传「风阻系数造假」，称近期将根据国家专业机构实验室排期公开测试？](https://www.zhihu.com/question/1902316343816074282)
1. [SpaceX 星舰 S35 火箭在静态点火测试中发生爆炸，爆炸原因有哪些？](https://www.zhihu.com/question/1902415262592004400)
1. [我是行政，老板说不招保洁了，让我一个月打扫一次厕所和会议室，给我涨工资 500 元，我怎么回？](https://www.zhihu.com/question/1902315003505270826)
1. [五一假期结束了，如果真有「反方向的钟」，你最想把时间拨回到假期的哪一天？](https://www.zhihu.com/question/1902677957484443611)
1. [哪道菜一出现就知道是妈妈的「敷衍式做饭」？](https://www.zhihu.com/question/1899914369975957373)
1. [小米汽车将 SU7 新车定购页面中的「智驾」更名为「辅助驾驶」，这一调整是出于怎样的品牌定位考量？](https://www.zhihu.com/question/1902406018308211718)
1. [贵州游船侧翻致 10 死，当地称日常有执法检查，曾发天气预警，为何悲剧仍发生？暴露了哪些问题？](https://www.zhihu.com/question/1902679450086237352)
1. [DND 世界观下巨龙靠什么能活到成年?](https://www.zhihu.com/question/11292701270)
1. [孩子明明天天都在学习，可咋就不出成绩呢？](https://www.zhihu.com/question/1898247330764919030)
1. [你在热血传奇里面打到的最贵的东西是什么？](https://www.zhihu.com/question/33399354)
1. [学校为什么喜欢把食堂、宿舍等职能单位外包出去呢？](https://www.zhihu.com/question/1899419117401929649)
1. [历史上有哪些很冷的冷知识?](https://www.zhihu.com/question/1895916425392132635)
1. [日本的小学生上学、放学为什么不可以接送？](https://www.zhihu.com/question/5900994708)
1. [5 月是 2025 年牛市的起点吗？](https://www.zhihu.com/question/1898639747859079484)
1. [美国男子注射蛇毒 18 年血液产生抗体，蛇毒在血液中是怎么产生抗体的？他的抗体有哪些研究价值？](https://www.zhihu.com/question/1902414257561232264)
1. [巴菲特宣布年底退休，63 岁阿贝尔将接班，公司已囤积 3477 亿美元现金，哪些信息值得关注？](https://www.zhihu.com/question/1902313765539668566)
1. [湖北江陵一男子跑马拉松心脏骤停，30 秒急救捡回一命，反映出什么问题？普通人怎么判断身体条件是否合适？](https://www.zhihu.com/question/1902078766752170336)
1. [上班通勤在多久内可以接受啊？](https://www.zhihu.com/question/12996127786)
1. [怎样增加深度睡眠时间？](https://www.zhihu.com/question/23273243)
1. [孩子写作业不会，你教也听不懂，你会说孩子笨吗？](https://www.zhihu.com/question/1900219572537258288)
1. [吕布在三国正史里是不是第一猛将？](https://www.zhihu.com/question/605192875)
1. [金庸《笑傲江湖》中，同一本剑谱为什么采用两个命名？](https://www.zhihu.com/question/1896870169315353556)
1. [声音是怎么影响人的情绪的？](https://www.zhihu.com/question/1901017819027584504)
1. [《情深深雨濛濛》里方瑜为什么看上尔豪?](https://www.zhihu.com/question/663501446)
1. [为什么漫威要在《雷霆特攻队 *》里，让模仿大师两分钟暴毙？](https://www.zhihu.com/question/1901352690442831573)

<!-- END ZHIHUVIDEO -->

历史归档 [./archives/zhihu-video](./archives/zhihu-video)

## 微博热搜

<!-- BEGIN WEIBO -->
<!-- 最后更新时间 Sat Dec 12 2026 09:39:34 GMT+0800 (China Standard Time) -->

1. [一图速览中央经济工作会议](https://s.weibo.com//weibo?q=%23%E4%B8%80%E5%9B%BE%E9%80%9F%E8%A7%88%E4%B8%AD%E5%A4%AE%E7%BB%8F%E6%B5%8E%E5%B7%A5%E4%BD%9C%E4%BC%9A%E8%AE%AE%23&Refer=new_time)
1. [网友喊话茶百道下架苹果糖](https://s.weibo.com//weibo?q=%23%E7%BD%91%E5%8F%8B%E5%96%8A%E8%AF%9D%E8%8C%B6%E7%99%BE%E9%81%93%E4%B8%8B%E6%9E%B6%E8%8B%B9%E6%9E%9C%E7%B3%96%23&t=31&band_rank=1&Refer=top)
1. [波司登多平台已搜不到谷爱凌相关](https://s.weibo.com//weibo?q=%23%E6%B3%A2%E5%8F%B8%E7%99%BB%E5%A4%9A%E5%B9%B3%E5%8F%B0%E5%B7%B2%E6%90%9C%E4%B8%8D%E5%88%B0%E8%B0%B7%E7%88%B1%E5%87%8C%E7%9B%B8%E5%85%B3%23&t=31&band_rank=2&Refer=top)
1. [2026何以中国理想都城](https://s.weibo.com//weibo?q=%232026%E4%BD%95%E4%BB%A5%E4%B8%AD%E5%9B%BD%E7%90%86%E6%83%B3%E9%83%BD%E5%9F%8E%23&t=31&band_rank=3&Refer=top)
1. [闪婚后丈夫发现妻子患精神分裂症](https://s.weibo.com//weibo?q=%23%E9%97%AA%E5%A9%9A%E5%90%8E%E4%B8%88%E5%A4%AB%E5%8F%91%E7%8E%B0%E5%A6%BB%E5%AD%90%E6%82%A3%E7%B2%BE%E7%A5%9E%E5%88%86%E8%A3%82%E7%97%87%23&t=31&band_rank=4&Refer=top)
1. [六级](https://s.weibo.com//weibo?q=%E5%85%AD%E7%BA%A7&t=31&band_rank=5&Refer=top)
1. [很少发烧的人是免疫力好还是差](https://s.weibo.com//weibo?q=%23%E5%BE%88%E5%B0%91%E5%8F%91%E7%83%A7%E7%9A%84%E4%BA%BA%E6%98%AF%E5%85%8D%E7%96%AB%E5%8A%9B%E5%A5%BD%E8%BF%98%E6%98%AF%E5%B7%AE%23&t=31&band_rank=6&Refer=top)
1. [怼子回应和谷江山结婚](https://s.weibo.com//weibo?q=%23%E6%80%BC%E5%AD%90%E5%9B%9E%E5%BA%94%E5%92%8C%E8%B0%B7%E6%B1%9F%E5%B1%B1%E7%BB%93%E5%A9%9A%23&t=31&band_rank=7&Refer=top)
1. [网友总结近十年真爆剧](https://s.weibo.com//weibo?q=%23%E7%BD%91%E5%8F%8B%E6%80%BB%E7%BB%93%E8%BF%91%E5%8D%81%E5%B9%B4%E7%9C%9F%E7%88%86%E5%89%A7%23&t=31&band_rank=8&Refer=top)
1. [喜人奇妙夜3反馈](https://s.weibo.com//weibo?q=%23%E5%96%9C%E4%BA%BA%E5%A5%87%E5%A6%99%E5%A4%9C3%E5%8F%8D%E9%A6%88%23&t=31&band_rank=9&Refer=top)
1. [官方通报旅客衣服被列车车门夹住](https://s.weibo.com//weibo?q=%23%E5%AE%98%E6%96%B9%E9%80%9A%E6%8A%A5%E6%97%85%E5%AE%A2%E8%A1%A3%E6%9C%8D%E8%A2%AB%E5%88%97%E8%BD%A6%E8%BD%A6%E9%97%A8%E5%A4%B9%E4%BD%8F%23&t=31&band_rank=10&Refer=top)
1. [闲鱼拼多多月入六万](https://s.weibo.com//weibo?q=%E9%97%B2%E9%B1%BC%E6%8B%BC%E5%A4%9A%E5%A4%9A%E6%9C%88%E5%85%A5%E5%85%AD%E4%B8%87&t=31&band_rank=11&Refer=top)
1. [丞磊王楚然唇语被网友解读出来了](https://s.weibo.com//weibo?q=%23%E4%B8%9E%E7%A3%8A%E7%8E%8B%E6%A5%9A%E7%84%B6%E5%94%87%E8%AF%AD%E8%A2%AB%E7%BD%91%E5%8F%8B%E8%A7%A3%E8%AF%BB%E5%87%BA%E6%9D%A5%E4%BA%86%23&t=31&band_rank=12&Refer=top)
1. [梁杰财案13岁嫌疑人首次发声](https://s.weibo.com//weibo?q=%23%E6%A2%81%E6%9D%B0%E8%B4%A2%E6%A1%8813%E5%B2%81%E5%AB%8C%E7%96%91%E4%BA%BA%E9%A6%96%E6%AC%A1%E5%8F%91%E5%A3%B0%23&t=31&band_rank=13&Refer=top)
1. [张萌吃鱼生感染肝吸虫](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E8%90%8C%E5%90%83%E9%B1%BC%E7%94%9F%E6%84%9F%E6%9F%93%E8%82%9D%E5%90%B8%E8%99%AB%23&t=31&band_rank=14&Refer=top)
1. [陕西一职校女生遭多人扇耳光踢打](https://s.weibo.com//weibo?q=%23%E9%99%95%E8%A5%BF%E4%B8%80%E8%81%8C%E6%A0%A1%E5%A5%B3%E7%94%9F%E9%81%AD%E5%A4%9A%E4%BA%BA%E6%89%87%E8%80%B3%E5%85%89%E8%B8%A2%E6%89%93%23&t=31&band_rank=15&Refer=top)
1. [男子推倒宇树机器人脑瓜嗡嗡](https://s.weibo.com//weibo?q=%E7%94%B7%E5%AD%90%E6%8E%A8%E5%80%92%E5%AE%87%E6%A0%91%E6%9C%BA%E5%99%A8%E4%BA%BA%E8%84%91%E7%93%9C%E5%97%A1%E5%97%A1&t=31&band_rank=16&Refer=top)
1. [谷江山结婚为啥会引起这么大轰动](https://s.weibo.com//weibo?q=%E8%B0%B7%E6%B1%9F%E5%B1%B1%E7%BB%93%E5%A9%9A%E4%B8%BA%E5%95%A5%E4%BC%9A%E5%BC%95%E8%B5%B7%E8%BF%99%E4%B9%88%E5%A4%A7%E8%BD%B0%E5%8A%A8&t=31&band_rank=17&Refer=top)
1. [娄底南站一女子衣服被夹遭高铁拖行](https://s.weibo.com//weibo?q=%23%E5%A8%84%E5%BA%95%E5%8D%97%E7%AB%99%E4%B8%80%E5%A5%B3%E5%AD%90%E8%A1%A3%E6%9C%8D%E8%A2%AB%E5%A4%B9%E9%81%AD%E9%AB%98%E9%93%81%E6%8B%96%E8%A1%8C%23&t=31&band_rank=18&Refer=top)
1. [后会友期让我深刻体会到幸福者退让](https://s.weibo.com//weibo?q=%23%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E8%AE%A9%E6%88%91%E6%B7%B1%E5%88%BB%E4%BD%93%E4%BC%9A%E5%88%B0%E5%B9%B8%E7%A6%8F%E8%80%85%E9%80%80%E8%AE%A9%23&t=31&band_rank=19&Refer=top)
1. [门店回应小米SU7智驾实线变道撞车](https://s.weibo.com//weibo?q=%23%E9%97%A8%E5%BA%97%E5%9B%9E%E5%BA%94%E5%B0%8F%E7%B1%B3SU7%E6%99%BA%E9%A9%BE%E5%AE%9E%E7%BA%BF%E5%8F%98%E9%81%93%E6%92%9E%E8%BD%A6%23&t=31&band_rank=20&Refer=top)
1. [张萌回应孟子义身体状况](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E8%90%8C%E5%9B%9E%E5%BA%94%E5%AD%9F%E5%AD%90%E4%B9%89%E8%BA%AB%E4%BD%93%E7%8A%B6%E5%86%B5%23&t=31&band_rank=21&Refer=top)
1. [六个会字把美国人整懵了](https://s.weibo.com//weibo?q=%E5%85%AD%E4%B8%AA%E4%BC%9A%E5%AD%97%E6%8A%8A%E7%BE%8E%E5%9B%BD%E4%BA%BA%E6%95%B4%E6%87%B5%E4%BA%86&t=31&band_rank=22&Refer=top)
1. [昆凌晒周杰伦和小女儿玩脆皮捏捏](https://s.weibo.com//weibo?q=%23%E6%98%86%E5%87%8C%E6%99%92%E5%91%A8%E6%9D%B0%E4%BC%A6%E5%92%8C%E5%B0%8F%E5%A5%B3%E5%84%BF%E7%8E%A9%E8%84%86%E7%9A%AE%E6%8D%8F%E6%8D%8F%23&t=31&band_rank=23&Refer=top)
1. [王一博开全球仅7台兰博基尼](https://s.weibo.com//weibo?q=%E7%8E%8B%E4%B8%80%E5%8D%9A%E5%BC%80%E5%85%A8%E7%90%83%E4%BB%857%E5%8F%B0%E5%85%B0%E5%8D%9A%E5%9F%BA%E5%B0%BC&t=31&band_rank=24&Refer=top)
1. [花5000元请收纳师桌面只剩4样](https://s.weibo.com//weibo?q=%E8%8A%B15000%E5%85%83%E8%AF%B7%E6%94%B6%E7%BA%B3%E5%B8%88%E6%A1%8C%E9%9D%A2%E5%8F%AA%E5%89%A94%E6%A0%B7&t=31&band_rank=25&Refer=top)
1. [刘宇宁给铁证剧组送了羽绒服](https://s.weibo.com//weibo?q=%23%E5%88%98%E5%AE%87%E5%AE%81%E7%BB%99%E9%93%81%E8%AF%81%E5%89%A7%E7%BB%84%E9%80%81%E4%BA%86%E7%BE%BD%E7%BB%92%E6%9C%8D%23&t=31&band_rank=26&Refer=top)
1. [原来控糖首先控的是游离糖](https://s.weibo.com//weibo?q=%23%E5%8E%9F%E6%9D%A5%E6%8E%A7%E7%B3%96%E9%A6%96%E5%85%88%E6%8E%A7%E7%9A%84%E6%98%AF%E6%B8%B8%E7%A6%BB%E7%B3%96%23&t=31&band_rank=27&Refer=top)
1. [教师管教边界急需制度厘清](https://s.weibo.com//weibo?q=%23%E6%95%99%E5%B8%88%E7%AE%A1%E6%95%99%E8%BE%B9%E7%95%8C%E6%80%A5%E9%9C%80%E5%88%B6%E5%BA%A6%E5%8E%98%E6%B8%85%23&t=31&band_rank=28&Refer=top)
1. [林依轮对白鹿作品如数家珍](https://s.weibo.com//weibo?q=%23%E6%9E%97%E4%BE%9D%E8%BD%AE%E5%AF%B9%E7%99%BD%E9%B9%BF%E4%BD%9C%E5%93%81%E5%A6%82%E6%95%B0%E5%AE%B6%E7%8F%8D%23&t=31&band_rank=29&Refer=top)
1. [特朗普谈中方将出席G20峰会](https://s.weibo.com//weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E8%B0%88%E4%B8%AD%E6%96%B9%E5%B0%86%E5%87%BA%E5%B8%ADG20%E5%B3%B0%E4%BC%9A%23&t=31&band_rank=30&Refer=top)
1. [张馨予身高](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E9%A6%A8%E4%BA%88%E8%BA%AB%E9%AB%98%23&t=31&band_rank=31&Refer=top)
1. [刘宇宁展示十公分高跟鞋](https://s.weibo.com//weibo?q=%23%E5%88%98%E5%AE%87%E5%AE%81%E5%B1%95%E7%A4%BA%E5%8D%81%E5%85%AC%E5%88%86%E9%AB%98%E8%B7%9F%E9%9E%8B%23&t=31&band_rank=32&Refer=top)
1. [白敬亭自创英语传到刘晓艳了](https://s.weibo.com//weibo?q=%23%E7%99%BD%E6%95%AC%E4%BA%AD%E8%87%AA%E5%88%9B%E8%8B%B1%E8%AF%AD%E4%BC%A0%E5%88%B0%E5%88%98%E6%99%93%E8%89%B3%E4%BA%86%23&t=31&band_rank=33&Refer=top)
1. [中年夫妻自驾游俩月像渡劫](https://s.weibo.com//weibo?q=%E4%B8%AD%E5%B9%B4%E5%A4%AB%E5%A6%BB%E8%87%AA%E9%A9%BE%E6%B8%B8%E4%BF%A9%E6%9C%88%E5%83%8F%E6%B8%A1%E5%8A%AB&t=31&band_rank=34&Refer=top)
1. [官媒集体为白小纯告黑发声](https://s.weibo.com//weibo?q=%E5%AE%98%E5%AA%92%E9%9B%86%E4%BD%93%E4%B8%BA%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%91%8A%E9%BB%91%E5%8F%91%E5%A3%B0&t=31&band_rank=35&Refer=top)
1. [四级](https://s.weibo.com//weibo?q=%E5%9B%9B%E7%BA%A7&t=31&band_rank=36&Refer=top)
1. [时代少年团 卡点](https://s.weibo.com//weibo?q=%E6%97%B6%E4%BB%A3%E5%B0%91%E5%B9%B4%E5%9B%A2%20%E5%8D%A1%E7%82%B9&t=31&band_rank=37&Refer=top)
1. [鞠婧祎张凌赫 默片式演技](https://s.weibo.com//weibo?q=%23%E9%9E%A0%E5%A9%A7%E7%A5%8E%E5%BC%A0%E5%87%8C%E8%B5%AB%20%E9%BB%98%E7%89%87%E5%BC%8F%E6%BC%94%E6%8A%80%23&t=31&band_rank=38&Refer=top)
1. [韩裔女演员哽咽发声仇恨必须停止](https://s.weibo.com//weibo?q=%23%E9%9F%A9%E8%A3%94%E5%A5%B3%E6%BC%94%E5%91%98%E5%93%BD%E5%92%BD%E5%8F%91%E5%A3%B0%E4%BB%87%E6%81%A8%E5%BF%85%E9%A1%BB%E5%81%9C%E6%AD%A2%23&t=31&band_rank=39&Refer=top)
1. [张晚意哄睡宝宝不肯走](https://s.weibo.com//weibo?q=%E5%BC%A0%E6%99%9A%E6%84%8F%E5%93%84%E7%9D%A1%E5%AE%9D%E5%AE%9D%E4%B8%8D%E8%82%AF%E8%B5%B0&t=31&band_rank=40&Refer=top)
1. [协和4加4要求在本科修完医学预科](https://s.weibo.com//weibo?q=%23%E5%8D%8F%E5%92%8C4%E5%8A%A04%E8%A6%81%E6%B1%82%E5%9C%A8%E6%9C%AC%E7%A7%91%E4%BF%AE%E5%AE%8C%E5%8C%BB%E5%AD%A6%E9%A2%84%E7%A7%91%23&t=31&band_rank=41&Refer=top)
1. [广东一家8口吃鱼生6人惹上肝吸虫](https://s.weibo.com//weibo?q=%23%E5%B9%BF%E4%B8%9C%E4%B8%80%E5%AE%B68%E5%8F%A3%E5%90%83%E9%B1%BC%E7%94%9F6%E4%BA%BA%E6%83%B9%E4%B8%8A%E8%82%9D%E5%90%B8%E8%99%AB%23&t=31&band_rank=42&Refer=top)
1. [颖儿这也太瘦了吧](https://s.weibo.com//weibo?q=%23%E9%A2%96%E5%84%BF%E8%BF%99%E4%B9%9F%E5%A4%AA%E7%98%A6%E4%BA%86%E5%90%A7%23&t=31&band_rank=43&Refer=top)
1. [周深回应唱薛之谦写的歌](https://s.weibo.com//weibo?q=%23%E5%91%A8%E6%B7%B1%E5%9B%9E%E5%BA%94%E5%94%B1%E8%96%9B%E4%B9%8B%E8%B0%A6%E5%86%99%E7%9A%84%E6%AD%8C%23&t=31&band_rank=44&Refer=top)
1. [白小纯没撒谎只对青稚敏感](https://s.weibo.com//weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E6%B2%A1%E6%92%92%E8%B0%8E%E5%8F%AA%E5%AF%B9%E9%9D%92%E7%A8%9A%E6%95%8F%E6%84%9F%23&t=31&band_rank=45&Refer=top)
1. [爱奇艺发文认证成毅绿海](https://s.weibo.com//weibo?q=%23%E7%88%B1%E5%A5%87%E8%89%BA%E5%8F%91%E6%96%87%E8%AE%A4%E8%AF%81%E6%88%90%E6%AF%85%E7%BB%BF%E6%B5%B7%23&t=31&band_rank=46&Refer=top)
1. [英伟达投资云厂商暂停建数据中心](https://s.weibo.com//weibo?q=%E8%8B%B1%E4%BC%9F%E8%BE%BE%E6%8A%95%E8%B5%84%E4%BA%91%E5%8E%82%E5%95%86%E6%9A%82%E5%81%9C%E5%BB%BA%E6%95%B0%E6%8D%AE%E4%B8%AD%E5%BF%83&t=31&band_rank=47&Refer=top)
1. [冯绍峰佟丽娅特别出演朝玉阶](https://s.weibo.com//weibo?q=%23%E5%86%AF%E7%BB%8D%E5%B3%B0%E4%BD%9F%E4%B8%BD%E5%A8%85%E7%89%B9%E5%88%AB%E5%87%BA%E6%BC%94%E6%9C%9D%E7%8E%89%E9%98%B6%23&t=31&band_rank=48&Refer=top)
1. [男子回应与精神分裂妻子闪婚过程](https://s.weibo.com//weibo?q=%23%E7%94%B7%E5%AD%90%E5%9B%9E%E5%BA%94%E4%B8%8E%E7%B2%BE%E7%A5%9E%E5%88%86%E8%A3%82%E5%A6%BB%E5%AD%90%E9%97%AA%E5%A9%9A%E8%BF%87%E7%A8%8B%23&t=31&band_rank=49&Refer=top)
1. [云初令里演技最好的就是她](https://s.weibo.com//weibo?q=%23%E4%BA%91%E5%88%9D%E4%BB%A4%E9%87%8C%E6%BC%94%E6%8A%80%E6%9C%80%E5%A5%BD%E7%9A%84%E5%B0%B1%E6%98%AF%E5%A5%B9%23&t=31&band_rank=50&Refer=top)

<!-- END WEIBO -->

历史归档 [./archives/weibo-search](./archives/weibo-search)

## License

[trending-in-one/](https://github.com/cxyfreedom/trending-in-one) 的源码使用 MIT License 发布。具体内容请查看
[LICENSE](./LICENSE) 文件。
