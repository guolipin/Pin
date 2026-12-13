# pin

A private board on Claude / Chatgpt/ Gemini (a page with its own database) that keeps every ask or to-do under a fixed number, with priority columns, statuses, areas, rename on the card and a restorable Deleted list. The page switches between 中文 and English.

一块放在 Claude / Chatgpt/ Gemini 上的私人看板（页面自带数据库）：每件事一个固定编号，按优先级分列，有状态、分区，可以在卡片上改标题，删掉的能从“已删除”里放回。界面可以在中文和英文之间切换。

<img width="1425" height="692" alt="image" src="https://github.com/user-attachments/assets/d1c49824-1739-4473-b452-16fb416bc8ba" />
English

<img width="1420" height="706" alt="image" src="https://github.com/user-attachments/assets/fbde3cfd-60d3-4da5-b05c-f8258099f067" />
中文版


## Install / 安装

- **claude.ai**: Customize > Skills > Upload skill, choose `pin.skill`. / 在 Customize > Skills > Upload skill 里上传 `pin.skill`。
- **Claude Code**: unzip so the `pin/` folder sits in `.claude/skills/` (one project) or `~/.claude/skills/` (all projects).

## First use / 第一次用

Ask Claude: "/pin set up my board". It publishes `board/index.html` as your own private board with an empty database.
对 Claude 说“/pin 帮我建一块板”，它会把 `board/index.html` 发布成你自己的私人看板，数据库是空的。

## Scope / 边界

Reads and writes only your own board's database. The page loads nothing from other sites. Nothing is ever removed from the database.
只读写你自己这块板的数据库；页面不从任何外部网站加载东西；不会从数据库里删掉任何记录。
