# 可直接公开使用的说明文案

## 仓库简介短文案

可直接粘到 GitHub 仓库简介区域：

`OpenViking 历史镜像，锁定上游 v0.2.13（提交 20a25fd），该版本当时附带 Apache License 2.0；不包含后续改为 AGPL-3.0 的主项目代码。`

## 置顶固定说明

可直接粘到置顶问题帖、仓库公告或发布说明开头：

```md
本仓库是上游 `volcengine/OpenViking` 在标签 `v0.2.13` 的历史镜像，代码主体对应提交 `20a25fde5880ee1482eab48280bf33d27d4219ee`。

根据本地拉取记录、上游公开标签、上游当时附带的许可证文件和后续许可证切换提交记录，可以相互印证：

1. 该历史版本在上游当时附带的是 Apache License 2.0。
2. 上游主项目是在 `2026-03-30 14:37:42 +0800` 的提交 `ce998873f94da5138c049c17ed40f7499dade4ce` 中切换为 `AGPL-3.0`。
3. 本镜像不包含该提交及其之后的主项目代码，仅保留许可证切换之前的历史版本，并新增来源与核验说明文件。

证据入口：
- `MIRROR_NOTICE.md`
- `EVIDENCE_INDEX.md`
- `EVIDENCE/TIMELINE.md`
- `EVIDENCE/VERIFICATION.md`
```

## README 顶部短说明

如果你以后想换成更短的首页说明，可直接用下面这段：

```md
> 本仓库是上游 `volcengine/OpenViking` 的历史镜像，锁定标签 `v0.2.13`，对应提交 `20a25fde5880ee1482eab48280bf33d27d4219ee`。
> 该版本在上游当时附带 Apache License 2.0。
> 本镜像不包含 `2026-03-30 14:37:42 +0800` 的提交 `ce998873f94da5138c049c17ed40f7499dade4ce` 及其之后改为 `AGPL-3.0` 的主项目代码。
> 证据入口：`MIRROR_NOTICE.md`、`EVIDENCE_INDEX.md`。
```

## 对外较完整说明

适合发在问题帖回复、邮件说明或争议沟通里：

```md
本仓库公开展示的代码主体，并非来自上游当前主分支，而是来自上游 `volcengine/OpenViking` 的历史标签 `v0.2.13`，对应提交 `20a25fde5880ee1482eab48280bf33d27d4219ee`。

根据保留的本地拉取记录、该标签对应的公开发布记录、当时版本自带的 `LICENSE` 文件，以及后续许可证切换提交 `ce998873f94da5138c049c17ed40f7499dade4ce` 的公开记录，可以相互印证：该历史版本在上游当时附带 Apache License 2.0，而上游主项目是在后续提交中才切换为 `AGPL-3.0`。

本镜像仅保留许可证切换之前的历史版本，并在仓库中附带来源说明、时间线和原始证据文件，供第三方独立核验。本镜像不包含上述许可证切换提交及其之后的主项目代码。
```

## 英文简版

适合给英文读者的固定说明：

```md
This repository is a historical mirror of upstream `volcengine/OpenViking` at tag `v0.2.13`, matching commit `20a25fde5880ee1482eab48280bf33d27d4219ee`.

The preserved records in this repository show that this historical version carried Apache License 2.0 at the time, while the upstream main-project license was switched later in commit `ce998873f94da5138c049c17ed40f7499dade4ce` on `2026-03-30 14:37:42 +0800`.

This mirror excludes that license-switch commit and later main-project changes, and only adds provenance and verification documents for public review.
```
