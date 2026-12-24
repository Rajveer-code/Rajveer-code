<!-- Rajveer-code/Rajveer-code : profile README. Papers, numbers and statuses follow the CV of 2026-12-15. -->
<meta name="google-site-verification" content="ulma8pVtPkxh6YRWcrvCQVg2ka8wKrE75kA-Pf2MDpU" />

<div align="center">

**Rajveer Singh Pall** · B.Tech Computer Science &amp; Business Systems, Gyan Ganga Institute of Technology and Sciences, Jabalpur, India

[Research website](https://rajveer-research.vercel.app/) · [Google Scholar](https://scholar.google.com/citations?user=47CvVCcAAAAJ) · [ORCID 0009-0001-6762-6134](https://orcid.org/0009-0001-6762-6134) · [LinkedIn](https://www.linkedin.com/in/rajveer-singh-pall) · [rajveerpall04@gmail.com](mailto:rajveerpall04@gmail.com)

</div>

<div align="center">
<table>
  <tr>
    <td valign="top"><img src="./avatar-ascii.svg" width="370" alt="ASCII self-portrait"/></td>
    <td valign="top"><img src="./info-card.svg" width="490" alt="Profile summary card"/></td>
  </tr>
</table>
</div>

## Research

**A headline metric can look fine while the deployed system fails.** I study where that gap opens and how to measure it honestly:

- **Populations change.** A diabetes risk model scores AUC 0.794 on its own survey and 0.770 on 1.28M respondents from another.
- **The grader changes.** Replacing only the grader on an LLM leaderboard reverses 17.8% of untied model pairs, although no model's answers changed.
- **The network changes.** Denial-of-service detectors moved to a new network often rank attacks *below* normal traffic.
- **The monitor stays quiet.** Trusting confidence monitors approved an unsafe detector in 15.0% of configurations.

Those last two results are where my work is heading: **AI security**, where an attacker can exploit the same gap.

## Papers

**Published**
- **Comprehensive Evaluation of Machine Learning for Type 2 Diabetes Risk Prediction: Large-Scale External Validation and Fairness Analysis.**
  R. S. Pall, S. Yadav, S. Bhalerao, S. Sahu, R. Ahluwalia, B. Awadhiya. *IEEE CIPHER-2026* (IEEE Xplore).
  [DOI](https://doi.org/10.1109/CIPHER70417.2026.11523789) · [arXiv 2607.16253](https://arxiv.org/abs/2607.16253) · [code](https://github.com/Rajveer-code/diabetes-external-validation)
  NHANES (n = 15,685) → BRFSS (n = 1,285,783): AUC 0.794 → 0.770. The 0.770 is a correction. The two surveys code the same answers differently, which had lowered the printed value to 0.717; a correction has been sent to the proceedings.

**Manuscripts** (sole author)
- **Which Leaderboard Orderings Survive a Change of Grader?** December 2026. [code](https://github.com/Rajveer-code/leaderboard-orderings) · [data](https://huggingface.co/datasets/Rajveer-code/grader-swap-verdicts)
  On the Open LLM Leaderboard's MATH-Hard board (397 models), a 400-response human audit alone certified none of 351 model pairs. Introduces Γ\*, a label-free measure of how much grader error an ordering can withstand: on three current leaderboards, none of the 1,461 pairs with Γ\* above 2 was reversed.
- **Confidently Wrong: Ranking Inversion in Cross-Network Denial-of-Service Detection.** October 2026. [manuscript and code](https://github.com/Rajveer-code/ddos-xdomain-paper)
  Detectors that were nearly perfect on their own network scored below AUC 0.5 in 108 of 240 tests on another. Ten labelled flows from the new network raised median macro-F1 from 0.39 to 0.73.
- **A Shift Alarm Is Not a Safety Certificate: Recall Certification for Cross-Testbed Intrusion Detectors.** October 2026. [manuscript and code](https://github.com/Rajveer-code/ddos-xdomain-paper/tree/main/research-opportunities/p1)
  Under a constrained attacker, both confidence monitors stayed silent in 74 of the 145 configurations where most attacks were missed. Auditing ten known attack flows approved an unsafe detector in 0.03% of simulated audits.

**Preprints** (sole author)
- **Scoring-Rule Sensitivity in LLM Evaluation: Evidence from Indian Financial Regulatory Text.** [arXiv 2604.19298](https://arxiv.org/abs/2604.19298) (v3, October 2026) · [code](https://github.com/Rajveer-code/IndiaFinBench) · [dataset](https://huggingface.co/datasets/Rajveer-code/IndiaFinBench) · [demo](https://huggingface.co/spaces/Rajveer-code/IndiaFinBench)
  Builds IndiaFinBench, 406 expert-annotated questions. The same answers from 12 LLMs, scored by strict matching and by an LLM judge, gave rankings with no positive correlation (Spearman ρ = −0.273, p = 0.39).
- **Persistent Racial Disparities in U.S. Mortgage Approval: Evidence from 42 Million Applications, 2020–2024.** [SSRN 6334459](https://ssrn.com/abstract=6334459) · [code](https://github.com/Rajveer-code/hmda-racial-disparities)
  Documents a 14.95-point Black–White approval gap and bounds how much unobserved factors could explain.

## Software and data

| | |
|---|---|
| [`fairscope`](https://github.com/Rajveer-code/fairscope) | Subgroup-stratified, calibration-aware fairness auditing for ML models · [PyPI](https://pypi.org/project/fairscope/) |
| [`leaderboard-orderings`](https://github.com/Rajveer-code/leaderboard-orderings) | Grader-swap measurements, human labels and Γ\* code for LLM leaderboards |
| [`trustshift`](https://github.com/Rajveer-code/trustshift) | Four-domain deployment-shift audit: prediction files, result tables, one script per table · [HF dataset](https://huggingface.co/datasets/Rajveer-code/trustshift) |
| [lm-evaluation-harness #4007](https://github.com/EleutherAI/lm-evaluation-harness/issues/4007) | Upstream census: 2,936 of 4,524 generative tasks score an unparseable response as a wrong answer |
| [`sih-2026-bordershield`](https://github.com/Rajveer-code/sih-2026-bordershield) | Smart India Hackathon 2026 team entry: document and identity screening console |

## Service

Reviewer, W-NUT 2026 and FinNLP 2026 (both workshops at EMNLP 2026).
