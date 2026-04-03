# 发布前检查单

## 最重要的展示位

- 确认默认展示的首页是根目录 [README.md](./README.md)。
- 把 [PUBLIC_STATEMENT.md](./PUBLIC_STATEMENT.md) 里的“仓库简介短文案”粘到仓库简介区域。
- 确保 [MIRROR_NOTICE.md](./MIRROR_NOTICE.md) 和 [EVIDENCE_INDEX.md](./EVIDENCE_INDEX.md) 在首页顶部链接里能直接点开。

## 推送前自查

- 确认当前代码主体仍然锁定在上游 `v0.2.13` 的历史范围内。
- 确认没有混入 `ce998873f94da5138c049c17ed40f7499dade4ce` 及之后改为 `AGPL-3.0` 的主项目代码。
- 确认根目录 [LICENSE](./LICENSE) 仍是历史版本自带的 Apache License 2.0。
- 确认 `EVIDENCE/raw/` 目录中的证据文件存在且链接正常。

## 推荐公开材料

- 首页顶部说明：已经写入 [README.md](./README.md)。
- 详细来源说明：[MIRROR_NOTICE.md](./MIRROR_NOTICE.md)。
- 证据总索引：[EVIDENCE_INDEX.md](./EVIDENCE_INDEX.md)。
- 置顶说明或固定帖文案：[PUBLIC_STATEMENT.md](./PUBLIC_STATEMENT.md)。

## 如果你准备发布版本页

- 版本标题建议直接写明：`OpenViking v0.2.13 Historical Mirror`
- 版本说明开头直接粘贴 [PUBLIC_STATEMENT.md](./PUBLIC_STATEMENT.md) 中的“置顶固定说明”。
- 如需额外增强留存，建议同时保存离线证据包和校验和文件。
