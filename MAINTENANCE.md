# 主页维护说明

## 更新内容

可以在 GitHub 仓库中打开文件，点击编辑，修改后提交到 `main`。Actions 中绿色完成表示部署成功。

| 内容 | 文件 |
| --- | --- |
| 姓名、邮箱、导师、实验室、中英文简介与教育经历 | `_data/profile.yml` |
| 论文与书籍章节 | `_data/publications.yml` |
| 比赛、奖项与年份 | `_data/awards.yml` |
| 双语栏目名称 | `_data/ui.yml` |
| 排版、照片显示比例与配色 | `assets/css/custom.css` |
| 公开版简历 | `assets/files/Sicen_Guo_CV.pdf` |
| 头像 | `images/gsc_bio.jpg` |
| 论文框架图与综述配图 | `images/publications/` |

YAML 缩进使用空格。含冒号的标题请用引号包住；列表中每篇论文以 `- id:` 开始。

## 新增论文

```yaml
- id: unique-paper-name
  category: journal
  title: "完整的正式标题"
  authors: "Sicen Guo, Other Author"
  venue: Journal Name
  short_venue: Journal Abbreviation
  year: 2027
  summary_en: English description.
  summary_zh: 中文简介。
```

`category` 可选 `book`（编著书籍）、`journal`（期刊论文）、`conference`（会议与研讨会论文）、`manuscript`（在审稿件）或 `chapter`（书籍章节）。已发表成果未填写 `scholar` 时，自动链接到完整标题的 Scholar 搜索结果；取得准确的个人 Scholar 条目链接后，可添加 `scholar: https://scholar.google.com/citations?...`。

合作成果保留完整作者顺序，页面自动突出 `Sicen Guo`。书籍使用 `contributor_label_en: Editors`、`contributor_label_zh: 编者` 标明编者身份；`role_en` 与 `role_zh` 可说明副编辑、第二作者等个人角色。不要把书籍编者改写为唯一作者。

在审稿件仅填写已经核对的 `arxiv` 地址，无地址则不添加链接。稿件录用后改为 `journal` 并补齐正式年份、刊物等信息；不要将预印本和最终发表版本重复计数。

每项成果通过 `image` 指定配图路径，`image_alt_en` 和 `image_alt_zh` 描述图片内容，`image_width` 和 `image_height` 记录原图尺寸。配图在桌面左侧显示、在手机上方显示，点击可查看完整图片。替换配图时同时更新原图尺寸，保持完整图像、不裁切框架内容。

书籍使用正式封面；未取得原始配图的合作成果可暂不填写 `image`，页面会完整显示文字且不预留空白图片框。

期刊论文与在审稿件按 `display_order` 从小到大显示。当前期刊前三项为 TIP、TIV、TITS，在审稿件首项为 FaSTra；新增这两类成果时需填写排序值。

验证脚本自动读取数据中的成果数量及无链接稿件；新增论文或补充 arXiv 链接时无需修改验证脚本。

## 更新公开版简历

当前下载文件为本人于 2026-12-13 指定的《郭思岑_同济大学_简历.pdf》，原样保存至 `assets/files/Sicen_Guo_CV.pdf`，中英文页面共用此文件。后续更新请用本人指定的版本替换该路径，下载链接无需修改。网页内容更新不会自动修改 PDF。

本机未提交的 `tools/make_public_cv.py` 为初版 CV 生成脚本，不用于覆盖当前指定的文件。

## 部署与回退

仓库 Settings → Pages 的 Source 设为 GitHub Actions。每次提交 `main` 后，Actions 会先构建并检查站内链接、双语页面和必要资源，再发布。构建失败时现有网站不被替换。

需要回退时，在 GitHub 撤销引入问题的提交，再等待部署完成。不要删除整个仓库。

未来添加专利或其他荣誉时补充相应数据、双语栏目和模板；第一版没有空占位栏目。
