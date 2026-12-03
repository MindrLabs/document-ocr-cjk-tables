[English](README.md) · [한국어](README.ko.md) · [中文](README.zh-cn.md)

# document-ocr-cjk-tables

This report measures how accurately local OCR models read Korean, Japanese, and Chinese documents and their tables. Give it a page image and it returns the body text as Markdown and the tables as HTML.

**† marks a value with fewer than 10 source pages, which is hard to draw conclusions from.** It covers the Japanese tables (9 pages), Korean tables (8 pages), and oblique photos (8 pages) in MDPBench. Rankings and differences marked † are what we observed, and we did not judge one model better than another from them.

- **Six models compared**: PaddleOCR-VL-1.6, MonkeyOCRv2-B, MinerU2.5-Pro, dots.mocr, Granite Docling V2, Qianfan-OCR
- **Measured on Japanese only**: Sarashina2.2-OCR
- **Can be started from this repository**: PaddleOCR-VL-1.6. For the others we include measurement results only.

![Uploading a page image with a table in the gradio interface and getting Markdown and an HTML table back](docs/images/shared/ocr-webui-demo.gif)

A real-time recording of PaddleOCR-VL-1.6 (RTX 4090) reading a Japanese synthetic table (the server was already running). The table was transcribed as is, but "単位" above it was written as simplified Chinese "单位".

## Summary

