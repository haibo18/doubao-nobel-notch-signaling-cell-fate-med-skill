# Notch Signaling Pathway and Cell-Fate Determination

- Date: 2026-12-12 02:20 (Asia/Shanghai)
- Field: Physiology or Medicine
- Status: Open — formal statement, NOT proved

> Honesty note: "有望获奖 / likely laureate" here is a topic-selection judgment based on public research heat and influence. It is **not** a prediction of a Nobel award and does not represent original research results. The cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not guaranteed to pass, and `sorry` does not mean a completed proof.

## Background

Notch is an evolutionarily conserved cell-to-cell communication pathway that lets adjacent cells choose distinct fates during development. The Notch locus was first observed around 1913 in Thomas Hunt Morgan's Drosophila laboratory as a dominant X-linked mutation producing a small notch at the wing margin; Morgan's 1933 Nobel Prize recognized the chromosomal theory of inheritance, not Notch function itself.

Molecular work established the pathway:

- Artavanis-Tsakonas, Muskavitch and Yedvobnick (PNAS 1983, 80:1977–1981) molecularly cloned the Drosophila Notch locus; Xu and Artavanis-Tsakonas (Cell 1985, 43:567–581) showed the product carries EGF-like repeats; Wharton et al. (1985) and Kidd–Kelley–Young (Mol. Cell. Biol. 1986, 6:3094–3108) reported the full sequence.
- Iva Greenwald cloned the C. elegans ortholog lin-12 by Tc1 transposon tagging (Cell 1985, back-to-back with the Notch sequence) and, with earlier genetic work (Greenwald et al. 1983), defined lin-12 as a binary cell-fate switch; Yochem and Greenwald (1988) completed the worm ortholog cloning.
- Greenwald and Struhl jointly proposed the membrane-bound-transcription-factor model: ligand binding triggers sequential S2 (ADAM/TACE) and S3 (gamma-secretase/presenilin) cleavage, releasing the Notch intracellular domain (NICD), which enters the nucleus and binds CSL (Su(H)/RBP-Jkappa) to drive target-gene transcription. Struhl validated the cleavage model with chimeric proteins and showed ligand-force-dependent activation. Greenwald also identified presenilin, the intramembrane protease linked to Alzheimer's disease, as a core Notch component.
- The lateral-inhibition logic (Goodman, Simpson, Artavanis-Tsakonas) explains how neighboring cells mutually suppress one another to produce spaced, mutually exclusive fates.
- Ellisen et al. (Cell 1991) linked the pathway to cancer: a NOTCH1 intracellular-segment rearrangement with the T-cell receptor beta (TRB) locus drives constitutive NOTCH1 activity in T-cell acute lymphoblastic leukemia (T-ALL).

Recognition (not the Nobel Prize): Artavanis-Tsakonas, Greenwald and Struhl shared the 2025 Canada Gairdner International Award "for pioneering work on the Notch signalling pathway"; Artavanis-Tsakonas and Greenwald also received the 23rd Wiley Prize in Biomedical Sciences for Notch work.

## Proposition

The open formalization target is a rigorous model of the conserved Notch lateral-inhibition circuit: prove how graded Delta/Jagged ligand exposure, through the NICD–CSL transcriptional feedback loop, yields bistable, mutually exclusive cell-fate outcomes in a neighboring cell pair, and how loss of this balance leads to developmental defects or constitutive oncogenic activation. This repository only states the topic; no proof is supplied.

## Expected Contribution

A formal circuit model could clarify the quantitative conditions under which Notch produces sharp fate boundaries, support rational design of Notch-modulating therapies (e.g., gamma-secretase or SMO-like pathway inhibitors, antibody-based ligands), and unify developmental patterning, stem-cell maintenance and cancer contexts under one dynamical framework.

## Limits and Risks

- Notch can act as oncogene or tumor suppressor depending on context; clinical Notch inhibitors have had narrow and partly disappointing results, and on-target toxicity (gut, immune) limits dosing.
- The 1913 fly mutation and Morgan's 1933 award must not be conflated with the molecular discoveries of the 1980s; the pathway's mechanistic dissection was a multi-lab effort.
- This topic has not received the Nobel Prize in Physiology or Medicine; the Gairdner/Wiley recognition is an honor, not an award prediction.
- The Lean stub uses `sorry`; the cloud environment cannot compile against Mathlib.

## References

1. Gairdner Foundation, 2025 Canada Gairdner Awards Gala (Notch: Artavanis-Tsakonas, Greenwald, Struhl): https://www.gairdner.org/resource-hub/2025-canada-gairdner-awards-gala
2. Harvard Medical School, "HMS Researcher Receives the 2025 Gairdner Award" (Notch; Artavanis-Tsakonas, Greenwald, Struhl; Wiley Prize): https://hms.harvard.edu/news/harvard-medical-school-researcher-receives-prestigious-2025-gairdner-award
3. Nature Reviews Drug Discovery (2020), "Targeting Notch in oncology: the path forward" (cites Artavanis-Tsakonas 1983 PNAS; Xu–Artavanis-Tsakonas 1985 Cell): https://www.nature.com/articles/s41573-020-00091-3
4. Greenwald retrospective, Genetics 191:655 (2013), "Notch and the Awesome Power of Genetics" (lin-12 1985 Cell cloning, back-to-back with Notch): https://academic.oup.com/genetics/article-pdf/191/3/655/49440109/genetics0655.pdf
5. Cancer Cell (2014), "From Fly Wings to Targeted Cancer Therapies: A Centennial for Notch Signaling" (cloning history; Ellisen 1991 NOTCH1–TRB T-ALL): https://www.cell.com/cancer-cell/fulltext/S1535-6108(14)00082-8
6. Columbia University, Iva Greenwald laboratory (LIN-12/Notch cell-fate specification; presenilin): https://biology.columbia.edu/content/iva-greenwald

## Repository Structure

- `README.md` — Chinese abstract (this file's bilingual counterpart).
- `README.en.md` — English abstract.
- `Topic.lean` — Lean 4 open-problem placeholder stub (`namespace NobelDaily`, `sorry`).
- `lakefile.toml` — Lake build file; `defaultTargets` and `lean_lib` named `NobelDaily`.
- `lean-toolchain` — `leanprover/lean4:v4.37.0-rc1`.
- `.gitignore` — ignores `/.lake`, `*.olean`, `*.ilean`, `lake-manifest.json`.
- `CHANGELOG.md` — bilingual change log (0.1.0 initial entry).

## License

Apache-2.0. This repository is a documentation and formalization-study artifact, not a claim of original discovery or an award prediction.
