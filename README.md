<div align="center">

# Subtext

**Emotional fidelity in AI-generated and localized speech.**<br>
Subtext checks whether a dub or AI voice keeps the emotion of the original, moment by moment, and flags where it drifts for a human reviewer.

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-app-FF4B4B?logo=streamlit&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging%20Face-model-FFD21E?logo=huggingface&logoColor=black) ![Altair](https://img.shields.io/badge/Altair-charts-1f77b4)

<a href="media/subtext-demo.mp4"><img src="media/subtext-demo.gif" alt="Subtext walkthrough: problem, input, verdict, evidence, human review, evaluation, next milestone" width="820"></a>

<sub>Click for the 66-second walkthrough video.</sub>

</div>

---

## Why it matters

The words in a dub can be checked automatically. **Whether it sounds right usually can't**, so teams listen line by line. As AI dubbing and voice generation scale, that listening becomes the bottleneck. Subtext is built to point reviewers to the lines that need a listen.

<img src="images/start.png" alt="Subtext start screen with seven sample pairs and Original and Dub inputs" width="820">

## Who it's for

| | |
|---|---|
| **AI voice and dubbing teams** | Evaluate generated speech for model and product quality |
| **Localization QA reviewers and vendors** | Check dubs before release |
| **Dubbing directors** | Spot-check key scenes (secondary) |

---

## A quick tour

### 1. Get a verdict in one line

<img src="images/verdict_card.png" alt="Verdict card: Fearful → Neutral. The delivery drifts. 2 flags to review." width="820">

Bring two takes, the original and the dub or AI voice. Upload, record, or try a sample pair. Subtext answers the first question a reviewer has: *did it keep the emotion?*

### 2. See where it drifts

<img src="images/moment_card.png" alt="Moment card showing Fearful → Neutral and the dub much quieter than the original" width="820">

Each part of the line shows the emotion of both takes and how loud each one is, in plain words.

<img src="images/delivery.png" alt="Loudness and pitch over time for the original and the dub" width="820">

Loudness and pitch over time, side by side.

### 3. A reviewer decides

<img src="images/review_flags.png" alt="Two flags, one for emotion and one for intensity, each with Approve and Dismiss" width="820">

Every flag has its timestamps and evidence. The reviewer approves or dismisses it, then exports a QA report.

---

## Product decisions

| Decision | Why |
|---|---|
| **A human decides every flag** | Delivery is a creative call. The tool saves listening time; it doesn't approve or reject work. |
| **Emotion and intensity are separate flags** | "Wrong emotion" and "right emotion, wrong size" need different fixes. |
| **Honest language** | "Model confidence" and "perceived delivery", never "what someone feels" or "probability of emotion". |
| **"Needs human judgment" on weak readings** | Reviewers should know when not to trust a reading. |

---

## Does it work?

<img src="images/flag_results.png" alt="Flag results: 91% of real drifts caught, 87% of flags correct, 36% false alarms on matching pairs" width="640">

| Flag check (420 pairs) | Flagged | Not flagged |
|---|---|---|
| Emotion differs (350) | **319** caught | 31 missed |
| Emotion matches (70) | 25 false alarms | **45** correct |

**Precision 92.7%** (319 of 344 flags were real drifts) · **Recall 91.1%** · **False alarm rate 35.7%**

| Emotion reading | Result |
|---|---|
| Dataset 1: 20 clips, 1 speaker | **18 / 20 (90%)** |
| Dataset 2: 95 clips, 12 speakers, 6 emotions | **77 / 95 (81%)** |

<img src="images/confusion_matrix.png" alt="Confusion matrix of acted emotion against Subtext's reading on dataset 2" width="560">

**Takeaway:** when both takes are read correctly, the flag is right 260 times out of 261. Errors come from misreading a single clip, which is why every flag goes to a reviewer.

<details>
<summary><b>How it was measured</b></summary>

Acted speech from public research datasets, where every clip has a known acted emotion.

- **Emotion reading:** does Subtext's reading match the acted emotion?
- **Flags:** the same line by two different speakers, every emotion against every other. A flag should appear when the emotions differ and stay silent when they match.

</details>

## Findings and decisions

| Finding | Decision |
|---|---|
| Fear and sadness are confused at low intensity | Weak readings are marked "needs human judgment" |
| Disgust is the least reliable emotion (7 of 12) | Flags show their confidence so reviewers can weigh them |
| Readings can flip over very short spans | Flags are raised on stable spans, not single moments |
| Browser noise filtering flattens live recordings | Recording keeps natural dynamics and warns when the voice is too weak |

## Limitations

- Acted speech, not real productions, with few speakers.
- These are initial checks, not held-out validation: the flag test pairs reuse the same source clips.
- Intensity flags, real dubs and reviewer time savings are not yet validated.
- Eight emotions, including neutral. No sarcasm, tension or tenderness yet.
- Cross-language tried on English ↔ French sample pairs only.
- No lip sync or comedic timing.

## What's next

- **AI voice evaluation:** compare several AI voices against one original and rank them.
- More languages.
- Scene-level emotional arcs.

## Credits

- Emotion model: **emotion2vec+**, Ma et al. (2023), via FunASR (Alibaba Group), FunASR Model License.
- **RAVDESS**: Livingstone & Russo (2018), PLoS ONE. CC BY-NC-SA 4.0.
- **CREMA-D**: Cao et al. (2014), IEEE Transactions on Affective Computing. ODbL 1.0 / DbCL 1.0.
- **CaFE**: Gournay, Lahaie & Lefebvre (2018), ACM MMSys. CC BY-NC-SA 4.0.

Sample clips are used for non-commercial demonstration only.

---

<div align="center">

Source code is private. Demo and code walkthrough available on request.

</div>
