# tech-image-gen

使用 ImageGen 生成或修改政务云、政府信息化方案中的技术架构图、流程图、协同关系图和数据关系图的 Codex 技能。

## 安装

在 Codex 中使用 `$skill-installer`，指定仓库 `isunky/tech-image-gen`、路径 `.` 和技能名称 `tech-image-gen`。也可以运行安装器的 `install-skill-from-github.py --repo isunky/tech-image-gen --path . --name tech-image-gen`。技能依赖 Codex 的 `$imagegen` 技能；修改 Word 文档时还需要可用的文档处理技能。

## 使用

在 Codex 中调用 `$tech-image-gen`，提供需要转换的文字、ASCII 图、现有图片或文档，并说明希望表达的主体及关系。

技能默认使用黑白灰工程制图风格。先判断主关系再选图型：有先后才用流程图，分层、并列、对应和区间分别优先考虑架构、关系、矩阵和时间轴。

如需批量替换 Word 配图，请说明基准版本、换图范围和预览要求。技能将保留图号，按正文视读字号校对，并检查图片与图题是否同页。详见[批量与 Word 排版](references/batch-word.md)。

## 许可

参见 [LICENSE](LICENSE)。
