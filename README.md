<picture>
  <source media="(max-width: 600px)" srcset="assets/hero-mobile.svg">
  <img src="assets/hero.svg" width="100%" alt="SAE · Standard Academic Editing. Edit scientific English with $sae in Codex. Preserve the data, citations, and strength of each claim.">
</picture>

<p align="center"><a href="README.zh-CN.md">中文</a> &nbsp;·&nbsp; <a href="#quick-start">Quick start</a> &nbsp;·&nbsp; <a href="skills/sae/SKILL.md">Editing rules</a></p>

<h3><a name="in-the-margins"></a><picture><img src="assets/heading-en-proof.svg" alt="In the margins"></picture></h3>

<picture>
  <source media="(max-width: 600px)" srcset="assets/proof-mobile.svg">
  <img src="assets/proof.svg" width="100%" alt="Original: Of course, these results do not establish that the method can fully replace conventional methods. Edited: These results do not establish that the method can fully replace conventional methods. The preface is removed; the limitation remains.">
</picture>

<h3><a name="keeping-the-evidence-in-place"></a><picture><img src="assets/heading-en-values.svg" alt="Evidence and attribution"></picture></h3>

<picture>
  <source media="(max-width: 600px)" srcset="assets/values-en-mobile.svg">
  <img src="assets/values-en.svg" width="100%" alt="Test-cohort accuracy in the example: proposed method 87.4%; baseline model 81.2%. Each value stays with its model and each citation with its finding.">
</picture>

[Read the annotated example](examples/abstract.md)

<h3><a name="when-the-wording-touches-the-science"></a><picture><img src="assets/heading-en-decisions.svg" alt="When to ask the author"></picture></h3>

<picture>
  <source media="(max-width: 600px)" srcset="assets/decisions-en-mobile.svg">
  <img src="assets/decisions-en.svg" width="100%" alt="Edit language directly. If supplied evidence conflicts with a claim, retain it and ask the author when permitted. Missing context alone does not invalidate a claim. For clean text only, keep unresolved local ambiguity.">
</picture>

<details>
<summary>Plain text: introduction and examples</summary>

Edit scientific English with $sae in Codex. Preserve the data, citations, and strength of each claim.

**Original:** Of course, these results do not establish that the method can fully replace conventional methods.

**Edited:** These results do not establish that the method can fully replace conventional methods.

“Of course” is a preface. “Do not establish” limits what the study can claim. In the same illustrative passage, 87.4% belongs to the proposed method and 81.2% to the baseline model. Citations likewise stay with the findings they support.

SAE edits language directly. It preserves a claim when context is missing; a concrete conflict is grounds for an author query if queries are allowed. If the user wants only clean text, preserve unresolved local ambiguity. Ask first only when the whole requested edit is blocked.

</details>

<h3><a name="quick-start"></a><picture><img src="assets/heading-en-start.svg" alt="Quick start"></picture></h3>

Terminal:

```bash
git clone https://github.com/Nathanielneil/sae.git
cd sae
./scripts/install.sh
```

In Codex:

```text
Use $sae to edit this Discussion.
Preserve the strength of the claims.
List necessary author queries last.
```

<details>
<summary>Installation details and updates</summary>

The skill is installed at `${CODEX_HOME:-$HOME/.codex}/skills/sae`. Start a new Codex session if it does not appear. To replace an existing installation, run `./scripts/install.sh --force`. For manual installation, copy `skills/sae/` into the Codex skills directory after checking that the destination does not already exist.

</details>

<p align="center"><a href="tests/README.md">Behavioral cases &amp; validation</a> &nbsp;·&nbsp; <a href="LICENSE">MIT license</a></p>
