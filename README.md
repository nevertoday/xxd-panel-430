<div align="center">

# XXD Panel 430｜浓墨大剪影·反白勾线·民俗黄历页

**上半留着原照片，下半把主体收成黄历格里的实心墨剪影。**

<strong>简体中文</strong> · <a href="README.en.md">English</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.ar.md">العربية</a>

</div>

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-01.png" alt="XXD Panel 430 · 01 · 黑椅窗景"><br><sub>01 · 黑椅窗景</sub></td>
    <td width="50%"><img src="./assets/examples/sample-02.png" alt="XXD Panel 430 · 02 · 转盘电话"><br><sub>02 · 转盘电话</sub></td>
  </tr>
</table>

<p align="center"><sub>上半是原照片，下半是这个风格画出来的样子。</sub></p>

## 这是什么

把随手拍的照片排成一页黑白老黄历，一本正经地告诉你，今天宜发呆，忌占着椅子不坐。

**看点**

<table>
  <tr>
    <td valign="top" width="50%"><img src="./assets/examples/sample-03.png" alt="黑里刻白"><br><sub>03 · 姜猫窗台</sub><br><strong>黑里刻白</strong><br>晒太阳的橘猫，金黄的背压成了一大块墨，毛是用白线从黑里一根根挑出来的。一块黑镇在中间，旁边的格子再密也不乱。</td>
    <td valign="top" width="50%"><img src="./assets/examples/sample-01.png" alt="认真地胡说八道"><br><sub>01 · 黑椅窗景</sub><br><strong>认真地胡说八道</strong><br>「3扇×6格 共18格」，窗边空位那张给窗户记了账，又给「发呆值」打了满分。防波堤灯塔那张，「忌」里写着「内卷」和「带走礁石」。</td>
  </tr>
</table>

**偷学一招：** 顺序是先黑后白：主角整个涂成实心黑块，细节再用白线从黑里勾出来，行话叫「正负形反转」。有这么一块黑压着，四周放多少小字都不散。你要做信息量大的画面，就先给它一块最重的黑。

这句能直接抄走：

> 纯白底黑白墨笔信息图，主体概括为实心墨色剪影，用反白细线勾出细节；四周是大小错落的手绘格栅，放小图标和栏目批注，字与画同一支墨笔。

**什么时候用它：** 主角轮廓清楚、旁边又有几样小东西的照片：一把椅子、一碗面、窗台上的猫。

**原名：** 墨笔黄历<br>**关键词：** 实心墨剪影 · 反白线显形 · 手绘黄历格栅 · 纯白底黑白墨笔 · 栏目批注配英文词

### 用之前知道

一个给 AI Agent（Claude Code、Codex 等）用的 Skill。你给它一张照片，它按 Panel 430 的原始提示词画出一张 PNG 成品。

- **能出哪些图：** 上下对照（上原图、下设计）、左右对照、只要设计图，或一套手机／平板／电脑／手表壁纸。可以多选，比例和像素随你定。
- **不是什么：** 不是滤镜，也不是套模板：每张都从你的照片重新画，一张照片一个独立任务。

## 三步用起来

**1. 安装。** Claude Code、Codex 等支持 Skills 的 Agent 都能用：

```bash
npx skills add https://github.com/nevertoday/xxd-panel-430 --skill xxd-panel-430
```

装完重开一次 Agent 会话。也可以 `git clone` 本仓库，再把目录链接到 `~/.claude/skills/xxd-panel-430` 或 `~/.codex/skills/xxd-panel-430`。

**2. 确认 Agent 能生图。** 这个 Skill 不自带生图模型，用的是你 Agent 的生图能力，首选 GPT Image 2。

