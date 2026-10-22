# 開發文件（留在 repo）

這些是開發流程文件，內容會隨程式更新，所以只放連結不複製：

- [Development](https://github.com/swear01/Verto/blob/main/Documentation/Development.md)：Unity Pipeline 指令、測試、場景建置
- [Web 發布](https://github.com/swear01/Verto/blob/main/Documentation/Web.md)：Web 建置與部署到 https://verto.5334601.xyz/
- [Rooms](https://github.com/swear01/Verto/blob/main/Documentation/Rooms.md)：房間、世界與地圖格式 v3
- [跳躍平台與地圖格式](https://github.com/swear01/Verto/blob/main/Documentation/JumpPlatformSpec.md)
- [LevelHeuristics](https://github.com/swear01/Verto/blob/main/Documentation/LevelHeuristics.md)：關卡設計知識點完整表
- [Demo](https://github.com/swear01/Verto/blob/main/Documentation/Demo.md)：早期八關 Demo（含衝刺／攀爬，已過時）
- [Wiki](https://github.com/swear01/Verto/blob/main/Documentation/Wiki.md)：舊的離線 HTML 中文說明（含已移除的衝刺／攀爬）

## 把 repo 的設計筆記匯入 wiki

其他 session 會把關卡設計筆記放在 `Documentation/*.md`。匯入步驟：

```bash
git clone https://github.com/swear01/Verto.wiki.git
cp Verto/Documentation/NewLevel.md Verto.wiki/Level-NewLevel.md   # 頁名用 Level-xxx
# 在 Levels.md 的表格加一列；若是還沒做的點子，改寫進 Level-Ideas-Backlog.md
# 在 _Sidebar.md 加 [[Level-NewLevel]]
cd Verto.wiki && git add -A && git commit -m "Add NewLevel notes" && git push
```
