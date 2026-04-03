# 校验方法

这份说明的目的，是让第三方能自己重复检查，而不是只能相信维护者的一句话。

## 最快核验

1. 看首页顶部说明，确认本镜像声称锁定的是 `v0.2.13`。
2. 打开 [公开标签对应提交](./raw/09-v0.2.13-commit.txt)，确认提交号是 `20a25fde5880ee1482eab48280bf33d27d4219ee`。
3. 打开 [历史版本许可证全文](./raw/07-license-at-v0.2.13.txt)，确认内容是 Apache License 2.0。
4. 打开 [许可证切换提交摘要](./raw/05-license-change-commit-summary.txt)，确认切换提交是 `ce998873f94da5138c049c17ed40f7499dade4ce`。

## 核对“历史版本当时是什么许可证”

看三份材料是否互相一致：

- [LICENSE 历史](./raw/02-license-history.txt)
- [历史版本许可证全文](./raw/07-license-at-v0.2.13.txt)
- [公开标签对应提交](./raw/09-v0.2.13-commit.txt)

如果三者都对得上，就像三张不同窗口开的票都写同一个时间和同一个座位号，可信度会明显提高。

## 核对“许可证后来确实改了”

看四份材料是否互相一致：

- [许可证切换提交摘要](./raw/05-license-change-commit-summary.txt)
- [许可证切换差异](./raw/06-license-change-diff.txt)
- [当前主项目许可证全文](./raw/08-license-at-origin-main.txt)
- [许可证切换提交接口返回](./raw/14-github-commit-ce99887.json)

## 核对“关键提交不是伪造的”

看下面四份材料：

- [许可证切换提交签名记录](./raw/03-license-change-commit-signed.txt)
- [历史版本提交签名记录](./raw/04-local-version-commit-signed.txt)
- [历史版本提交接口返回](./raw/13-github-commit-20a25fd.json)
- [许可证切换提交接口返回](./raw/14-github-commit-ce99887.json)

本地签名记录和 GitHub 接口返回里都能看到提交校验状态。它的实际效果，类似于“你手里的单据”和“柜台系统里的流水”相互对上。

## 核对“这份镜像是不是只加了说明，没有混入后续代码”

推荐做法：

1. 查看本镜像仓库历史中的第一个提交，它应当是上游 `v0.2.13` 的原始导入。
2. 对比后续提交，只应看到首页说明、证据文档和公开文案等新增文件。
3. 如果你打算继续公开分发，请继续保持这种做法，不要把后续改成 `AGPL-3.0` 的主项目提交合并进来。
