# Suno 世界书合集（SillyTavern）

配套插件：[sillytavern-suno-singer](https://github.com/mgjxwmxhn/sillytavern-suno-singer)

本仓库只有世界书 JSON，**不含插件代码**。插件仓库里也故意没有放这些文件，避免安装扩展时被一起 clone。

## 内容

| 文件 | 用途 | 建议绑定 |
|---|---|---|
| `Suno演唱助手.json` | 主世界书：演唱协议 + 写歌手册 + 歌词手册 + 词汇表（5 条） | **全局**或每个角色 |
| `Suno曲风-流行CityPop.json` | City Pop / 流行 | 按角色/聊天选一本 |
| `Suno曲风-古风国风.json` | 古风 / 国风 | 同上 |
| `Suno曲风-民谣Folk.json` | 民谣 / Folk | 同上 |
| `Suno曲风-摇滚Rock.json` | 摇滚 / Rock | 同上 |
| `Suno曲风-电子Synthwave.json` | 电子 / Synthwave | 同上 |
| `Suno曲风-说唱BoomBap.json` | 说唱 / Boom Bap / Trap | 同上 |
| `Suno曲风-爵士R&B.json` | 爵士 / R&B / Soul | 同上 |
| `Suno曲风-悲伤钢琴.json` | 抒情 / 悲伤钢琴 | 同上 |
| `Suno曲风-管弦史诗.json` | 管弦 / 史诗 | 同上 |
| `Suno曲风-童谣可爱.json` | 童谣 / 可爱 | 同上 |

主世界书里：
- 0 主协议：触发时机、`song###` 输出格式、`compose_song` 工具
- 1 常驻短规则：默认关闭
- 3 写歌手册：style 六段公式、箭头/分层/融合、自检
- 4 专业词汇表：人声/乐器/制作/情绪/年代，默认关闭，查词时开
- 5 歌词手册：结构、hook、show-don't-tell、中文押韵、Suno 执行规则

曲风每本包含：主推/变体/融合三条现成 style 串、该风格的乐器与制作词、歌词气质、要避免的东西。

## 导入方法

1. 下载本仓库（Code → Download ZIP）或 `git clone`。
2. 酒馆 → **世界书** → 右上角 **导入** → 选择 JSON 文件（一次一个）。
3. 主世界书绑到**全局世界书**或角色卡；曲风书按角色/聊天**只选一本**，不要全部绑。
4. 插件设置 → API 地址指向你的 suno-api，测试连接。

## 注意

- 这些世界书是插件 v2.4.0 生成的；插件设置里「导出主世界书 / 导出 10 本曲风书」可以随时重新生成。
- 唱歌时主协议 + 写歌手册 + 歌词手册会一起触发（约 3.9k 字符）；上下文吃紧可以关掉写歌手册或歌词手册。
- 曲风书是独立世界书，绑一本就够；多本会叠加。

## License

MIT
