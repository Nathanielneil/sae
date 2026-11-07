<picture>
  <source media="(max-width: 600px)" srcset="assets/hero-zh-mobile.svg">
  <img src="assets/hero-zh.svg" width="100%" alt="SAE · 标准学术英文编辑。用 $sae 在 Codex 中润色科研英文，保留数据、引文和结论的适用范围。">
</picture>

<p align="center"><a href="README.md">English</a> &nbsp;·&nbsp; <a href="#快速上手">快速上手</a> &nbsp;·&nbsp; <a href="skills/sae/SKILL.md">编辑规范</a></p>

<h3><a name="一处删改"></a><picture><img src="assets/heading-zh-proof.svg" alt="一处删改"></picture></h3>

<picture>
  <source media="(max-width: 600px)" srcset="assets/proof-zh-mobile.svg">
  <img src="assets/proof-zh.svg" width="100%" alt="原稿：Of course, these results do not establish that the method can fully replace conventional methods. 修订稿：These results do not establish that the method can fully replace conventional methods. 删去铺垫，保留结论的限制。">
</picture>

<h3><a name="数值与归属"></a><picture><img src="assets/heading-zh-values.svg" alt="数值与归属"></picture></h3>

<picture>
  <source media="(max-width: 600px)" srcset="assets/values-zh-mobile.svg">
  <img src="assets/values-zh.svg" width="100%" alt="示例的测试队列准确率：所提方法 87.4%，基线模型 81.2%。数值与模型、引文与发现须保持对应。">
</picture>

[查看完整润色对照](examples/abstract.md)

<h3><a name="何时交给作者"></a><picture><img src="assets/heading-zh-decisions.svg" alt="何时交给作者"></picture></h3>

<picture>
  <source media="(max-width: 600px)" srcset="assets/decisions-zh-mobile.svg">
  <img src="assets/decisions-zh.svg" width="100%" alt="语言问题直接改；证据冲突时保留主张，并在允许时询问作者；缺少上下文并不意味着主张错误。只需正文时保留局部歧义。">
</picture>

<details>
<summary>纯文字版：简介与示例</summary>

用 $sae 在 Codex 中润色科研英文，保留数据、引文和结论的适用范围。

**原稿：** Of course, these results do not establish that the method can fully replace conventional methods.

**修订稿：** These results do not establish that the method can fully replace conventional methods.

Of course 是铺垫；do not establish 则限定了这项研究能得出什么结论。在同一段示例中，所提方法的准确率是 87.4%，基线模型是 81.2%。数值与模型、引文与发现须保持对应。

语言问题直接编辑。片段缺少依据时保留主张；若材料与主张明确矛盾，在允许时询问作者。只给正文时，保留无法安全消除的局部歧义；只有整个任务都依赖缺失信息时，才先请求澄清。

</details>

<h3><a name="快速上手"></a><picture><img src="assets/heading-zh-start.svg" alt="快速上手"></picture></h3>

终端：

```bash
git clone https://github.com/Nathanielneil/sae.git
cd sae
./scripts/install.sh
```

在 Codex 中：

```text
使用 $sae 润色这段 Discussion。
保留主张强度，先给出正文，
再列出必要的作者问询。
```

<details>
<summary>安装位置与更新方式</summary>

默认安装位置是 `${CODEX_HOME:-$HOME/.codex}/skills/sae`。未识别时请开启新的 Codex 会话。更新已有安装请运行 `./scripts/install.sh --force`。如需手动安装，确认目标目录不存在后，将 `skills/sae/` 复制到 Codex 的 skills 目录。

</details>

<p align="center"><a href="tests/README.md">行为案例与验证方法</a> &nbsp;·&nbsp; <a href="LICENSE">MIT 许可证</a></p>
