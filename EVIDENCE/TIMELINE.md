# 时间线

## 关键时间点

### 2026-01-29 20:29:19 +0800

上游仓库首次提交 `f98dc0ed1c37c24013c24e2a473809e83cf79fef` 创建了 `LICENSE` 文件。该文件内容是 Apache License 2.0。

可核验材料：

- [LICENSE 历史](./raw/02-license-history.txt)
- [历史版本许可证全文](./raw/07-license-at-v0.2.13.txt)

### 2026-03-26 13:18:51 +0800

上游提交 `20a25fde5880ee1482eab48280bf33d27d4219ee` 生成，对应公开标签 `v0.2.13`。

可核验材料：

- [公开标签对应提交](./raw/09-v0.2.13-commit.txt)
- [历史版本提交接口返回](./raw/13-github-commit-20a25fd.json)

### 2026-03-26 13:37:26 +0800

本地记录显示，该仓库在这个时间点通过 `clone` 从 `https://github.com/volcengine/OpenViking.git` 拉取。

可核验材料：

- [本地拉取记录](./raw/01-local-reflog.txt)

### 2026-03-26 14:01:48 +0800

GitHub 公开发布记录显示，标签 `v0.2.13` 的发布页在这个时间点对外可见。

可核验材料：

- [上游发布页接口返回](./raw/12-github-release-v0.2.13.json)

### 2026-03-30 14:37:42 +0800

上游提交 `ce998873f94da5138c049c17ed40f7499dade4ce` 将主项目许可证改为 `AGPL-3.0`。

可核验材料：

- [许可证切换提交摘要](./raw/05-license-change-commit-summary.txt)
- [许可证切换差异](./raw/06-license-change-diff.txt)
- [许可证切换提交接口返回](./raw/14-github-commit-ce99887.json)

## 时间线能说明什么

这条时间线说明的不是“今天我怎么描述”，而是“当时上游仓库在不同时间点公开展示的事实”：

- 在你本地拉取并对应到 `v0.2.13` 时，这个版本附带的是 Apache License 2.0。
- 上游切换到 `AGPL-3.0` 发生在此后。
- 因此，如果公开镜像严格锁定在 `v0.2.13` 且不混入后续主项目代码，事实链条是清楚的。
