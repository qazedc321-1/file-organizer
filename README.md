# 王乙默的公开仓库

这里存放可以分享给他人的想法和程序。

## 格式规范

每个想法/程序一个目录（根目录的 File Organizer 除外，它是本仓库的第一个程序），目录内 README 按四段写：

1. **来源思路**：这个文件/程序是怎么想到的
2. **是做什么的**：这个 App 或程序的功能
3. **能怎么用**：使用方式或设想流程
4. **代码 / 程序**：代码放在同一目录下；未开工的注明状态

想法索引见 [IDEAS.md](IDEAS.md)。

## 项目列表

- [File Organizer](#file-organizer)：一键整理混乱的文件夹（本页下方）
- [AI 每日一课读完一本书](ai-book-daily/README.md)：给书名，AI 分析拆课，每日一课读完一整本书（想法阶段）

---

# File Organizer

## 来源思路（怎么想到的）

待本人补充。

## 这个程序是做什么的

一键整理混乱的文件夹——按文件类型自动归类到子文件夹中。

- 支持 70+ 种文件格式，归类为：图片、文档、视频、音频、压缩包、代码、程序包、3D模型等
- 预览模式（`--dry`）：先看效果再决定是否执行
- 安全确认：执行前需手动确认

## 能怎么用

```bash
# 预览将要整理的文件
python organizer.py C:\Users\emo\Downloads --dry

# 确认无误后执行整理
python organizer.py C:\Users\emo\Downloads
```

分类规则：

| 分类 | 包含格式 |
|------|---------|
| 图片 | jpg, png, gif, svg, bmp, webp, raw... |
| 文档 | pdf, doc, xlsx, ppt, txt, csv, json... |
| 视频 | mp4, avi, mkv, mov, webm... |
| 音频 | mp3, wav, flac, aac... |
| 压缩包 | zip, rar, 7z, tar.gz... |
| 代码 | py, js, ts, cpp, java, ino... |
| 3D模型 | stl, step, sldprt, obj... |

自定义分类：编辑 `organizer.py` 中的 `RULES` 字典，添加你自己的扩展名和分类即可。

## 代码 / 程序

代码在仓库根目录：`organizer.py`。