- Codex 开着内置生图时直接能用。
- Claude Code 等没有内置生图的 Agent，需要接一个 OpenAI 兼容的生图接口，五分钟配好，见[没有内置生图怎么配](#没有内置生图怎么配)。

不确定也可以直接用。不能生图时 Skill 会先停下来告诉你，不会白跑。

**3. 发照片，说一句话：**

> 用 xxd-panel-430 把这张照片做成 3:4 上下对照海报，配中文标题。

说清楚了就直接出图；没说到的（版式、比例、文字）它会问你，通常一两个问题。成品是 PNG，放在 `~/Desktop/xxd/xxd-panel-430/` 下本次任务的新文件夹里。

## 什么照片效果好

**效果好**

- 轮廓清楚、能收成一块剪影的单个主体：一把椅子、一只猫、一盆植物、一座灯塔
- 旁边有几件能拆成小图标的物件：窗、碗里的配料、身上的衣物
- 一个人的动作、一件器物或一处小地方，方便写成冷面的栏目批注

**不太合适**

- 人和物件挤成一片的场面，剪影和格子都会糊在一起
- 没有清楚轮廓的远景、雾气或一片纹理，剪影立不住
- 想在下半留住照片的颜色，或把批注写成抒情感悟
- 想用繁体、另一套印刷字，或让图文贴到画边

## 样张

下面每张都是这个 Skill 用一张照片生成的成品。上下对照和左右对照用的是不同的照片。

### 上下对照：上原照片，下设计

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-01.png" alt="XXD Panel 430 · 01 · 黑椅窗景"><br><sub>01 · 黑椅窗景</sub></td>
    <td width="50%"><img src="./assets/examples/sample-02.png" alt="XXD Panel 430 · 02 · 转盘电话"><br><sub>02 · 转盘电话</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-03.png" alt="XXD Panel 430 · 03 · 姜猫窗台"><br><sub>03 · 姜猫窗台</sub></td>
    <td width="50%"><img src="./assets/examples/sample-04.png" alt="XXD Panel 430 · 04 · 龟背竹盆"><br><sub>04 · 龟背竹盆</sub></td>
  </tr>
</table>

<details>
<summary>再看 16 张</summary>

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-05.png" alt="XXD Panel 430 · 05 · 拉面碗"><br><sub>05 · 拉面碗</sub></td>
    <td width="50%"><img src="./assets/examples/sample-06.png" alt="XXD Panel 430 · 06 · 红灯塔"><br><sub>06 · 红灯塔</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-07.png" alt="XXD Panel 430 · 07 · 雨衣行人"><br><sub>07 · 雨衣行人</sub></td>
    <td width="50%"><img src="./assets/examples/sample-08.png" alt="XXD Panel 430 · 08 · 街头彩伞"><br><sub>08 · 街头彩伞</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-09.png" alt="XXD Panel 430 · 09 · 旧皮靴"><br><sub>09 · 旧皮靴</sub></td>
    <td width="50%"><img src="./assets/examples/sample-10.png" alt="XXD Panel 430 · 10 · 陶土茶壶"><br><sub>10 · 陶土茶壶</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-11.png" alt="XXD Panel 430 · 11 · 木帆船"><br><sub>11 · 木帆船</sub></td>
    <td width="50%"><img src="./assets/examples/sample-12.png" alt="XXD Panel 430 · 12 · 山间小屋"><br><sub>12 · 山间小屋</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-13.png" alt="XXD Panel 430 · 13 · 灰鹭浅滩"><br><sub>13 · 灰鹭浅滩</sub></td>
    <td width="50%"><img src="./assets/examples/sample-14.png" alt="XXD Panel 430 · 14 · 柠檬枝"><br><sub>14 · 柠檬枝</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-15.png" alt="XXD Panel 430 · 15 · 浓雾松林"><br><sub>15 · 浓雾松林</sub></td>
    <td width="50%"><img src="./assets/examples/sample-16.png" alt="XXD Panel 430 · 16 · 蓝色摩托"><br><sub>16 · 蓝色摩托</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-17.png" alt="XXD Panel 430 · 17 · 老式台灯"><br><sub>17 · 老式台灯</sub></td>
    <td width="50%"><img src="./assets/examples/sample-18.png" alt="XXD Panel 430 · 18 · 烤鱼盘"><br><sub>18 · 烤鱼盘</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-19.png" alt="XXD Panel 430 · 19 · 雪山缆车"><br><sub>19 · 雪山缆车</sub></td>
    <td width="50%"><img src="./assets/examples/sample-20.png" alt="XXD Panel 430 · 20 · 海边风筝"><br><sub>20 · 海边风筝</sub></td>
  </tr>
</table>

</details>

### 左右对照：左原照片，右设计

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-21.png" alt="XXD Panel 430 · 21 · 撑伞路人"><br><sub>21 · 撑伞路人</sub></td>
    <td width="50%"><img src="./assets/examples/sample-22.png" alt="XXD Panel 430 · 22 · 睡猫靠垫"><br><sub>22 · 睡猫靠垫</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-23.png" alt="XXD Panel 430 · 23 · 向日葵瓶"><br><sub>23 · 向日葵瓶</sub></td>
    <td width="50%"><img src="./assets/examples/sample-24.png" alt="XXD Panel 430 · 24 · 咖啡杯碟"><br><sub>24 · 咖啡杯碟</sub></td>
  </tr>
</table>

<details>
<summary>再看 16 张</summary>

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-25.png" alt="XXD Panel 430 · 25 · 红色邮筒"><br><sub>25 · 红色邮筒</sub></td>
    <td width="50%"><img src="./assets/examples/sample-26.png" alt="XXD Panel 430 · 26 · 石桥流水"><br><sub>26 · 石桥流水</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-27.png" alt="XXD Panel 430 · 27 · 自行车墙"><br><sub>27 · 自行车墙</sub></td>
    <td width="50%"><img src="./assets/examples/sample-28.png" alt="XXD Panel 430 · 28 · 芦苇湿地"><br><sub>28 · 芦苇湿地</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-29.png" alt="XXD Panel 430 · 29 · 柑橘果篮"><br><sub>29 · 柑橘果篮</sub></td>
    <td width="50%"><img src="./assets/examples/sample-30.png" alt="XXD Panel 430 · 30 · 古董收音机"><br><sub>30 · 古董收音机</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-31.png" alt="XXD Panel 430 · 31 · 海崖灯塔"><br><sub>31 · 海崖灯塔</sub></td>
    <td width="50%"><img src="./assets/examples/sample-32.png" alt="XXD Panel 430 · 32 · 白鹭芦苇"><br><sub>32 · 白鹭芦苇</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-33.png" alt="XXD Panel 430 · 33 · 仙人掌盆"><br><sub>33 · 仙人掌盆</sub></td>
    <td width="50%"><img src="./assets/examples/sample-34.png" alt="XXD Panel 430 · 34 · 茶壶茶盏"><br><sub>34 · 茶壶茶盏</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-35.png" alt="XXD Panel 430 · 35 · 电车车厢"><br><sub>35 · 电车车厢</sub></td>
    <td width="50%"><img src="./assets/examples/sample-36.png" alt="XXD Panel 430 · 36 · 雨后水洼"><br><sub>36 · 雨后水洼</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-37.png" alt="XXD Panel 430 · 37 · 草莓蛋糕"><br><sub>37 · 草莓蛋糕</sub></td>
    <td width="50%"><img src="./assets/examples/sample-38.png" alt="XXD Panel 430 · 38 · 木门门环"><br><sub>38 · 木门门环</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-39.png" alt="XXD Panel 430 · 39 · 瀑布岩壁"><br><sub>39 · 瀑布岩壁</sub></td>
    <td width="50%"><img src="./assets/examples/sample-40.png" alt="XXD Panel 430 · 40 · 长凳行者"><br><sub>40 · 长凳行者</sub></td>
  </tr>
</table>

</details>

## 常用说法

不用记参数，直接说就行：

| 你想要 | 直接这样说 |
|---|---|
| 上下对照 | 做成 3:4 上下对照 |
| 左右对照 | 做成 16:9 左右对照，左边放原图 |
| 只要设计图 | 只要设计，不要原图，9:16 竖版 |
| 一套壁纸 | 做一套手机、平板、电脑、手表壁纸，风格连起来 |
| 一次多种比例 | 同一张做 1:1、3:4、16:9 各一张 |
| 用自己的文字 | 标题就写「让风经过这里」，一个字都别改 |
| 不要文字 | 不要任何文字 |
| 指定文字语言 | 文字用日语 |
| 整个文件夹 | 把这个文件夹里的照片都做成上下对照 |
| 沿用上次 | 沿用上次的设置 |

习惯命令行也行，参数和上面一一对应：

```text
/xxd-panel-430 photo.jpg --mode top-bottom --size 3:4 --text prompt --locale zh-CN
/xxd-panel-430 photo.jpg --mode design-only --size 9:16 --text none
/xxd-panel-430 ./photos --mode left-right --size 16:9 --text prompt --locale en-US
```

全部参数见[参数参考](#参数参考)。

## 常见问题

**一定要放原照片吗？** 不用。说「只要设计图」或者做壁纸，整张都是设计。

**文字是谁写的？** 默认由生图模型看着你的照片现写，你只定语言。要用自己的字就直说，会一字不改；也可以完全不要字。看起来像事实的信息（地名、日期、数字）只用你给的或照片里看得见的，不会编。

**不满意怎么办？** 说「再来一张」。它会从原照片重新画，而不是在上一张上修改，所以每次结果都不一样。

**批量会不会串？** 不会。每张照片单独生成，不借用别的照片的颜色、文字或构图。整批只问一次设置。

**我的照片会发到哪里？** 只发给你自己的 Agent 所用的生图模型。Skill 不往别处上传，也不在输出里显示接口地址和密钥。

**和其他 Panel 是什么关系？** XXD Panel 是一组风格，一个编号一种，互不影响，可以只装你喜欢的。想让 AI 按照片推荐风格，或者一次比较几个风格，用总目录 [xxd-panel-all](https://github.com/nevertoday/xxd-panel-all)。

## 原始提示词

这个风格完全由小小东写的[原始提示词](references/original-prompt/zh-CN.md)决定。Skill 只在后面追加你选的版式、尺寸和文字设置，不总结、不翻译、不改写它。

阅读译文（只供阅读，不参与出图）：[English](references/original-prompt/en.md) · [日本語](references/original-prompt/ja.md) · [한국어](references/original-prompt/ko.md) · [العربية](references/original-prompt/ar.md)

## 没有内置生图怎么配

需要一个支持 `gpt-image-2`（或兼容模型）的 OpenAI 兼容接口和它的 API Key。下面单独建一份配置，不影响你 Codex 本身的设置：

```bash
mkdir -p ~/.xxd-imagegen
cat > ~/.xxd-imagegen/config.toml <<'EOF'
model_provider = "image"

[model_providers.image]
base_url = "https://api.openai.com/v1"   # 或你的兼容接口
env_key = "XXD_IMAGE_API_KEY"
EOF

# 写进 ~/.zshrc 或 ~/.bashrc，让 Agent 也能读到
echo 'export XXD_IMAGEGEN_CODEX_DIR=~/.xxd-imagegen' >> ~/.zshrc
echo 'export XXD_IMAGE_API_KEY=你的密钥' >> ~/.zshrc
```

重开终端和 Agent 后，在本 Skill 目录里检查一次：

```bash
python3 scripts/configured_imagegen.py probe
```

输出 `"ok":true` 就是通了；它只显示是否可用，不会打印地址和密钥。如果你的 Codex 已经通过兼容接口出图，不需要这一步。

## 参数参考

| 参数 | 取值 |
|---|---|
| `--mode` | `top-bottom` 上下对照 · `left-right` 左右对照 · `design-only` 只要设计 · `wallpaper-pack` 四端壁纸；可多选 |
| `--size` | `auto` 智能推荐 · `source` 跟随原图 · `1:1` `3:4` `4:3` `4:5` `5:4` `2:3` `3:2` `9:16` `16:9` `21:9` `5:7` `7:5` · 准确像素如 `2160x3840`；可多选 |
| `--text` | `prompt` 模型按照片写 · `exact` 用你的原文（配合 `--copy "…"`） · `none` 不要文字 |
| `--locale` | 文字语言，如 `zh-CN` `en-US` `ja-JP` `ko-KR` `ar` |
| `--wallpaper` | `linked` 四张风格连贯 · `independent` 四张各自独立 |
| `--wallpaper-size` | 指定设备像素，如 `phone=1440x3200,desktop=3840x2160` |
| `--out` | 换一个输出根目录（默认 `~/Desktop/xxd/xxd-panel-430/`） |
| `--prefs` | `last` 沿用上次 · `edit` 在上次基础上改 · `new` 重新选 · `off` 这次不记住 · `clear` 清除记录 |

- 参数齐全时不再提问，缺什么只问什么。`photo.jpg` 换成文件夹路径就是批量。
- 多选会逐个生成：2 种模式 × 3 种比例 = 6 张，每张都按自己的画布重新构图，不是裁出来的。
- 对照图严格 50:50：通常模型只画设计那一半，再由脚本把原照片原样拼上，所以分界在正中、原照片不会被改。
- 文件名形如 `source-001-street-top-bottom-3x4-1152x1536.png`，全部平铺在一个任务文件夹里。
- 只记住版式、尺寸、文字方式和语言这些设置，不记照片、文案和密钥。

<!-- xxd-readme-ads:start -->
## 关于 XXD

XXD 是小小东品牌名的缩写，本项目由小小东创建并维护：[@xiaoxiaodong01](https://x.com/xiaoxiaodong01)。

## 小小东多端会员 · 699 元/年

> **广告与商业信息声明：** 以下二维码、会员与付费服务链接属于小小东的广告信息。是否扫码或购买完全自愿，不影响本项目的访问与使用。

一次年费，同时开通三项会员权益：**知识星球 + 小小东成员提示词库 + 全部 将军总指挥 Skills 会员**。三项权益合并在同一份会员中，无需分别购买。

<!-- xxd-panel-command-system:start -->

### Skills 如何协作

| 层级 | 包含内容 | 用途 |
|---|---|---|
| **General** | [`xxd-panel-all`](https://github.com/xiaoxiaodong-ai/xxd-panel-all) | 识别可用的编号 Skills，按图片、主题和用途推荐，并组织多风格试稿与批量任务。 |
| **Soldier** | `xxd-panel-NNN` | 每个编号执行自己的原始提示词与审美，完成 General 分派的具体任务。 |

<!-- xxd-panel-command-system:end -->

### 会员权益

1. **微信一对一 AI 学习与项目答疑**
   扫描下方二维码，添加小小东微信，围绕 AI 学习、工具使用和实际项目进行一对一沟通，获得答疑与建议；代表性问题将整理为会员内容。
2. **持续更新的成员提示词库**
   [小小东成员提示词库](https://vip.xiaoxiaodong.ai/)当前约有 14 万条提示词，会持续整理和扩充。
3. **全部 将军总指挥 Skills 与使用答疑**
   一份会员覆盖全部 将军总指挥 Skills；使用过程中遇到问题，可以获得相应的使用说明与答疑。
4. **高频刚需优先处理**
   会员提出的高频、刚需提示词与 Skills 需求，会优先评估和开发。

### 如何开通

- 可在[成员网站](https://vip.xiaoxiaodong.ai/)自助开通。
- 也可以扫描下方二维码，添加小小东微信，进行一对一沟通并获得开通协助。

<p align="center"><a href="https://xiaoxiaodong.pages.dev/assets/wechat-qr.png"><img src="https://xiaoxiaodong.pages.dev/assets/wechat-qr.png" alt="联系小小东" width="280"></a></p>
<!-- xxd-readme-ads:end -->

## 许可证

**非商用免费，商用必须单独授权。** 本项目（Skill、原始提示词、脚本和文档）采用 [PolyForm Noncommercial 1.0.0](LICENSE)，源码公开，但不属于 OSI 定义的开源软件。

- **免费：** 个人学习和兴趣创作；用自己的照片出图，自己留存或发在个人账号上分享（广告、商单、带货除外）；非商用地修改和转发，须附上 LICENSE。
- **个人商用需要授权：** 接单给客户出图、广告和带货内容、小批量周边、付费课程或社群。一般可以谈，以作者的书面确认为准。
- **机构使用必须签协议：** 公司、工作室、MCN、品牌方等的任何商业使用，包括内部使用，以及集成进 App、网站、SaaS 或 API。
- **不授权：** 转卖、改名或打包重新发布 Skill、提示词或样张。
- 小小东会员不包含商业授权。样张里的原照片版权归各自拍摄者，只作展示。

申请商用：扫码加小小东微信，注明「商用授权」。完整规则和二维码见 [商业授权说明](COMMERCIAL.md)。
