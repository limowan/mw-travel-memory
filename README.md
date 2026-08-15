# mw-travel-memory

**版本：1.0.0**

**Travel Memory：把一张旅行照片，做成一张有城市印记的原创记忆卡。**

你发来照片，Skill 会先识别或询问地点，再根据画面主体、横竖构图、光线和颜色，主动推荐最合适的样式。你确认地点、日期和版式后，它才开始生成。

不套固定棕色模板，也不把每张照片都做成同一张票。版式骨架固定，颜色和城市印章会跟着照片变化。

## 三种样式

| 样式 | 适合照片 | 参考效果 |
|---|---|---|
| 城市入境卡 | 历史建筑、博物馆、文物 | ![城市入境卡](assets/examples/style-01-city-entry-card.png) |
| 行李牌拍立得 | 人像、单体景物、旅途随手拍 | ![行李牌拍立得](assets/examples/style-02-luggage-polaroid.png) |
| 城市印章登机牌 | 横版地标、建筑、城市风景 | ![城市印章登机牌](assets/examples/style-03-city-stamp-boarding-pass.png) |

所有样式默认：

- 城市使用完整大写英文，如 `LUOYANG`。
- 日期会根据照片信息判断，也可以由你直接指定。
- 配色从照片中提取，棕色只是洛阳夜景样片的选择，不是固定主题色。

## 安装

将下面这句话发给支持 Skill 的 AI 编程工具：

```text
帮我安装一下 https://github.com/limowan/mw-travel-memory 这个 Skill
```

也可以下载仓库后，将 `mw-travel-memory` 文件夹放入当前项目的 Skill 目录。

## 怎么用

直接发照片，再说一句：

```text
用 $mw-travel-memory 把这张照片做成旅行记忆卡。
```

也可以指定偏好：

```text
用 $mw-travel-memory 看看这张照片适合哪种样式，先推荐，不要直接生成。
```

```text
用 $mw-travel-memory 做成城市印章登机牌，地点是洛阳，日期是 2026.08.15。
```

标准流程是：

```text
照片 → 地点识别/确认 → 主动推荐样式 → 用户确认 → 照片取色与印章提取 → 生成 → 质检
```

## 隐私说明

- Skill 本身不提供服务器，也不主动上传、收集或保存照片。
- 照片是否会发送给第三方，取决于当前调用的生图工具或模型服务。
- 使用云端生图前，请先阅读对应服务的隐私政策，不要上传无权处理的照片。

## License

本项目采用自定义的 **墨玩非商业使用许可 1.0**，详见 [LICENSE](LICENSE)。

- 允许个人学习、研究和非商业创作。
- 使用或再分发时须保留作者署名与许可说明。
- **禁止任何商业使用。商用请联系墨玩取得书面授权。**

本项目公开分享，但该许可不是 OSI 定义的开源许可证。

## 关于作者

**墨玩** — 独立开发者，和你一起探索 AI 在生活中的有趣用法 🌱

### 我的产品

| 产品 | 说明 | 使用方式 |
|------|------|----------|
| 🌐 墨成AI排版 | AI 快捷公众号文章排版工具 | [mocheng.mowan.work](https://mocheng.mowan.work) |
| 📱 问问毛选 | 毛选语录抽卡，真正的答案之书 | [askmao.cn](https://askmao.cn/) |
| ☀️ 坐哪侧 | 出行选座小工具。坐飞机/高铁时，帮你判断坐哪侧更适合避晒、看日落或赏月 | 微信搜「坐哪侧」或扫码👇 |

**坐哪侧小程序**

<img src="https://pic.mowan.work/%E5%9D%90%E5%93%AA%E4%BE%A7%E4%BA%8C%E7%BB%B4%E7%A0%81-%E9%80%8F%E6%98%8E%E8%83%8C%E6%99%AF.png" width="160" alt="坐哪侧小程序二维码">

### 关注我

| 平台 | 链接 |
|------|------|
| 📕 小红书 | [墨玩](https://xhslink.com/m/3Ks23mHtPrL) |
| 📺 B站 | [墨玩](https://space.bilibili.com/696270041) |
| 💬 公众号 | 微信搜「墨玩」 |

<img src="https://raw.githubusercontent.com/limowan/mowan-mc-type/main/wechat_qrcode.jpg" width="200" alt="墨玩公众号二维码">

商用授权可通过以上任一公开渠道联系。