**If people cannot check every result, choose PaddleOCR-VL-1.6.** Mean table scores do not separate it from MonkeyOCRv2-B and MinerU2.5-Pro, so we chose by type of failure after seeing the results ([Recommendations](#recommendations)).

All six models transcribe clean tables almost exactly (TEDS 0.95\~1.00). On real documents, problems appear that the score alone does not show.

**Numbers can be wrong even when the score is high.** On one synthetic Chinese table, MonkeyOCRv2-B cut the last digit in 30 cells (`70,970` → `70,97`), and the TEDS was 0.949.

**Tables that should not exist do not show up in the mean.** MinerU2.5-Pro, which has the highest mean, wrote 99 tables with no match in the ground truth. Counting them as 0 turns 0.855 into 0.656.

**Photo orientation matters a great deal.** For PaddleOCR-VL-1.6, tables in rotated photos fall to 0.38 and return to 0.86 with orientation classification and unwarping on.

| When | Model | Evidence |
| --- | --- | --- |
| Digital tables (Chinese) | MinerU2.5-Pro or PaddleOCR-VL-1.6 | Score difference not confirmed (PaddleOCR-VL-1.6 if you extract only the tables) |
| Digital tables (Korean†, Japanese†) | Undecided (MinerU2.5-Pro for now) | Highest mean, but few source pages |
| Photos taken rotated or at an angle | PaddleOCR-VL-1.6 (orientation classification and unwarping on) | Tables in rotated photos 0.38 → 0.86 (orientation preprocessing measured only for this model; oblique photos are †) |
| Photos taken upright | Undecided | The three block-based models score 0.84\~0.86¹ |
| Little GPU memory | Minimum requirement not measured | See [usage by setting](#gpu-memory) |
| Mac only, no GPU | Granite Docling V2 (MLX) | 46 s per page on clean digital documents (no Mac launcher in this repository) |

¹ MinerU2.5-Pro has different [EXIF conditions](#how-we-ran-it).

We do not recommend dots.mocr and Sarashina2.2-OCR for extracting tables from whole pages, or Qianfan-OCR for photos. The reasons are in the [model notes](#model-notes-and-conditions-of-use).

The three block-based models are PaddleOCR-VL-1.6, MonkeyOCRv2-B, and MinerU2.5-Pro, which find the layout and then read block by block. The others generate the whole page at once.

<details>
<summary>Terms</summary>

- **TEDS**: How closely the output table matches the ground-truth table, in cell structure and in text. 1 is an exact match.
- **Digital / photographed**: The source page image / a phone photo of the same page. The photo drop is the TEDS difference between the two.
- **The interval includes 0**: A difference was not confirmed. It does not mean the two models are the same.

</details>

## Quick start

### Install and run

You need Linux x86_64, an NVIDIA GPU, and [uv](https://docs.astral.sh/uv/). We measured on an RTX 4090 (24 GB) with a CUDA 12.9 driver.

Install [model-compose](https://github.com/hanyeol/model-compose):

```bash
uv pip install "model-compose==0.4.125" pillow
```

Or with pip:

```bash
pip install "model-compose==0.4.125" pillow
```

Clone this repository:

```bash
git clone https://github.com/MindrLabs/document-ocr-cjk-tables
cd document-ocr-cjk-tables
```

Run it:

```bash
model-compose up
```

The first run installs PaddleOCR and vLLM into the uv cache and downloads the weights (about 2.1 GB).

We did not measure the speed and memory of this setup. The PaddleOCR-VL-1.6 values in this report come from calling the Python pipeline directly ([How we ran it](#how-we-ran-it)).

The API is at http://localhost:8090/api and the Gradio UI at http://localhost:8093. It uses ports 8090\~8094. For how to send a page image, see [Reading a page](#reading-a-page).

### Reading a page

In the Gradio UI, upload one page image and press `Run Workflow`. With the API, call it like this:

```bash
curl localhost:8090/api/workflows/runs \
  -F workflow_id=recognize-page -F wait_for_completion=true -F output_only=true \
  -F "input.image=@page.png;type=application/octet-stream"
```

The body text comes back as Markdown, with tables as HTML inside it. For pages taken rotated or at an angle, check `straighten` in Gradio, or call the API like this:

```bash
curl localhost:8090/api/workflows/runs \
  -F workflow_id=recognize-page -F wait_for_completion=true -F output_only=true \
  -F input.straighten=true \
  -F "input.image=@page.png;type=application/octet-stream"
```

Input phone photos as PNGs rotated to the right orientation. The service saves the image again, which recompresses JPEGs and discards the EXIF orientation.

## Recommendations

### If you pick only one, PaddleOCR-VL-1.6

If people cannot check every result, choose PaddleOCR-VL-1.6. It was not chosen on table scores. Mean TEDS on real documents is 0.847 for PaddleOCR-VL-1.6, 0.845 for MonkeyOCRv2-B, and 0.855 for MinerU2.5-Pro, and the intervals for all three pairs include 0. The criteria below were chosen after seeing the results.

Repetition separates it from MonkeyOCRv2-B. Pages that repeat a phrase of 12 characters or fewer more than thirty times in a row number 4 against 21 of 222 (interval of the difference 5\~30 pages). Unmatched tables and wrong values do not separate the two.

Unmatched tables and wrong values separate it from MinerU2.5-Pro. Unmatched tables are 11 against 99 and wrong numeric cells 1.1% against 2.9%, and both intervals exclude 0. Unmatched tables include pieces of one ground-truth table that was written in parts.

PaddleOCR-VL-1.6 is also the only one we measured with the step that turns photos upright. With preprocessing on, its mean on photos is 0.870, 0.09 above the other two (the intervals exclude 0). The difference comes from rotated photos, so it may shrink if orientation classification is added to the other models.

If there are no photos, exam papers, or newspapers, MinerU2.5-Pro is an equal candidate.

| Criterion | PaddleOCR-VL-1.6 | MonkeyOCRv2-B | MinerU2.5-Pro |
| :---: | --- | --- | --- |
| Pages that repeat the same phrase (222 MDPBench pages) | 4 | 21 | 9 (short repeats) |
| Unmatched output tables (real documents) | 11 | 19 (14 are pieces of split tables) | 99 |
| Numeric cells with a wrong value | 1.1% | 1.2% | 2.9% |
| TEDS on 177 photo tables | 0.77, orientation and unwarping on 0.87 | 0.78 (own unwarping on) | 0.78 |
| TEDS on 29 tables in rotated photos | 0.40, orientation and unwarping on 0.86 | 0.48 | 0.57 |
| Ground-truth tables with TEDS 0 (327) | 23 | 19 | 14 |
| Exact-match tables (327) | 109 | 114 | 127 |
| Measured peak GPU memory (RTX 4090) | 14.5 GB, orientation and unwarping on 20.4 GB | 23.4 GB | 9.5 GB |
| Processing time per page (requests in flight) | 0.78 s (16) | 0.73 s (8) | 0.72 s (8) |

"Orientation and unwarping on" values in the table are from the preprocessing experiment, and the rest are from the main measurement. The difference from MinerU2.5-Pro in repeated pages was not confirmed. MinerU2.5-Pro's photos have different [EXIF conditions](#how-we-ran-it), and MonkeyOCRv2-B has 5 unmatched tables without split pieces.

#### Where PaddleOCR-VL-1.6 is behind

- Its share of exact-match tables is 0.073 below MinerU2.5-Pro (interval 0.024\~0.124).
- It has the most tables scoring 0 of the three. The interval for the difference from MinerU2.5-Pro ends at 0, and the difference from MonkeyOCRv2-B was not confirmed.
- MonkeyOCRv2-B has the lower CER in five of six groups, and MinerU2.5-Pro is better on Korean and Chinese digital text.
- Its Korean digital tables† were observed at 0.902, the lowest of the six models (8 source pages).

#### What to do when using it

- It writes `△` as a formula, so replace it in post-processing.
- For Korean tables, add a check for the unit line. A missing line cannot be recovered from the output alone.
- Check whether Japanese `単位` comes out as `单位`.
- Set orientation classification and unwarping per request with `straighten`, following the [rule for photos](#how-much-do-scores-drop-on-photographed-pages).

Turning `straighten` on raises GPU memory from 14.5 GB to 20.4 GB and time per page from 0.92 s to 1.03 s (222 pages). On this data, tables in upright Korean photos† were observed 0.045 lower (interval 0.002\~0.109).

### Model notes and conditions of use

The three block-based models output tables with `<td>` only. If you need header cells marked, post-processing is needed.

- **MinerU2.5-Pro**: Strong on digital text and tables. It wraps body text in exam papers and newspapers as tables, so if you extract only the tables, choose another model or filter out unmatched tables. Rotate phone photos to their EXIF orientation before input.
- **MonkeyOCRv2-B**: Its table scores are close to PaddleOCR-VL-1.6, but it repeats more. It used 23.4 GB of GPU memory in the measured setup (vLLM ratio 0.5, 8 concurrent pages).
- **Qianfan-OCR**: Broadly similar to the three block-based models on Korean and Chinese digital pages, but on some pages it repeats the same phrase thousands of times. We do not recommend it for photos, especially Japanese photos (tables† 0.210). It uses `<th>` in only 66 of 434 tables.
- **dots.mocr**: 50 of 236 MDPBench tables score 0. It suits clean images with a single table (synthetic tables 0.987). It sometimes merges several tables into one, and it wrote no table on 16 of the 136 MDPBench pages with ground-truth tables (Qianfan-OCR 22). It uses `<th>` in more than half.
- **Granite Docling V2**: It marks most header cells with `<th>`. It suits clean digital tables and scores lower on real layouts (MDPBench 0.613, OmniDocBench 0.829). Merged cells in tables without rules need post-processing, and an unescaped `&` can make a whole page unreadable (1 of 426 pages).
- **Sarashina2.2-OCR**: It reads Japanese digital text about as well as the other models but is weak on tables (digital† 0.345). It reads one page at a time and takes 21.0 s per page. It uses `<th>` in most synthetic tables and in 28 of 98 real-document tables.

## Results

We scored 327 real-document tables (236 from MDPBench, 91 from OmniDocBench) and 144 synthetic tables. Each condition was run once, and the data and criteria are in [Method](#method). MinerU2.5-Pro's photos have different [EXIF conditions](#how-we-ran-it).

### Model comparison

#### How does each model score

![Grid of table TEDS for seven models by group. The synthetic table cells are all dark, and the Japanese and photo cells are light](docs/images/en/teds-grid.png)

Figure 1 (RTX 4090): Mean table TEDS by model (rows) and data group (columns); darker is higher. "ZH (Omni)" is OmniDocBench, and the other real documents are MDPBench. Orientation classification and unwarping are off for PaddleOCR-VL-1.6, and MonkeyOCRv2-B's own unwarping is on as its default.

| Model | Korean (60) | Japanese (48) | Chinese (219) | Processing time per page (s, RTX 4090) | Peak GPU memory (GB) | License |
| :---: | --- | --- | --- | --- | --- | --- |
| PaddleOCR-VL-1.6 (0.9B) | 0.881 | 0.618 | 0.889 | 0.78 | 14.5 | Apache-2.0 |
| MonkeyOCRv2-B (0.7B) | 0.888 | 0.597 | 0.887 | 0.73 | 23.4 | Apache-2.0 |
| MinerU2.5-Pro (1.2B) | 0.857 | 0.699 | 0.888 | 0.72 | 9.5 | Apache-2.0 (weights) |
| dots.mocr (3B) | 0.811 | 0.497 | 0.797 | 4.98 | 23.2 (preallocated) | MIT + use restrictions |
| Granite Docling V2 (2B) | 0.696 | 0.481 | 0.709 | 10.6 (one page at a time) | 7.3 | Apache-2.0 |
| Qianfan-OCR (4B) | 0.810 | 0.277 | 0.835 | 6.98 | 21.9 (preallocated) | Apache-2.0 |
| Sarashina2.2-OCR (3B), Japanese only | — | 0.323 | — | 21.0 (one page at a time) | 10.0 | MIT |

- **Table TEDS**: The mean over digital pages and photos of real documents; parentheses give the number of ground-truth tables. Documents and the share of photos differ by language, so columns are not compared with each other.
- **Processing time**: Throughput, the total time for 679 pages divided by the number of pages, not the response time of one page. It includes 253 pages of a Korean table benchmark whose scores are not reported.
- **GPU memory**: The maximum in the measured setup, not the minimum requirement. The vLLM preallocation ratio is 0.5 for PaddleOCR-VL-1.6 and MonkeyOCRv2-B, 0.25 for MinerU2.5-Pro, and 0.9 for dots.mocr and Qianfan-OCR. Other models in the pipeline add to it.

<details>
<summary>Table scores by data set</summary>

Table TEDS split by dataset.

| Model | Synthetic tables (144) | OmniDocBench Chinese (91) | MDPBench (236) | of which MDPBench digital (59) |
| :---: | --- | --- | --- | --- |
| PaddleOCR-VL-1.6 | 0.980 | 0.955 | 0.806 | 0.916 |
| MonkeyOCRv2-B | 0.993 | 0.917 | 0.817 | 0.914 |
| MinerU2.5-Pro | 0.972 | 0.948 | 0.819 | 0.949 |
| dots.mocr | 0.987 | 0.935 | 0.686 | 0.789 |
| Granite Docling V2 | 0.974 | 0.829 | 0.613 | 0.790 |
| Qianfan-OCR | 0.977 | 0.942 | 0.674 | 0.850 |

</details>

#### Where do the models differ?

On real documents the three block-based models hardly differ. Granite Docling V2, Qianfan-OCR, and dots.mocr are lower in some groups.

Of 168 pair-and-group comparisons on the same ground-truth tables, we counted only the 33 that meet three conditions as differences: the 95% interval excludes 0, the difference is 0.02 or more, and there are 10 or more source pages. 0.02 was set for readability, and these are exploratory results with no correction for multiple comparisons.

Among the three block-based models, the only confirmed difference on real documents is 0.031 between MinerU2.5-Pro and MonkeyOCRv2-B on Chinese digital pages.

The most clearly lower model is Granite Docling V2. It is below the three block-based models by 0.21\~0.25 on Chinese MDPBench and 0.09\~0.13 on OmniDocBench. On OmniDocBench it is also 0.106 below dots.mocr and 0.113 below Qianfan-OCR.

However, one financial report (`zh-financialpaper-44`) sways the results. Without it, Granite Docling V2's gap shrinks to 0.12\~0.16 on Chinese digital pages and 0.12\~0.18 on photos, and the difference from PaddleOCR-VL-1.6 on photos is not confirmed. dots.mocr is also 0.166 below MinerU2.5-Pro on Chinese digital pages, but without this report it is 0.950 vs 0.979. On photos dots.mocr is 0.14\~0.18 below the three models, but the intervals include 0.

Qianfan-OCR is 0.10\~0.14 below the three block-based models on Chinese photos and 0.041 below MinerU2.5-Pro on Chinese digital pages. On Japanese photos† the gap is 0.19\~0.44. Sarashina2.2-OCR is 0.02\~0.03 below the three block-based models and dots.mocr on synthetic Japanese tables, and on real documents† it is below every other model except Qianfan-OCR on photos.

The differences on synthetic Korean tables (0.03\~0.04) disappear once the `△` notation is matched ([clean tables](#do-clean-tables-come-through-in-all-three-languages)).

<details>
<summary>Numbers: differences paired on the same tables</summary>

P is PaddleOCR-VL-1.6, M is MonkeyOCRv2-B, U is MinerU2.5-Pro, and D is dots.mocr. Values are the mean TEDS difference, first model − second model, and bold values are differences that meet the criteria above. Parentheses give the number of source pages (source documents for OmniDocBench). All results are from the RTX 4090, scored without replacing `△`.

| Group | Pairs (sources) | U − P | U − M | D − P | D − M | D − U | M − P |
| :---: | --- | --- | --- | --- | --- | --- | --- |
| MDPBench Japanese | 12 (9) | +0.062† | +0.063† | −0.230† | −0.229† | −0.292† | −0.001† |
| MDPBench Japanese photos | 36 (9) | +0.088† | +0.116† | −0.084† | −0.057† | −0.172† | −0.027† |
| MDPBench Korean | 15 (8) | +0.074† | +0.021† | +0.031† | −0.021† | −0.042† | +0.052† |
| MDPBench Korean photos | 45 (8) | −0.057† | −0.050† | −0.104† | −0.096† | −0.047† | −0.008† |
| MDPBench Chinese | 32 (17) | +0.003 | **+0.031** | −0.163 | −0.135 | **−0.166** | −0.028 |
| MDPBench Chinese photos | 96 (17) | +0.004 | −0.037 | −0.137 | −0.178 | −0.141 | +0.041 |
| OmniDocBench Chinese | 91 (55) | −0.006 | +0.031 | −0.019 | +0.018 | −0.013 | −0.037 |
| Synthetic Japanese | 48 (48) | −0.010 | −0.012 | −0.007 | −0.010 | +0.002 | +0.002 |
| Synthetic Korean | 48 (48) | −0.005 | **−0.040** | **+0.034** | −0.001 | **+0.039** | **+0.035** |
| Synthetic Chinese | 48 (48) | −0.008 | −0.010 | −0.005 | −0.007 | +0.003 | +0.002 |

G is Granite Docling V2. The table on the 1 Japanese photographed page for which Granite Docling V2 produced no output is left out of the pairs (36 → 35).

| Group | Pairs (sources) | G − P | G − M | G − U | G − D |
| :---: | --- | --- | --- | --- | --- |
| MDPBench Japanese | 12 (9) | −0.026† | −0.026† | −0.088† | +0.204† |
| MDPBench Japanese photos | 35 (9) | −0.174† | −0.150† | −0.269† | −0.092† |
| MDPBench Korean | 15 (8) | +0.040† | −0.012† | −0.033† | +0.009† |
| MDPBench Korean photos | 45 (8) | −0.260† | −0.252† | −0.202† | −0.156† |
| MDPBench Chinese | 32 (17) | **−0.241** | **−0.214** | **−0.244** | −0.079 |
| MDPBench Chinese photos | 96 (17) | **−0.210** | **−0.251** | **−0.214** | **−0.073** |
| OmniDocBench Chinese | 91 (55) | **−0.126** | **−0.088** | **−0.119** | **−0.106** |
| Synthetic Japanese | 48 (48) | −0.014 | −0.016 | −0.004 | −0.006 |
| Synthetic Korean | 48 (48) | +0.016 | −0.020 | **+0.020** | −0.019 |
| Synthetic Chinese | 48 (48) | −0.020 | **−0.021** | −0.011 | −0.014 |

S is Sarashina2.2-OCR (Japanese only). There are 35 photo pairs with Granite Docling V2.

| Group | Pairs (sources) | S − P | S − M | S − U | S − D | S − G |
| :---: | --- | --- | --- | --- | --- | --- |
| MDPBench Japanese | 12 (9) | −0.429† | −0.428† | −0.491† | −0.199† | −0.403† |
| MDPBench Japanese photos | 36 (9) | −0.250† | −0.223† | −0.338† | −0.166† | −0.083† |
| Synthetic Japanese | 48 (48) | **−0.031** | **−0.033** | **−0.022** | **−0.024** | −0.018 |

Q is Qianfan-OCR. There are 35 Japanese photo pairs with Granite Docling V2.

| Group | Pairs (sources) | Q − P | Q − M | Q − U | Q − D | Q − G | Q − S |
| :---: | --- | --- | --- | --- | --- | --- | --- |
| MDPBench Japanese | 12 (9) | −0.295† | −0.294† | −0.357† | −0.065† | −0.269† | +0.134† |
| MDPBench Japanese photos | 36 (9) | −0.356† | −0.328† | −0.444† | −0.272† | −0.187† | −0.106† |
| MDPBench Korean | 15 (8) | +0.057† | +0.005† | −0.017† | +0.026† | +0.016† |  |
| MDPBench Korean photos | 45 (8) | −0.113† | −0.106† | −0.056† | −0.009† | +0.146† |  |
| MDPBench Chinese | 32 (17) | −0.037 | −0.010 | **−0.041** | +0.125 | **+0.204** |  |
| MDPBench Chinese photos | 96 (17) | **−0.099** | **−0.140** | **−0.103** | +0.038 | +0.112 |  |
| OmniDocBench Chinese | 91 (55) | −0.013 | +0.024 | −0.007 | +0.006 | **+0.113** |  |
| Synthetic Japanese | 48 (48) | −0.011 | −0.014 | −0.002 | −0.004 | +0.002 | +0.020 |
| Synthetic Korean | 48 (48) | **+0.026** | −0.010 | **+0.030** | −0.009 | +0.010 |  |
| Synthetic Chinese | 48 (48) | **−0.022** | **−0.023** | −0.013 | −0.017 | −0.002 |  |

</details>

### Accuracy by condition

#### Do clean tables come through in all three languages?

![Korean, Japanese, and Chinese synthetic table pages and the tables transcribed by four models](docs/images/en/synth-tables.jpg)

Figure 2 (RTX 4090): The top row is synthetic tables without rules, with two header rows and merged cells. The four rows below are the output of PaddleOCR-VL-1.6, MonkeyOCRv2-B, MinerU2.5-Pro, and Granite Docling V2. Cells inside the table that differ from the ground truth are colored. All numbers were right; the errors were cells where `△` was written as a formula and merged cells spanning several rows.

Yes. On 144 synthetic tables, TEDS for every language is 0.947 or higher for all six models. However, synthetic tables have a white background, no tilt or noise, and one table per page, so they are easier than real documents.

Tables without rules are the hardest. The six models score 0.93\~0.98, and the lowest, Granite Docling V2 (0.933), splits the merged cells on the left row by row.

What lowers the Korean scores is mostly `△`. On 48 pages, PaddleOCR-VL-1.6 wrote it as `\triangle` or `\Delta` on 46 and MinerU2.5-Pro on 45. Rescored with these replaced by `△`, they go 0.951 → 0.993 and 0.947 → 0.989, and the differences from MonkeyOCRv2-B and dots.mocr are not confirmed.

TEDS does not catch the unit line outside the table. PaddleOCR-VL-1.6 dropped it on all 16 Korean pages without rules, and MonkeyOCRv2-B damaged it on 7 Korean pages. In Japanese, four models wrote `単位` as `单位` on 46\~48 of 48 pages.

<details>
<summary>Details: merged cells, unit lines, notes</summary>

Of the 168 merged body cells in tables without rules, the number written as one cell spanning several rows and covering the same rows as the ground truth.

| PaddleOCR-VL-1.6 | MonkeyOCRv2-B | MinerU2.5-Pro | dots.mocr | Qianfan-OCR | Granite Docling V2 |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 110 | 103 | 34 | 10 | 8 | 1 |

Ignoring which rows are covered, it is 12 for Granite Docling V2, 78 for MinerU2.5-Pro, and 157 or more for the other four models.

- In the two kinds with rules, all 168 each were written as one cell spanning several rows. Horizontal merges in the header were all right except in one table by Granite Docling V2.
- Except for 3 of the 144 tables, all of Granite Docling V2's lost score came from structure. Without the responses before conversion, we could not confirm whether the model or the conversion split the merged cells. In Korean, 57% came from merged cells in tables without rules and the rest from tables without merges. On four long tables it wrote one extra column that does not exist.
- PaddleOCR-VL-1.6 did not drop the unit line on the 32 Korean pages with rules, and dropped it on 2 Japanese pages. Rerunning one Korean page without rules showed no layout block for the unit line. The cause on the remaining pages was not checked. It was missing on the same 16 pages on the DGX Spark.
- MonkeyOCRv2-B's 7 Korean pages are 1 missing, 3 with the beginning cut off, and 3 replaced by English sentences not in the source. MinerU2.5-Pro, dots.mocr, Granite Docling V2, and Qianfan-OCR dropped the line on no page.
- Pages with `単位` changed number 46 for PaddleOCR-VL-1.6, 47 for MonkeyOCRv2-B, and 48 for MinerU2.5-Pro and Qianfan-OCR. Real Japanese tables also have cells with `増` written as `增` (many in PaddleOCR-VL-1.6 and MonkeyOCRv2-B) and `費` as `费` (PaddleOCR-VL-1.6, MinerU2.5-Pro).
- The note below the table was dropped by Granite Docling V2 on 18 Korean and 13 Chinese pages, and by MonkeyOCRv2-B on 1 Chinese page.

</details>

<details>
<summary>Numbers: synthetic table TEDS</summary>

TEDS / TEDS-S.

| Model | Korean (48) | Japanese (48) | Chinese (48) | All rules (48) | Horizontal rules only (48) | No rules (48) |
| :---: | --- | --- | --- | --- | --- | --- |
| PaddleOCR-VL-1.6 | 0.951 / 0.994 | 0.994 / 0.997 | 0.994 / 0.996 | 0.986 / 1.000 | 0.985 / 1.000 | 0.968 / 0.987 |
| MonkeyOCRv2-B | 0.987 / 0.989 | 0.996 / 0.996 | 0.996 / 0.997 | 1.000 / 1.000 | 0.998 / 0.999 | 0.981 / 0.983 |
| MinerU2.5-Pro | 0.947 / 0.991 | 0.984 / 0.991 | 0.986 / 0.986 | 0.983 / 1.000 | 0.984 / 1.000 | 0.950 / 0.967 |
| dots.mocr | 0.986 / 0.988 | 0.986 / 0.988 | 0.989 / 0.991 | 1.000 / 1.000 | 1.000 / 1.000 | 0.961 / 0.967 |
| Granite Docling V2 | 0.967 / 0.967 | 0.980 / 0.980 | 0.975 / 0.975 | 1.000 / 1.000 | 0.989 / 0.989 | 0.933 / 0.933 |
| Qianfan-OCR | 0.977 / 0.981 | 0.982 / 0.990 | 0.973 / 0.989 | 0.995 / 1.000 | 0.983 / 0.993 | 0.953 / 0.968 |
| Sarashina2.2-OCR (Japanese only) | — | 0.962 / 0.964 | — | — | — | — |

RTX 4090. For each language we combined 1- and 2-level headers, 3 rule styles, with and without merges, and short (12\~15 rows) and long (30 rows) tables.

</details>

#### How do text and tables in real documents differ by language?

Korean and Chinese text is mostly read well, but Japanese is weak. Character recall on digital pages is 0.91\~0.97 for Korean and Chinese and 0.83\~0.86 for Japanese ([what the metrics mean](#scoring-and-judging-differences)).

On digital pages, MinerU2.5-Pro has the lowest CER in Korean (0.060) and Chinese (0.084) and dots.mocr in Japanese (0.185), and raw CER agrees. However, MinerU2.5-Pro has the lowest recall on Korean photos, 0.732, which is partly an effect of not applying EXIF orientation ([EXIF conditions](#how-we-ran-it)).

For tables, Japanese† is 0.48\~0.84 for the six models and 0.34 for Sarashina2.2-OCR. Only Granite Docling V2 is lower in Chinese (0.735) than in Japanese† (0.747).

PaddleOCR-VL-1.6 and MonkeyOCRv2-B differ by metric. PaddleOCR-VL-1.6 has the higher precision in all six groups, and MonkeyOCRv2-B the lower CER in five. Most of the precision difference comes from MonkeyOCRv2-B's repetition.

<details>
<summary>Details: repetition, EXIF, results by model</summary>

- **Repetition**: Of 222 pages, those that repeat a phrase of 12 characters or fewer more than thirty times in a row number 21 for MonkeyOCRv2-B (9 digital, 12 photos) and 4 for PaddleOCR-VL-1.6 (all photos). MinerU2.5-Pro has 9, with short repetitions. The reason was not checked. PaddleOCR-VL-1.6's precision is 0.056 higher on average (interval 0.020\~0.097). Without these pages it is 0.955 vs 0.944, and also without pages more than twice as long as the ground truth (191 pages), 0.965 vs 0.963.
- **Recall**: On digital pages PaddleOCR-VL-1.6 is 0.015 above MonkeyOCRv2-B (interval 0.003\~0.028). On photos MonkeyOCRv2-B is higher, but the interval includes 0.
- **Raw CER**: The groups where MonkeyOCRv2-B is below PaddleOCR-VL-1.6 go from five to four, with the order reversed on Japanese digital pages.
- **EXIF**: MinerU2.5-Pro's recall on Korean photos is 0.692 on the 18 with the tag and 0.851 on the other 6. The documents differ, so the two values cannot be compared directly. For the other models, recall on the 18 was not lower than on the rest.
- **Qianfan-OCR**: Its recall on Korean and Chinese digital pages (0.916, 0.922) is 0.05\~0.06 below MinerU2.5-Pro and 0.01 below PaddleOCR-VL-1.6. In Japanese it is the lowest, at 0.828 digital and 0.544 on photos, and its precision on photos is also 0.585.
- **Repetition in Qianfan-OCR**: 33 of 426 pages generated for more than 300 s, mostly repetition (11/27 Japanese photos, 13/51 Chinese photos, 1 Korean photo, 8 digital pages). The finish reason was not stored. Table TEDS without these pages is as follows. Repetition alone does not explain the Japanese photos.

| Group | Qianfan-OCR (before → after removal) | PaddleOCR-VL-1.6 (after removal) | MinerU2.5-Pro (after removal) |
| :---: | --- | --- | --- |
| Japanese digital† | 0.479 → 0.638 | 0.707 | 0.783 |
| Japanese photos† | 0.210 → 0.360 | 0.590 | 0.736 |
| Chinese photos | 0.698 → 0.813 | 0.879 | 0.876 |

- **Sarashina2.2-OCR**: Its Japanese character recall is 0.860 on digital pages (0.845\~0.862 for the other models except Qianfan-OCR) and 0.722 on photos. On digital newspapers and textbooks it wrote only figure coordinates in place of tables, which gave 4 of its 5 tables scoring 0, and it merged two tables in a financial report into one. Without the tables scoring 0, photos are still 0.421.
- **Granite Docling V2**: One Japanese magazine photo has no result. The model did not escape the `&` in `R&D`, so docling-core could not read the output (DocLang XML). The one ground-truth table on that page was scored 0.

</details>

<details>
<summary>Numbers: MDPBench body text and tables</summary>

Characters: recall / precision / median CER.

| Model | Korean digital (40) | Korean photos (24) | Japanese digital (40) | Japanese photos (27) | Chinese digital (40) | Chinese photos (51) |
| :---: | --- | --- | --- | --- | --- | --- |
| PaddleOCR-VL-1.6 | 0.930 / 0.979 / 0.089 | 0.877 / 0.958 / 0.170 | 0.862 / 0.917 / 0.300 | 0.788 / 0.897 / 0.338 | 0.933 / 0.930 / 0.154 | 0.875 / 0.930 / 0.196 |
| MonkeyOCRv2-B | 0.923 / 0.948 / 0.070 | 0.897 / 0.902 / 0.151 | 0.845 / 0.874 / 0.280 | 0.788 / 0.815 / 0.345 | 0.911 / 0.884 / 0.142 | 0.916 / 0.853 / 0.172 |
| MinerU2.5-Pro | 0.973 / 0.975 / 0.060 | 0.732 / 0.851 / 0.348 | 0.854 / 0.893 / 0.285 | 0.760 / 0.838 / 0.375 | 0.974 / 0.935 / 0.084 | 0.894 / 0.893 / 0.250 |
| dots.mocr | 0.907 / 0.980 / 0.071 | 0.910 / 0.944 / 0.160 | 0.857 / 0.933 / 0.185 | 0.759 / 0.974 / 0.338 | 0.909 / 0.938 / 0.124 | 0.838 / 0.943 / 0.262 |
| Granite Docling V2 | 0.915 / 0.983 / 0.065 | 0.772 / 0.920 / 0.350 | 0.862 / 0.932 / 0.285 | 0.755 / 0.939 / 0.422 (26 pages) | 0.913 / 0.935 / 0.171 | 0.812 / 0.894 / 0.382 |
| Qianfan-OCR | 0.916 / 0.959 / 0.082 | 0.834 / 0.931 / 0.174 | 0.828 / 0.818 / 0.348 | 0.544 / 0.585 / 0.658 | 0.922 / 0.901 / 0.161 | 0.785 / 0.730 / 0.210 |
| Sarashina2.2-OCR (Japanese only) | — | — | 0.860 / 0.920 / 0.207 | 0.722 / 0.807 / 0.559 | — | — |

Median strict CER. The number of characters in the denominator differs, so it can be lower than normalized CER.

| Model | Korean digital | Korean photos | Japanese digital | Japanese photos | Chinese digital | Chinese photos |
| :---: | --- | --- | --- | --- | --- | --- |
| PaddleOCR-VL-1.6 | 0.091 | 0.165 | 0.267 | 0.361 | 0.173 | 0.213 |
| MonkeyOCRv2-B | 0.072 | 0.154 | 0.276 | 0.363 | 0.153 | 0.157 |
| MinerU2.5-Pro | 0.069 | 0.378 | 0.224 | 0.401 | 0.124 | 0.263 |
| dots.mocr | 0.071 | 0.166 | 0.197 | 0.339 | 0.148 | 0.324 |
| Granite Docling V2 | 0.075 | 0.367 | 0.319 | 0.435 | 0.193 | 0.393 |
| Qianfan-OCR | 0.084 | 0.169 | 0.352 | 0.597 | 0.177 | 0.218 |
| Sarashina2.2-OCR (Japanese only) | — | — | 0.219 | 0.587 | — | — |

Tables: TEDS / TEDS-S.

| Model | Korean digital (15†) | Korean photos (45†) | Japanese digital (12†) | Japanese photos (36†) | Chinese digital (32) | Chinese photos (96) | OmniDocBench Chinese (91) |
| :---: | --- | --- | --- | --- | --- | --- | --- |
| PaddleOCR-VL-1.6 | 0.902 / 0.934 | 0.874 / 0.896 | 0.774 / 0.810 | 0.566 / 0.643 | 0.976 / 0.991 | 0.797 / 0.818 | 0.955 / 0.975 |
| MonkeyOCRv2-B | 0.954 / 0.970 | 0.866 / 0.919 | 0.773 / 0.793 | 0.538 / 0.596 | 0.949 / 0.966 | 0.838 / 0.868 | 0.917 / 0.934 |
| MinerU2.5-Pro | 0.975 / 0.986 | 0.817 / 0.892 | 0.836 / 0.854 | 0.654 / 0.737 | 0.980 / 0.992 | 0.801 / 0.845 | 0.948 / 0.968 |
| dots.mocr | 0.933 / 0.958 | 0.770 / 0.820 | 0.544 / 0.555 | 0.482 / 0.512 | 0.814 / 0.830 | 0.660 / 0.691 | 0.935 / 0.958 |
| Granite Docling V2 | 0.942 / 0.965 | 0.614 / 0.736 | 0.747 / 0.762 | 0.392 / 0.502 | 0.735 / 0.798 | 0.587 / 0.653 | 0.829 / 0.869 |
| Qianfan-OCR | 0.959 / 0.973 | 0.761 / 0.821 | 0.479 / 0.499 | 0.210 / 0.236 | 0.939 / 0.958 | 0.698 / 0.760 | 0.942 / 0.959 |
| Sarashina2.2-OCR (Japanese only) | — | — | 0.345 / 0.387 | 0.316 / 0.432 | — | — | — |

RTX 4090. For Granite Docling V2 on Japanese photos, text was counted on 26 pages without the 1 page that has no result, and the one table on that page was scored 0.

</details>

#### How much do scores drop on photographed pages?

Chinese tables drop by 0.11\~0.24 for all six models. For most models the drop depends heavily on photo orientation. Below are the drops paired with the digital pages of the same source tables; orientation follows the MDPBench file names.

| Model | Upright photos (69) | Rotated photos (24, 16 source pages) |
| :---: | --- | --- |
| PaddleOCR-VL-1.6 | −0.05 | −0.49 |
| MonkeyOCRv2-B | −0.07 | −0.33 |
| MinerU2.5-Pro | −0.10 (−0.08 without tables in photos read sideways because of EXIF) | −0.31 |
| dots.mocr | −0.10 | −0.24 (interval includes 0) |
| Qianfan-OCR | −0.14 | −0.54 |
| Granite Docling V2 | −0.18 | −0.24 |

On the same tables without MinerU2.5-Pro's sideways photos, PaddleOCR-VL-1.6 is −0.06 and MonkeyOCRv2-B −0.07. There are 9 oblique photos†.

**With both orientation classification and unwarping (UVDoc) on, PaddleOCR-VL-1.6 recovers on rotated photos.** These are separate runs of the 222 MDPBench pages under four conditions.

![Table TEDS by photo orientation with orientation classification and unwarping off and on. Rotated photos rise the most, and oblique photos also rise](docs/images/en/photo-preprocess.jpg)

Figure 3 (RTX 4090, PaddleOCR-VL-1.6): Table TEDS by photo orientation, with orientation classification and unwarping off (blue) and on (orange), averaged over the three languages.

Rotated photos rise from 0.375 to 0.863. Most of the gain came from orientation classification (orientation only +0.448, unwarping only +0.087). Oblique photos† rise by 0.204 with unwarping only.

Upright photos stay the same on average, 0.866 → 0.864. Korean† fell by 0.045 and Japanese† rose by 0.042. On digital pages no gain was confirmed, and Chinese character recall went down, 0.933 → 0.922.

If you can pick out rotated or oblique photos, turn it on only for those. If not, leave it on (mean over 177 photo tables 0.773 → 0.870). Japanese photo tables† rise 0.550 → 0.671 (MinerU2.5-Pro without preprocessing is 0.654). We did not test turning photos upright for the other models.

<details>
<summary>Numbers: photo drop and preprocessing effect</summary>

Photo − digital TEDS: the difference between pairs of the same source table, with the 95% interval over source pages. Several photos of one table were averaged so that each table counts as one difference. Parentheses show the number of tables and source pages.

| Model | Japanese (12 / 9†) | Korean (15 / 8†) | Chinese (32 / 17) | Upright photos, three languages (57 / 32) |
| :---: | --- | --- | --- | --- |
| PaddleOCR-VL-1.6 | −0.208 | −0.028 | −0.180 [−0.311, −0.086] | −0.054 [−0.103, −0.006] |
| MonkeyOCRv2-B | −0.235 | −0.088 | −0.111 [−0.209, −0.045] | −0.072 [−0.117, −0.031] |
| MinerU2.5-Pro | −0.182 | −0.159 | −0.179 [−0.266, −0.101] | −0.098 [−0.148, −0.044] |
| dots.mocr | −0.062 | −0.163 | −0.154 [−0.311, −0.028] | −0.098 [−0.188, −0.011] |
| Granite Docling V2 | −0.345 | −0.328 | −0.149 [−0.261, −0.059] | −0.176 [−0.255, −0.098] |
| Qianfan-OCR | −0.269 | −0.198 | −0.241 [−0.390, −0.132] | −0.140 [−0.214, −0.076] |
| Sarashina2.2-OCR (Japanese only) | −0.029 | — | — | — |

TEDS of photo tables split by photo orientation. Parentheses show the number of tables and source pages. Languages are combined, and the mix of photo orientations differs by language, so use these only to compare models on the same tables.

| Model | Upright (133 / 32) | Rotated (29 / 16) | Oblique (15 / 8†) |
| :---: | --- | --- | --- |
| PaddleOCR-VL-1.6 | 0.857 | 0.397 | 0.718 |
| MonkeyOCRv2-B | 0.841 | 0.484 | 0.865 |
| MinerU2.5-Pro | 0.840 | 0.573 | 0.587 |
| dots.mocr | 0.664 | 0.675 | 0.495 |
| Granite Docling V2 | 0.594 (132) | 0.483 | 0.376 |
| Qianfan-OCR | 0.717 | 0.232 | 0.444 |

Granite Docling V2 is missing 1 table on a Japanese page for which it produced no output.

TEDS difference (condition − off) for PaddleOCR-VL-1.6 preprocessing, split by photo orientation.

| Photo orientation (tables / sources) | Orientation classification only | Unwarping only | Both |
| :---: | --- | --- | --- |
| Rotated (29 / 16) | +0.448 [+0.200, +0.683] | +0.087 [−0.023, +0.260] | +0.487 [+0.236, +0.720] |
| Oblique (15 / 8†) | +0.060 | +0.204 | +0.210 |
| Upright (133 / 32) | −0.012 [−0.030, +0.000] | +0.005 [−0.025, +0.037] | −0.001 [−0.036, +0.033] |

TEDS difference for PaddleOCR-VL-1.6 preprocessing, condition − off (222 MDPBench pages, each condition once).

| Group (tables) | Orientation classification only | Unwarping only | Both |
| :---: | --- | --- | --- |
| Chinese photos (96) | +0.110 [+0.028, +0.226] | +0.055 [+0.013, +0.120] | +0.141 [+0.052, +0.269] |
| Japanese photos (36†) | +0.039 | +0.053 | +0.121 |
| Korean photos (45†) | +0.006 | −0.022 | −0.017 |
| Chinese digital (32) | −0.000 | −0.007 [−0.027, +0.010] | −0.007 [−0.027, +0.010] |

Photo − digital differences in the preprocessing experiment.

| Condition | Japanese† | Korean† | Chinese |
| :---: | --- | --- | --- |
| Off | −0.229 | −0.050 | −0.165 |
| Both on | −0.127 | −0.066 | −0.017 |

The gains also differ by language because of the share of rotated photos. Tables in rotated photos are 19 of 96 in Chinese, 8 of 36 in Japanese, and 2 of 45 in Korean. On digital pages, the only change above 0.02 is Japanese† with unwarping only (+0.025, interval includes 0).

The same setting with preprocessing off was run twice, which shows the variation between runs.

| Group | Main measurement | Preprocessing experiment (off) |
| :---: | --- | --- |
| Korean digital† | 0.902 | 0.928 |
| Korean photos† | 0.874 | 0.878 |
| Japanese digital† | 0.774 | 0.778 |
| Japanese photos† | 0.566 | 0.550 |
| Chinese digital | 0.976 | 0.972 |
| Chinese photos | 0.797 | 0.807 |

The largest difference is 0.026 on Korean digital†, and the rest are 0.016 or less. Differences of around 0.02 between models may change when rerun.

Processing time per page was 0.92 s off, 0.81 s with orientation classification, 1.12 s with unwarping, and 1.03 s with both.

</details>

### Table errors

#### Do the models invent or miss tables?

MinerU2.5-Pro wrote 99 tables with no match in the ground truth, and the other five models 4\~19. Conversely, dots.mocr and Qianfan-OCR miss many tables. Below are the 327 ground-truth tables in real documents matched by content; this is not a detection score based on position.

| Model | Unmatched output tables | Content-match precision | Content-match recall | TEDS 0.5 or higher | TEDS 0.9 or higher | Mean TEDS | TEDS counting unmatched output tables as 0 |
| :---: | --- | --- | --- | --- | --- | --- | --- |
| PaddleOCR-VL-1.6 | 11 | 0.965 | 0.930 | 0.890 | 0.709 | 0.847 | 0.820 |
| MonkeyOCRv2-B | 19 | 0.942 | 0.942 | 0.878 | 0.667 | 0.845 | 0.798 |
| MinerU2.5-Pro | 99 | 0.760 | 0.957 | 0.902 | 0.697 | 0.855 | 0.656 |
| dots.mocr | 6 | 0.979 | 0.847 | 0.801 | 0.584 | 0.755 | 0.742 |
| Granite Docling V2 | 4 | 0.986 | 0.869 | 0.713 | 0.434 | 0.673 | 0.665 |
| Qianfan-OCR | 9 | 0.969 | 0.859 | 0.783 | 0.581 | 0.748 | 0.728 |

Of MinerU2.5-Pro's 99, 98 came from MDPBench, and 74 of those from two exam papers and one newspaper. Many wrapped question text, answer choices, and newspaper paragraphs as tables; the reason was not checked. Its content-match recall is the highest, but the differences from PaddleOCR-VL-1.6 and MonkeyOCRv2-B were not confirmed.

The opposite problem is tables scoring 0. Of 236 MDPBench tables, dots.mocr has 50, Qianfan-OCR 45, Granite Docling V2 39, PaddleOCR-VL-1.6 23, MonkeyOCRv2-B 18, and MinerU2.5-Pro 14.

<details>
<summary>Details: contents of unmatched tables and tables scoring 0</summary>

**Scoring criteria**

- Content-match recall is the share of ground-truth tables with a match, and precision is the share of output tables with a match. It is a loose criterion that matches on a little shared content, so we also give the shares with TEDS of 0.5 and 0.9 or higher.
- TEDS counting unmatched output tables as 0 is our own metric: the sum of ground-truth table scores divided by (327 + the number of unmatched output tables). Split pieces are penalized too.
- Output tables on the 86 pages with no ground-truth table were also counted (MinerU2.5-Pro 6, the others 1\~2). Even with the penalty, the ranking of the five models other than MinerU2.5-Pro is the same.

**Unmatched tables**

- Pieces with 95% or more of their cell text inside one ground-truth table number 14 of 19 for MonkeyOCRv2-B, 4 for MinerU2.5-Pro, 3 for dots.mocr, and 2 for Granite Docling V2; the other two models have none.
- MinerU2.5-Pro's 99 are 51 of 2×2 or smaller, 18 of a single line, and 30 larger. Filtering out 2×2 or smaller removes about half, but real 2×2 tables (13 of 471 in the ground truth) are lost too.

**dots.mocr's 50 tables scoring 0** (from the saved output)

| Type | Tables | Pages |
| :---: | --- | --- |
| Pages where several tables were merged into one (reason not checked) | 18 | 7 |
| Pages that were short or cut off despite generating for around 200 s or more (median per page 37 s) | 17 | 10 |
| Pages with no table in the output | 15 | 9 |

- 14 of the 18 merged tables came from the digital page and photos of one financial report (`zh-financialpaper-44`). On the digital page, five tables laid out in two columns were written as one table of 57 rows and 12 columns, and most of the table text was read.
- Without that report, Chinese digital tables (32 → 27) go 0.814 → 0.950 for dots.mocr and 0.735 → 0.823 for Granite Docling V2. On the same 27, MinerU2.5-Pro is 0.979, PaddleOCR-VL-1.6 0.975, and MonkeyOCRv2-B 0.948.
- Some pages with no table in the output have the table text written as body text. The responses before conversion were not saved, so we cannot tell whether the table was classified as a figure or not found.

</details>

<details>
<summary>Numbers: where ground-truth and output tables differ</summary>

We compared the 327 ground-truth tables in real documents with the output and counted each under the first mismatch it hits. "Exact match" means the cell counts, merges, and text are all the same (header marks are ignored). The categories describe what the output looks like, not the cause. Granite Docling V2 has 326, because 1 table on a page with no output is missing.

| Model | Exact match | Text differs only | Merges differ | Column count differs | Row count differs | Row and column counts differ | No matched output table | No table on the page |
| :---: | --- | --- | --- | --- | --- | --- | --- | --- |
| PaddleOCR-VL-1.6 | 109 | 89 | 25 | 21 | 46 | 14 | 10 | 13 |
| MonkeyOCRv2-B | 114 | 85 | 22 | 17 | 48 | 22 | 5 | 14 |
| MinerU2.5-Pro | 127 | 72 | 28 | 28 | 43 | 15 | 8 | 6 |
| dots.mocr | 119 | 56 | 25 | 29 | 27 | 21 | 22 | 28 |
| Granite Docling V2 | 71 | 65 | 33 | 26 | 46 | 43 | 26 | 16 |
| Qianfan-OCR | 99 | 74 | 22 | 20 | 39 | 27 | 16 | 30 |

Text was compared with spaces removed, so there are more than the tables with TEDS of 1. The order is no table on the page, no matched output table, row and column counts, merges, text. "Merges differ" means the cell counts are the same and the merges differ; the text may differ too.

</details>

#### Can the numbers in tables be used as is?

On synthetic tables they can be used almost as is, but on real documents only 74.6\~95.8% are right, depending on the model. Numbers can be shifted or cut off even when TEDS is high, so we measured them separately.

This is the share of 8,806 ground-truth cells holding only numbers that have the same value at the same position after aligning rows and columns. Years and serial numbers are included, and cells mixed with units or letters are excluded. Differences in commas and negative notation (`−`, `△`, parentheses) are allowed, and a different sign is wrong. All cells of tables with no match count as missing.

| Model | All real documents | Digital | Photos | At another position | Wrong value | Missing (not in any other table on the page either) |
| :---: | --- | --- | --- | --- | --- | --- |
| PaddleOCR-VL-1.6 | 95.8% | 98.7% | 93.3% | 1.3% | 1.1% | 1.9% (1.6%) |
| MinerU2.5-Pro | 91.4% | 99.3% | 84.4% | 1.9% | 2.9% | 3.8% (2.2%) |
| MonkeyOCRv2-B | 91.0% | 96.5% | 86.3% | 1.9% | 1.2% | 5.8% (1.8%) |
| Qianfan-OCR | 88.6% | 97.8% | 80.6% | 2.6% | 1.3% | 7.6% (7.1%) |
| dots.mocr | 80.4% | 91.6% | 70.7% | 2.2% | 1.2% | 16.2% (4.0%) |
| Granite Docling V2 | 74.6% | 84.1% | 66.3% | 4.4% | 5.7% | 15.4% (4.4%) |

PaddleOCR-VL-1.6 is the highest overall and MinerU2.5-Pro on digital pages. Differences from PaddleOCR-VL-1.6 are confirmed for Granite Docling V2 (−0.212) and Qianfan-OCR (−0.072). For MonkeyOCRv2-B the interval includes 0, and for MinerU2.5-Pro (−0.044) and dots.mocr (−0.153) the end of the interval touches 0, so they are borderline.

This result is also affected by one financial report (`zh-financialpaper-44`). It holds 22% of the numeric cells. Without it, dots.mocr rises to 92.3%, and the difference from PaddleOCR-VL-1.6 (94.9%) is not confirmed. Granite Docling V2 is 83.6%.

Real tables with TEDS of 0.95 or higher also have wrong numeric cells: 11 of 132 for Qianfan-OCR, and 4\~5 of 93\~152 for the other models (counting only tables with numeric cells). In one of them, six models wrote the same two cells (`6824`, `5420`) identically as `68` and `54`, so the problem may be in the ground truth.

On the 144 synthetic tables (13,932 numeric cells), all six models are at 99.5% or more. The values are the same, but PaddleOCR-VL-1.6 wrote `△` as a formula in 3.5% and MinerU2.5-Pro in 3.7%, and Qianfan-OCR dropped the thousands separator in 5.0%.

"At another position" means the value is in another cell of the matched table (including values equal by chance). "Missing" is every cell not at its position, and parentheses give the cells also not in any other table on the page. For MonkeyOCRv2-B, dots.mocr, and Granite Docling V2, about 70% or more of the missing cells were in another table on the same page (including values equal by chance).

We also computed grid similarity (GriTS-Con) and adjacent-cell relations (F1). GriTS-Con correlates with TEDS at 0.98 (0.95 without ground-truth tables not found), so it is not reported.

### How fast are the models and how much memory do they use?

On the RTX 4090 the three block-based models are similar, at 0.72\~0.78 s per page. dots.mocr (4.98 s) and Qianfan-OCR (6.98 s) are about 6\~9 times slower.

- The number of concurrent requests and the vLLM preallocation ratio differ by model. Granite Docling V2 and Sarashina2.2-OCR read one page at a time with Transformers and cannot be compared directly.
- For Qianfan-OCR, the 33 pages that generated for more than 300 s (mostly repetition) took 36% of the total generation time.
- The DGX Spark was slower than the RTX 4090 by 2.5 times for MonkeyOCRv2-B, 2.8 times for MinerU2.5-Pro, and 3.2 times for dots.mocr.

#### Processing speed

| Model | Device | 679 pages (s) | Processing time per page (s) | Load (s) | Peak memory |
| :---: | --- | --- | --- | --- | --- |
| PaddleOCR-VL-1.6 (16 in flight) | RTX 4090 | 530 | 0.78 | 110 | GPU 14.5 GB |
| | DGX Spark | 2,742 | 4.04 | 60 | unified 55.4 GB |
| MonkeyOCRv2-B (8 in flight) | RTX 4090 | 498 | 0.73 | 109 | GPU 23.4 GB |
| | DGX Spark | 1,225 | 1.80 | 157 | unified 72.5 GB |
| MinerU2.5-Pro (8 in flight) | RTX 4090 | 486 | 0.72 | 425 (trial run 237) | GPU 9.5 GB |
| | DGX Spark | 1,352 | 1.99 | 48 | unified 31.2 GB |
| dots.mocr (8 in flight) | RTX 4090 | 3,378 | 4.98 | 41 | GPU 23.2 GB (preallocated) |
| | DGX Spark (100 pages) | 1,586 | 15.86 | 78 | unified 38.0 GB (preallocated 30%) |
| Qianfan-OCR (8 in flight) | RTX 4090 | 4,737 | 6.98 | 58 | GPU 21.9 GB (preallocated) |
| Granite Docling V2 (one page at a time) | RTX 4090 (Transformers) | 7,202 (678 pages) | 10.62 | 15 | GPU 7.3 GB |
| | Mac M2 16 GB (MLX, 6 pages) | — | 46.3 | — | MLX 5.5 GB |
| Sarashina2.2-OCR (one page at a time) | RTX 4090 (Transformers, 115 Japanese pages) | 2,419 (115 pages) | 21.03 | 13 | GPU 10.0 GB |

| Model (requests in flight) | p50 | p95 | p99 | Max |
| :---: | --- | --- | --- | --- |
| PaddleOCR-VL-1.6 (16) | 9.2 | 21.4 | 28.2 | 28.2 |
| MonkeyOCRv2-B (8) | 3.7 | 18.6 | 27.4 | 35 |
| MinerU2.5-Pro (8) | 4.4 | 11.9 | 30.6 | 60 |
| dots.mocr (8) | 36.6 | 161.3 | 280.5 | 358 |
| Qianfan-OCR (8) | 25.0 | 361.3 | 515.9 | 611 |
| Granite Docling V2 (1) | 7.6 | 28.3 | 45.3 | 80 |
| Sarashina2.2-OCR (1, 115 pages) | 17.2 | 73.6 | 76.4 | 77 |

Response time per page (seconds, RTX 4090) for the 426 scored pages (425 for Granite Docling V2). Several pages were sent together, so it is longer than for a single page, and concurrency differs, so models are not compared with each other. Percentiles are nearest-rank. For Qianfan-OCR, MonkeyOCRv2-B, and dots.mocr, some pages take long and p95 is 4\~14 times p50.

<details>
<summary>Details: speed measurement conditions</summary>

- "679 pages (s)" is the time from the first request to the last response. For Granite Docling V2 it is the sum of generation times per page. Memory is MiB divided by 1,024.
- PaddleOCR-VL-1.6 on the DGX Spark ran its layout model on the CPU, so it cannot be used to compare devices.
- On the dots.mocr server, a little over 7 requests ran together on average and only 20% of the KV cache was used. More concurrent requests might make it faster, but we did not measure this. The 100 pages on the DGX Spark were picked at even intervals from the 679, and their generation time per page on the RTX 4090 was within 4% of the overall mean.

</details>

#### GPU memory

We did not measure the minimum requirement. Usage depends on the ratio of the card that vLLM preallocates.

| Model | vLLM ratio | GPU memory | Conditions |
| :---: | --- | --- | --- |
| Granite Docling V2 | No vLLM | 7.3 GB | 679-page measurement (678 with results) |
| MinerU2.5-Pro | 0.25 | 9.5 GB | 679-page measurement |
| PaddleOCR-VL-1.6 | 0.3 | 10.0 GB | 877 pages of other data |
| MonkeyOCRv2-B | 0.2 | 14.6 GB | 611 pages with results out of 624 pages of other data |

#### Quality across devices

Broadly the same. The exceptions are below.

<details>
<summary>Details: device differences by model</summary>

- **MinerU2.5-Pro**: 416 of 471 tables have the same score, and overall TEDS is 0.888 on the DGX Spark and 0.891 on the RTX 4090. On Korean photos† the output of one page differed and the DGX Spark was 0.067 lower, but the interval includes 0. On Chinese photos it was 0.017 higher.
- **dots.mocr**: 64 of 74 tables were the same. On one Chinese photo, the DGX Spark generated for 570 s and still produced no table (on the RTX 4090 only one of the two tables has a match, with TEDS 0.729).
- **PaddleOCR-VL-1.6, MonkeyOCRv2-B**: The only groups whose interval excludes 0 are Korean†, and the ends of those intervals touch 0. RTX 4090 − DGX Spark is −0.026 on digital pages and +0.027 on photos for PaddleOCR-VL-1.6, and −0.017 on photos for MonkeyOCRv2-B. On Japanese photos† MonkeyOCRv2-B is 0.060 lower on the DGX Spark, but the interval includes 0. Most device differences came from one or two pages.
- **Granite Docling V2**: The Mac (MLX) and the RTX 4090 gave the same table scores on 6 pages and the same output bytes on 2 pages. On the same 6 pages the Mac is about 6 times slower (RTX 4090 7.7 s per page). 12 synthetic tables took 69 s per page.

</details>

#### Runtime constraints

- The Granite Docling V2 card asks for vLLM nightly, but new nightlies are for CUDA 13 drivers and could not be used on the RTX 4090 (CUDA 12.9). The Transformers backend of vLLM 0.32 gave different output, such as overlapping columns, so we used the card's Transformers example.
- vLLM does not support Sarashina2.2-OCR.
- We did not measure the other models on a Mac, and they all install for Linux and NVIDIA GPUs.

## Method

### Data

| Data | Language | Pages | Ground-truth tables | Use |
| :---: | --- | --- | --- | --- |
| [MDPBench](https://huggingface.co/datasets/Delores-Lin/MDPBench) digital | KO, JA, ZH | 40 / 40 / 40 (pages with ground-truth tables 8 / 9 / 17) | 15 / 12 / 32 | Body text, tables |
| MDPBench photographed | KO, JA, ZH | 24 / 27 / 51 (8 / 9 / 17 source pages, three times each) | 45 / 36 / 96 | The same pages photographed with a phone |
| [OmniDocBench](https://huggingface.co/datasets/opendatalab/OmniDocBench) v1.6 | ZH | 60 | 91 | Chinese tables |
| Synthetic tables (our own) | KO, JA, ZH | 48 / 48 / 48 | 144 | Controlled experiments, figures |

The pages of the two downloaded data sets cannot be shown, so figures that show pages use synthetic tables.

### Devices and scope

| Model | RTX 4090 (24 GB) | DGX Spark (GB10, 128 GB unified) | Mac (M2, 16 GB) |
| :---: | --- | --- | --- |
| The three block-based models | 679 pages | 679 pages | — |
| dots.mocr | 679 pages | 100 pages (speed, same-table comparison) | — |
| Qianfan-OCR | 679 pages | — | — |
| Granite Docling V2 | results for 678 of 679 pages | — | MLX 18 pages (of which table scores compared on 6 and output on 2) |
| Sarashina2.2-OCR | 115 Japanese pages (MDPBench digital and photos, synthetic tables) | — | — |

Both devices (RTX 4090, DGX Spark) are shared with other users.

### How we ran it

- Whole-page images were input the way each model's authors describe, and each condition was run once.
- In the main measurement, orientation classification and unwarping were off for PaddleOCR-VL-1.6, and MonkeyOCRv2-B's own unwarping was on as its repository default.
- The MinerU2.5-Pro client does not apply the EXIF orientation tag. 19 photos have the tag (18 Korean, 1 Chinese), and the 18 Korean ones, whose pixels lie sideways, were read as they are. We did not remeasure with the tag applied.
- PaddleOCR-VL-1.6 was measured by calling the PaddleOCR Python pipeline directly at the same version. The yml in this repository starts the same pipeline as a PaddleX server, and the speed and memory of that setup were not measured.

<details>
<summary>Weights, software, and run conditions</summary>

| Item | Details |
| :---: | --- |
| Weights | [PaddlePaddle/PaddleOCR-VL-1.6](https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.6), [zenosai/MonkeyOCRv2-B-Parsing](https://huggingface.co/zenosai/MonkeyOCRv2-B-Parsing), [opendatalab/MinerU2.5-Pro-2605-1.2B](https://huggingface.co/opendatalab/MinerU2.5-Pro-2605-1.2B), [dots-studio/dots.mocr](https://huggingface.co/dots-studio/dots.mocr), [ibm-granite/granite-docling-v2-2b](https://huggingface.co/ibm-granite/granite-docling-v2-2b), [sbintuitions/sarashina2.2-ocr](https://huggingface.co/sbintuitions/sarashina2.2-ocr), [baidu/Qianfan-OCR](https://huggingface.co/baidu/Qianfan-OCR). Revisions in order: `132c45f5`, `e8871a00`, `08aaea84`, `7c53434c`, `1a542535`, `eafb8d48`, `623bf5d2` (all match the latest as of 12-02) |
| model-compose | 0.4.125 (PyPI) |
| PaddleOCR-VL-1.6 environment | paddlex 3.7.2, paddleocr 3.7.0, vLLM 0.10.2, torch 2.8.0 |
| MonkeyOCRv2-B environment | repository commit `da96afed`, vLLM 0.25.1+cu129, torch 2.11.0+cu129 |
| MinerU2.5-Pro environment | mineru-vl-utils 2.0.9, vLLM 0.30.0+cu129 |
| dots.mocr environment | repository commit `23f3e561`, vLLM 0.32.0+cu129 |
| Granite Docling V2 environment | RTX 4090: transformers 5.24.1, torch 2.13.0+cu129, bf16, greedy, one page at a time. Mac: mlx-vlm 0.8.1. The output (DocLang) is converted to Markdown and HTML tables with docling-core 2.109.0. Page headers and footers and pictures are dropped |
| Sarashina2.2-OCR environment | transformers 4.57.1, torch 2.13.0+cu129, generation values from the card (greedy, up to 6,000 tokens, repetition_penalty 1.2), one page at a time. The prompt is the Japanese sentence fixed in the chat template. Picture coordinate lines are dropped |
| Qianfan-OCR environment | vLLM 0.32.0+cu129, torch 2.13.0+cu129. Document parsing prompt from the model's cookbook, 8\~24 tiles (server argument), temperature 0.3, up to 16,384 tokens, thinking off. The whole page is sent as one request. Picture coordinate lines are dropped |
| RTX 4090 | driver 575.57.08 (CUDA 12.9) |
| DGX Spark | PaddleOCR-VL-1.6's layout model ran on the CPU. There is no PaddlePaddle GPU wheel that runs on this chip |
| Data version | MDPBench `252df132`, OmniDocBench `aa1ee96d` |
| Time | Measured after the server is up and a warm-up request has been sent. Load times on the RTX 4090 are about 110 s for PaddleOCR-VL-1.6 and MonkeyOCRv2-B, 41 s for dots.mocr, about 15 s for Granite Docling V2, 13 s for Sarashina2.2-OCR (first download 218 s), 58 s for Qianfan-OCR, and 425 s for MinerU2.5-Pro (237 s in an earlier trial run; cause not confirmed) |

</details>

### Scoring and judging differences

- 95% intervals come from a bootstrap over source pages (2,000 draws), because tables from the same page or the same source are not independent.
- For OmniDocBench, pages from the same document were grouped as one.
- MDPBench Chinese, with 17 source pages, also has coarse intervals.
- We scored a subset of pages with our own TEDS, not each benchmark's official metric. The scores cannot be compared with public leaderboards or model cards.

<details>
<summary>Measurements and metrics</summary>

| Metric | Meaning | Better |
| :---: | --- | --- |
| TEDS | Similarity measured with the ground-truth table and the output table as trees. It covers both cell structure and cell text | Higher (1 is an exact match) |
| TEDS-S | TEDS on structure only, without cell text | Higher |
| Character recall | Share of ground-truth characters that are in the output | Higher |
| Character precision | Share of output characters that are in the ground truth | Higher |
| Numeric cell accuracy | Of the ground-truth cells with numbers, the share with the same value at the same position after aligning rows and columns | Higher |
| CER (normalized) | Page character error rate after removing spaces, punctuation and symbols and lowercasing. It rises when the reading order differs from the answer even if the characters are right | Lower |
| Strict CER | Page character error rate with signs, decimal points, `%`, commas, punctuation and case kept (only spaces removed) | Lower |

**What is scored**

- Only the final output is scored, so character recognition, table detection, and structure recognition are mixed in one score. Table position (bbox), reading order, and links between values and header cells are not measured.
- Header cells (`<th>`) were read as ordinary cells (`<td>`). Models use them to different degrees, and only 76 of 236 MDPBench ground-truth tables have them (none in OmniDocBench).

**Tables**

- Ground-truth and output tables were matched one to one by overlap of cell text. Rematching to maximize TEDS changes the overall mean (471 tables) by at most 0.005 and group means by at most 0.023, with the same ranking within groups.
- Ground-truth tables the model did not write score 0. Output tables with no match in the ground truth do not enter the mean and were [counted separately](#do-the-models-invent-or-miss-tables). Sarashina2.2-OCR, measured on Japanese only, has 74, of which 53 came from one newspaper photo.

**Text**

- Both sides were normalized with NFKC, so full-width digits or `㈜` vs `(주)` are not errors. Writing Japanese kanji as simplified Chinese, or `△` as `\triangle`, is an error. Scoring with NFC lowers group mean TEDS by at most 0.013 (Japanese digital).
- Recall and precision count characters and ignore order. CER also looks at order. They are computed per page; we report the mean for recall and precision and the median for CER.
- All three drop whitespace, punctuation, symbols (`△`, `−`, `%`, decimal points, commas), code fences, and HTML tags, and lowercase the text. Text inside tables is part of the body.
- CER without a qualifier is normalized CER, so `−100` equals `100` and `1.25` equals `125`. Raw CER drops Markdown marks, formula marks, figure placeholders, and HTML tags, normalizes with NFC, and looks at signs too.

**Figure placeholders**

- Figure placeholders, which each model writes differently (`![image](…)`, coordinate lines), were left out of the text metrics. For MonkeyOCRv2-B on Korean digital pages, precision goes 0.896 → 0.948, recall 0.933 → 0.923, and median CER 0.100 → 0.070, with table scores unchanged.
- Precision goes 0.896 → 0.920 for Sarashina2.2-OCR on Japanese digital pages and 0.948 → 0.959 for Qianfan-OCR on Korean digital pages. Among table scores, only one Sarashina2.2-OCR table changed (0.2401 → 0.2387).

</details>

## Limitations

### Limits of the data

- There are few sources. MDPBench tables come from 8 Korean, 9 Japanese, and 17 Chinese pages, and OmniDocBench from 55 documents. Photos are three shots of the same source, not new documents. Even in Chinese, one document moves group means by around 0.1 (dots.mocr, Granite Docling V2).
- MDPBench digital pages include pages without tables; from the other data we picked only pages with tables.
- We did not check overlap with training data. OmniDocBench was released by the same organization as MinerU2.5-Pro (OpenDataLab), and several model cards feature its scores. Chinese digital table scores may be higher than they should be. The synthetic tables have never been published.
- Photo orientation is mixed up with language and document. Of the 19 photos with an EXIF tag, 16 are in "upright photos", and we checked in code whether the tag is applied only for MinerU2.5-Pro (not applied) and MonkeyOCRv2-B (applied). MinerU2.5-Pro's "upright" value of 0.840 also includes 35 tables from sideways photos. Without them, PaddleOCR-VL-1.6 is 0.848, MonkeyOCRv2-B 0.833, and MinerU2.5-Pro 0.860.
- Vertical writing is only 5 Japanese newspaper pages. Character recall is highest for PaddleOCR-VL-1.6 at 0.95, and lowest, in order, for Qianfan-OCR 0.59, MinerU2.5-Pro 0.61 (0.89 on horizontal pages), and Sarashina2.2-OCR 0.70. dots.mocr has the lowest CER (0.25).
- Traditional Chinese and formula-heavy pages were not split out.

### Experiments not done

- Each condition was run once. Only the 222 MDPBench pages for PaddleOCR-VL-1.6 were in effect run twice.
- We did not test inputting cropped table regions, changing resolution or tiles, or photos with only one distortion added. Blur, shadow, glare, and low resolution were not split out either.
- Qianfan-OCR used only the cookbook generation values (temperature 0.3). Greedy and repetition penalty were not tested.
- Responses before conversion and finish reasons were not kept, so we cannot tell whether an output was cut off by the token limit or by repetition.
- For Granite Docling V2 and Sarashina2.2-OCR, the speed with several pages sent together was not measured.
- Chandra OCR 2 and Surya OCR 2.5 were not run because of the license terms of their weights.

### Model card claims we could not confirm

The cards and this report differ in measurement conditions. The OmniDocBench Chinese tables are 91 tables (60 pages) scored with our TEDS.

| Model card | Claim on the card | This report |
| :---: | --- | --- |
| [PaddleOCR-VL-1.6](https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.6) | OmniDocBench v1.6 overall 96.33, table TEDS 94.76 | OmniDocBench Chinese tables 0.955 |
| [MonkeyOCRv2-B-Parsing](https://huggingface.co/zenosai/MonkeyOCRv2-B-Parsing) | MDPBench overall 83.3, Korean 87.6, Japanese 71.9, Chinese 83.6 | Japanese is also the lowest |
| [MinerU2.5-Pro](https://huggingface.co/opendatalab/MinerU2.5-Pro-2605-1.2B) | OmniDocBench v1.6 overall 95.72, table TEDS 93.62 (2605 edition) | OmniDocBench Chinese tables 0.948 |
| [dots.mocr](https://huggingface.co/dots-studio/dots.mocr) | olmOCR-Bench overall 83.9, tables 90.7. OmniDocBench v1.5 table scores left out as sensitive to detection and matching | Many [tables scoring 0](#do-the-models-invent-or-miss-tables) |
| [Granite Docling V2](https://huggingface.co/ibm-granite/granite-docling-v2-2b) | 1 − NED 95.8% on 20,502 pages of 10 benchmarks. About 10 pages per second with vLLM on an H100 (with MTP speculative decoding; about 7 without) | 10.6 s per page, one page at a time with Transformers on an RTX 4090. Tables on real layouts are on the low side |
| [Qianfan-OCR](https://huggingface.co/baidu/Qianfan-OCR) | OmniDocBench v1.5 overall 93.12, table TEDS 91.02, olmOCR-Bench 79.8 | OmniDocBench Chinese tables 0.942. Falls sharply on photos |
| [Sarashina2.2-OCR](https://huggingface.co/sbintuitions/sarashina2.2-ocr) | CER 22.6 on VJRODa (Japanese vertical writing and complex layouts), best of the 6 models on the card. olmOCR-Bench tables 0.829 | Character recall 0.70 on 5 vertical pages (third lowest). Japanese digital tables† are the lowest |

## License

| Target | License | Commercial use |
| :---: | --- | :---: |
| This service | [`LICENSE`](LICENSE) | ✓ |
| PaddleOCR-VL-1.6 weights | Apache-2.0 | ✓ |
| MonkeyOCRv2-B-Parsing weights | Apache-2.0 | ✓ |
| MinerU2.5-Pro weights | Apache-2.0 | ✓ |
| dots.mocr weights | MIT + use restrictions (`dots.mocr LICENSE AGREEMENT` in the repository). Digitizing publications without permission, bulk collection, and the like are prohibited | ✓ (except prohibited uses) |
| Granite Docling V2 weights | Apache-2.0 | ✓ |
| Sarashina2.2-OCR weights | MIT | ✓ |
| Qianfan-OCR weights | Apache-2.0 | ✓ |
| Orientation classification and unwarping models (PP-LCNet_x1_0_doc_ori, UVDoc) | Apache-2.0 | ✓ |
| MDPBench | Apache-2.0 (as stated on the card). Pages are third-party documents | Used for scoring only |
| OmniDocBench | Research use only | ✗ Only numbers shown |

Licenses were checked against the model cards and repository files, which is not a legal review. Page images from the two downloaded datasets are not shown in this report.
