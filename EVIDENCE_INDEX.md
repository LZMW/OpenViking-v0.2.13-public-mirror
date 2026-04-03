# 证据总索引

这份索引像目录页，方便别人不翻整柜资料，也能迅速找到最关键的凭据。

## 一眼能看懂的证据

- [镜像说明](./MIRROR_NOTICE.md)：先看这个，能快速理解这份镜像为什么存在。
- [时间线](./EVIDENCE/TIMELINE.md)：按时间顺序串起“下载时是什么许可证、后来什么时候改掉”的过程。
- [校验方法](./EVIDENCE/VERIFICATION.md)：告诉第三方如何自己复核，不必只相信维护者口头说法。
- [公开说明文案](./PUBLIC_STATEMENT.md)：用于仓库简介、置顶说明、发布说明和固定说明帖。

## 原始记录

- [本地拉取记录](./EVIDENCE/raw/01-local-reflog.txt)
- [LICENSE 历史](./EVIDENCE/raw/02-license-history.txt)
- [许可证切换提交签名记录](./EVIDENCE/raw/03-license-change-commit-signed.txt)
- [历史版本提交签名记录](./EVIDENCE/raw/04-local-version-commit-signed.txt)
- [许可证切换提交摘要](./EVIDENCE/raw/05-license-change-commit-summary.txt)
- [许可证切换差异](./EVIDENCE/raw/06-license-change-diff.txt)
- [历史版本许可证全文](./EVIDENCE/raw/07-license-at-v0.2.13.txt)
- [当前主项目许可证全文](./EVIDENCE/raw/08-license-at-origin-main.txt)
- [公开标签对应提交](./EVIDENCE/raw/09-v0.2.13-commit.txt)
- [包含许可证切换提交的标签](./EVIDENCE/raw/10-tags-containing-license-change.txt)
- [镜像相对原始快照的改动清单](./EVIDENCE/raw/15-mirror-change-list.txt)
- [证据文件校验和](./EVIDENCE/raw/16-evidence-sha256sums.txt)

## 第三方平台返回数据

- [上游仓库接口返回](./EVIDENCE/raw/11-github-repo.json)
- [上游发布页接口返回](./EVIDENCE/raw/12-github-release-v0.2.13.json)
- [历史版本提交接口返回](./EVIDENCE/raw/13-github-commit-20a25fd.json)
- [许可证切换提交接口返回](./EVIDENCE/raw/14-github-commit-ce99887.json)

## 如何使用这些材料

- 想快速判断：先看 [镜像说明](./MIRROR_NOTICE.md)。
- 想验证“下载时是否还是阿帕奇 2.0”：看 [时间线](./EVIDENCE/TIMELINE.md)、[LICENSE 历史](./EVIDENCE/raw/02-license-history.txt) 和 [历史版本许可证全文](./EVIDENCE/raw/07-license-at-v0.2.13.txt)。
- 想验证“后来确实改成了 AGPL-3.0”：看 [许可证切换提交摘要](./EVIDENCE/raw/05-license-change-commit-summary.txt)、[许可证切换差异](./EVIDENCE/raw/06-license-change-diff.txt) 和 [许可证切换提交接口返回](./EVIDENCE/raw/14-github-commit-ce99887.json)。
- 想验证“不是后来伪造的提交号”：看两份带签名的提交记录以及两份 GitHub 接口返回数据中的 `verified` 和 `verified_at` 字段。
