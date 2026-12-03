[English](README.md) · [한국어](README.ko.md) · [中文](README.zh-cn.md)

# document-ocr-cjk-tables

This report covers reading Korean, Japanese, and Chinese documents and the tables in them with local OCR models, and measures how much they get right. Give it a page image and it returns the body text as Markdown and the tables as HTML. It currently contains results for six models, PaddleOCR-VL-1.6, MonkeyOCRv2-B, MinerU2.5-Pro, dots.mocr, Granite Docling V2, and Qianfan-OCR, and results for Sarashina2.2-OCR, which we measured on Japanese pages only. PaddleOCR-VL-1.6 can be started directly from this repository. For the others we include measurement results only.

![Uploading a page image with a table in the gradio interface and getting Markdown and an HTML table back](docs/images/shared/ocr-webui-demo.gif)

A real-time recording of PaddleOCR-VL-1.6 (RTX 4090) reading a Japanese synthetic table page (the server was already running). The table was transcribed as is, but "単位" above the table was written as simplified Chinese "单位". On Korean pages, `△` comes out as a formula (`\triangle`) (Figure 2).

## Quick start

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

This service saves the uploaded page image again, so JPEGs are recompressed and the EXIF orientation is dropped. Upload phone photos as PNGs already rotated to their orientation.

The API is at http://localhost:8090/api and the Gradio UI at http://localhost:8093. It uses ports 8090\~8094. For how to send a page image, see [Reading a page](#reading-a-page).

## Summary

These are the terms used below.

- **TEDS**: How closely the output table matches the ground-truth table, in cell structure and in text. 1 is an exact match.
- **Digital / photographed**: The source page image, and a phone photo of the same page. The photo drop is the TEDS difference between the two.
- **Indicative**: A value with fewer than 10 source pages, which is hard to draw conclusions from. All Japanese (9 pages) and Korean (8 pages) tables in MDPBench are indicative.
- **The interval includes 0**: This data could not confirm a difference. It does not mean the two models are the same.

| When | Model | Evidence |
| --- | --- | --- |
| Tables in digital documents (Chinese) | MinerU2.5-Pro or PaddleOCR-VL-1.6 | 0.980 vs 0.976, and 0.948 vs 0.955 on OmniDocBench; difference not confirmed. In Korean, MinerU2.5-Pro was highest at 0.975 and PaddleOCR-VL-1.6 lowest of the six models at 0.902, but there are only 8 source pages (indicative). MinerU2.5-Pro also writes many unmatched tables, so use PaddleOCR-VL-1.6 if you extract only the tables |
| Photos taken rotated or at an angle | PaddleOCR-VL-1.6 (orientation classification and unwarping on) | The 29 tables in rotated photos rise 0.38 → 0.86. Oblique photos have 8 source pages, and MonkeyOCRv2-B with its own unwarping on also reaches 0.865 (indicative). Rotating photos upright before input was measured only for PaddleOCR-VL-1.6 |
| Photos taken upright | No single model | On 133 tables, PaddleOCR-VL-1.6 0.857, MonkeyOCRv2-B 0.841, MinerU2.5-Pro 0.840 (includes 16 photos read sideways because EXIF orientation was not applied; without their 35 tables the three models score 0.848, 0.833, 0.860) |
| Japanese tables (digital) | MinerU2.5-Pro (indicative) | Its mean is the highest at 0.836, but there are only 9 source pages, and the intervals for its difference from PaddleOCR-VL-1.6 and MonkeyOCRv2-B include 0 |
| Little GPU memory | Minimum requirement not measured | Depends on the fraction that vLLM (the model server) preallocates. 9.5 GB for MinerU2.5-Pro at fraction 0.25, 10.0 GB for PaddleOCR-VL-1.6 at 0.3 (877 pages of other data), 14.6 GB for MonkeyOCRv2-B at 0.2 (611 pages with results out of 624 pages of other data). PaddleOCR-VL-1.6 uses 20.4 GB with orientation classification and unwarping on (fraction 0.5). Granite Docling V2 uses 7.3 GB without vLLM |
| Mac only, no GPU | Granite Docling V2 (MLX) | Only for clean digital documents. It averages 46 s over 6 pages on the Mac, and its Korean and Chinese photo tables are the lowest of the six models (RTX 4090 values). This repository has no Mac launch files; we ran it directly with MLX to check |
| Not recommended for extracting tables from whole pages | dots.mocr, Sarashina2.2-OCR | dots.mocr scores 0 on 50 of the 236 MDPBench tables and takes 4.98 s per page. Sarashina2.2-OCR is lowest on Japanese digital tables at 0.345 (indicative) |
| Not recommended for photos | Qianfan-OCR | Japanese photo tables 0.210 (9 source pages, indicative). 11 of 27 pages generated for more than 300 s (mostly repetition), but even without them it is 0.360. Processing time is 6.98 s per page |

MonkeyOCRv2-B scores close to PaddleOCR-VL-1.6, and which one is ahead changes by group. But it has more pages that repeat the same phrase (21 of 222 pages vs 4), so if nobody checks every page, choose PaddleOCR-VL-1.6 first. The reasons for picking just one, and the conditions for using it, are in [Recommendations](#recommendations). PaddleOCR-VL-1.6 is the one this repository can start.

![Grid of table TEDS for seven models by group. The synthetic table cells are all dark, and the Japanese and photo cells are light](docs/images/en/teds-grid.png)

Figure 1 (RTX 4090): Mean table TEDS by model (rows) and data group (columns); darker is higher. "ZH (Omni)" is OmniDocBench, and the other real documents are MDPBench. PaddleOCR-VL-1.6 values are with orientation classification and unwarping off, and MonkeyOCRv2-B values are with its own unwarping on, which is its default.

- All six models transcribe clean tables almost as is (synthetic table TEDS by language 0.95\~1.00). The large differences appear in real documents.
- On Korean (8 source pages, indicative) and Chinese digital tables in real documents, PaddleOCR-VL-1.6, MonkeyOCRv2-B, MinerU2.5-Pro, and Qianfan-OCR score 0.90\~0.98. Japanese is low at 0.48\~0.84 (Sarashina2.2-OCR 0.34), but there are only 9 source pages.
- When pages are photographed with a phone, Chinese tables drop 0.11\~0.24 for all six models. On upright photos alone, the drop is 0.05\~0.18 over the three languages combined, and most models collapse on rotated photos.

| Model | Korean (60) | Japanese (48) | Chinese (219) | Processing time per page (s, RTX 4090) | Peak GPU memory (GB) | License |
| :---: | --- | --- | --- | --- | --- | --- |
| PaddleOCR-VL-1.6 (0.9B) | 0.881 | 0.618 | 0.889 | 0.78 | 14.5 | Apache-2.0 |
| MonkeyOCRv2-B (0.7B) | 0.888 | 0.597 | 0.887 | 0.73 | 23.4 | Apache-2.0 |
| MinerU2.5-Pro (1.2B) | 0.857 | 0.699 | 0.888 | 0.72 | 9.5 | Apache-2.0 (weights) |
| dots.mocr (3B) | 0.811 | 0.497 | 0.797 | 4.98 | 23.2 (preallocated) | MIT + use restrictions |
| Granite Docling V2 (2B) | 0.696 | 0.481 | 0.709 | 10.6 (one page at a time) | 7.3 | Apache-2.0 |
| Qianfan-OCR (4B) | 0.810 | 0.277 | 0.835 | 6.98 | 21.9 (preallocated) | Apache-2.0 |
| Sarashina2.2-OCR (3B), Japanese only | — | 0.323 | — | 21.0 (one page at a time) | 10.0 | MIT |

- The first three columns are mean table TEDS on real documents, with the number of ground-truth tables in parentheses. Korean and Japanese are MDPBench, Chinese is MDPBench and OmniDocBench, and digital and photographed pages are combined. The photo share and the documents differ by language, so do not compare across columns. Synthetic tables are left out because most score 0.95 or higher (Figure 1).
- Processing time per page is throughput: the total time for 679 pages sent several at a time, divided by the number of pages. It is not the response time of sending one page and waiting. The 679 pages include 253 pages of a Korean table benchmark whose scores are not reported. We sent PaddleOCR-VL-1.6 with 16 pages in flight, and MonkeyOCRv2-B, MinerU2.5-Pro, dots.mocr, and Qianfan-OCR with 8 pages in flight. Granite Docling V2 read one page at a time with Transformers rather than vLLM, so its speed cannot be compared directly with the other models ([How fast are the models and how much memory do they use?](#how-fast-are-the-models-and-how-much-memory-do-they-use)).
- GPU memory is the peak in the measured setting, not the minimum the model needs. vLLM preallocates a fixed fraction of the GPU. The fraction is 0.5 for PaddleOCR-VL-1.6 and MonkeyOCRv2-B, 0.25 for MinerU2.5-Pro, and 0.9 for dots.mocr and Qianfan-OCR. What other models in the pipeline use is added on top.

<details>
<summary>Notable points by model and table scores by dataset</summary>

Table TEDS split by dataset.

| Model | Synthetic tables (144) | OmniDocBench Chinese (91) | MDPBench (236) | of which MDPBench digital (59) |
| :---: | --- | --- | --- | --- |
| PaddleOCR-VL-1.6 | 0.980 | 0.955 | 0.806 | 0.916 |
| MonkeyOCRv2-B | 0.993 | 0.917 | 0.817 | 0.914 |
| MinerU2.5-Pro | 0.972 | 0.948 | 0.819 | 0.949 |
| dots.mocr | 0.987 | 0.935 | 0.686 | 0.789 |
| Granite Docling V2 | 0.974 | 0.829 | 0.613 | 0.790 |
| Qianfan-OCR | 0.977 | 0.942 | 0.674 | 0.850 |

- MinerU2.5-Pro wrote 99 tables with no matching ground truth. The other five of the six models wrote 4\~19, and these tables do not enter the TEDS mean. 98 came from MDPBench, and 74 of those from two exam papers and one newspaper. Many were body text blocks, such as question text, answer choices, and newspaper paragraphs, wrapped as tables. Of the 99, 51 are 2×2 or smaller, 18 are a single line (one row or one column), and 30 are larger. Filtering out small tables removes about half, but also removes real 2×2 tables such as exam score boxes (13 of 471 ground-truth tables).
- dots.mocr has many tables that score 0. Of the 236 ground-truth tables in MDPBench, 50 score 0, the most of the six models. The others have Qianfan-OCR 45, Granite Docling V2 39 (including 1 table on a page with no output), PaddleOCR-VL-1.6 23, MonkeyOCRv2-B 18, and MinerU2.5-Pro 14. Sorting the 50 by the saved outputs gives the following.
  - 18 (7 pages) are on pages where several tables were written as one. 14 came from the digital and photographed pages of one financial report (`zh-financialpaper-44`). On the digital page, five tables laid out in 2 columns were written as a single table of 57 rows and 12 columns. Most of the table text was read.
  - 17 (10 pages) are on pages that generated for around 200 s or longer and still had output that was short or cut off partway (median per page 37 s).
  - 15 (9 pages) are on pages with no table in the output at all. Some wrote the table text as body text.
  - We did not save the responses before conversion, so we cannot tell whether the table was classified as a picture or not found at all.
  - Without that one financial report, Chinese digital tables rise from 0.814 to 0.950 (32 → 27 tables). On the same 27 tables, PaddleOCR-VL-1.6 is 0.975, MinerU2.5-Pro 0.979, and MonkeyOCRv2-B 0.948. Granite Docling V2 also rises from 0.735 to 0.823.
  - It scores high on clean images with only a table (synthetic table mean 0.987), and its character error rate (median CER 0.170) is at the same level as MinerU2.5-Pro (0.173).
- Granite Docling V2 is similar to PaddleOCR-VL-1.6, MonkeyOCRv2-B, and MinerU2.5-Pro on clean digital tables (synthetic 0.974), but drops on real page layouts. At 0.613 on MDPBench and 0.829 on OmniDocBench Chinese, it is the lowest of the six models. 1 of 426 pages (a photographed Japanese magazine page) has no output. The model wrote `R&D` in the text without escaping it, so docling-core could not read the output (DocLang XML). The 1 ground-truth table on that page was counted as 0.
- For Qianfan-OCR we sent the whole page as a single request and used the document parsing prompt and generation values (temperature 0.3) from the model's cookbook as is. On Korean and Chinese digital pages and synthetic tables it is broadly similar to PaddleOCR-VL-1.6, MonkeyOCRv2-B, and MinerU2.5-Pro, but on Chinese digital tables it is 0.041 below MinerU2.5-Pro. Some pages repeated the same phrase thousands of times and generated for a long time (limit 16,384 tokens). 33 of 426 pages generated for more than 300 s on a page, mostly repetition: 11 of 27 Japanese photographed pages, 13 of 51 Chinese photographed pages, 1 Korean photographed page, and 8 digital pages (including 5 vertically written Japanese newspaper pages). In Japanese photos, all 15 tables on these pages score 0, and even the remaining 21 alone score 0.360, below PaddleOCR-VL-1.6 (0.590) and MinerU2.5-Pro (0.736). Repetition alone does not explain it. On Japanese digital pages, all 3 tables on these pages also score 0, and without them the score is 0.638 (on the same tables, PaddleOCR-VL-1.6 0.707, MinerU2.5-Pro 0.783). Chinese photos rise to 0.813 without them (PaddleOCR-VL-1.6 0.879, MinerU2.5-Pro 0.876).
- Sarashina2.2-OCR reads Japanese characters on digital pages about as well as the other models (recall 0.860), but on Japanese tables in real documents its digital pages are the lowest of the seven models (0.345), and its photos are the lowest after Qianfan-OCR (0.210) at 0.316. On digital newspaper and textbook pages it wrote only picture coordinates where the table should be and no table, and 4 of its 5 scores of 0 came from there. In a financial report it wrote two tables as one. Even without the tables that score 0, photos are low at 0.421. On Japanese synthetic tables, its 0.962 is slightly below the other models (0.980\~0.996).

</details>

## Test setup

We measured on one RTX 4090 (24 GB) and a DGX Spark (GB10, 128 GB unified memory). On the DGX Spark, dots.mocr was measured on 100 pages only (speed and same-table comparison). Qianfan-OCR and Granite Docling V2 were measured on the RTX 4090 only; for Granite Docling V2 we also read 18 pages with MLX on a Mac (M2, 16 GB) to measure speed, compared table scores against the RTX 4090 on 6 pages, and compared the output itself on 2 pages. Sarashina2.2-OCR is a Japanese model, so we measured it only on 115 Japanese pages (MDPBench digital and photographed pages, synthetic tables) on the RTX 4090. Both machines are shared with other users. We fed whole page images in the way each model's authors describe. PaddleOCR-VL-1.6's orientation classification and unwarping were off in the main measurement, and MonkeyOCRv2-B's own unwarping was on, which is its repository default. PaddleOCR-VL-1.6, MonkeyOCRv2-B, and MinerU2.5-Pro detect the layout first and read block by block, while dots.mocr, Granite Docling V2, Sarashina2.2-OCR, and Qianfan-OCR generate the whole page at once. Each condition ran once. The 95% intervals of the differences come from a bootstrap over source pages (2,000 times). Several tables on one page, or tables from one source photographed several times, are not independent, so resampling tables one by one would make the intervals narrower than they really are. For OmniDocBench, pages from the same document were treated as one. Groups with fewer than 10 sources are marked "indicative". The intervals for the Chinese groups, which have 17 sources, are also coarse.

| Data | Language | Pages | Ground-truth tables | Use |
| :---: | --- | --- | --- | --- |
| [MDPBench](https://huggingface.co/datasets/Delores-Lin/MDPBench) digital | KO, JA, ZH | 40 / 40 / 40 (pages with ground-truth tables 8 / 9 / 17) | 15 / 12 / 32 | Body text, tables |
| MDPBench photographed | KO, JA, ZH | 24 / 27 / 51 (8 / 9 / 17 source pages, three times each) | 45 / 36 / 96 | The same pages photographed with a phone |
| [OmniDocBench](https://huggingface.co/datasets/opendatalab/OmniDocBench) v1.6 | ZH | 60 | 91 | Chinese tables |
| Synthetic tables (our own) | KO, JA, ZH | 48 / 48 / 48 | 144 | Controlled experiments, figures |

We cannot show pages from the two downloaded datasets, so every figure that shows a page was made with synthetic tables.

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

- Scoring does not distinguish header cells (`<th>`) from ordinary cells (`<td>`). PaddleOCR-VL-1.6, MonkeyOCRv2-B, and MinerU2.5-Pro output tables with `<td>` only. Granite Docling V2 uses `<th>` in most tables and dots.mocr in more than half; Sarashina2.2-OCR uses it in most synthetic tables only (28 of 98 HTML tables in real documents), and Qianfan-OCR in just 66 of 434. To compare on the same basis, we read `<th>` as `<td>`.
- What we measure is the final output. The ability to find and read characters, to find tables, and to transcribe table structure and cell text all mix into one score. Intermediate results differ in form by model, so we did not produce scores per stage. We do not measure table position (bbox), reading order, or which header cell a value belongs to. Of the real-document ground truth, 76 of the 236 MDPBench tables have header cell marks (`<th>`), and OmniDocBench has none.
- Characters and cell text were compared after NFKC normalization on both sides. Full-width digits, or the difference between `㈜` and `(주)`, are not counted as errors. Writing Japanese kanji as simplified Chinese, and writing `△` as `\triangle`, are counted as errors. Rescoring with NFC only lowers group mean TEDS by at most 0.013 (Japanese digital).
- Character recall and precision count characters (a character that appears several times is counted that many times). They ignore order. CER includes order. All three use text with spaces, punctuation, and symbols (`△`, `−`, `%`, decimal points, commas) removed and lowercased, and also drop Markdown code fences and HTML tags. Characters inside tables are part of the body text. Values are computed per page; recall and precision are reported as means and CER as the median. Signs and decimal points are checked only in table scores and numeric cell accuracy. Unless noted, CER means normalized CER. It treats `−100` and `100`, or `1.25` and `125`, as the same, so strict CER is listed separately. Strict CER removes markdown marks (`#`, list marks, `**`), math delimiters (`$`), image placeholders and HTML tags from both sides and applies NFC only, so a full-width versus half-width mark also counts as an error.
- Ground-truth tables and output tables were matched one to one by how much their cell text overlaps. Rematching to maximize TEDS changes the overall mean (471 tables) by at most 0.005 and group means by at most 0.023, and the model ranking within each group stays the same.
- If a model did not write a ground-truth table, that table scores 0. Tables a model wrote that have no matching ground truth are not in the mean and were counted separately (PaddleOCR-VL-1.6 11, MonkeyOCRv2-B 19, MinerU2.5-Pro 99, dots.mocr 6, Granite Docling V2 4, Qianfan-OCR 9, and Sarashina2.2-OCR, measured on 115 Japanese pages only, 74). 53 of Sarashina2.2-OCR's 74 came from one photographed Japanese newspaper page.
- MonkeyOCRv2-B writes `![image](…)` where a picture is. Other models mark pictures with HTML tags, which the scorer removes, so we also dropped this notation from the character metrics and rescored (Korean digital precision 0.896 → 0.948, recall 0.933 → 0.923, median CER 0.100 → 0.070). Table scores are unchanged.
- Sarashina2.2-OCR and Qianfan-OCR write coordinate lines (`<bbox>…</bbox>`, `![image](<box>…</box>)`) where a picture is. We removed them before scoring, as we did with picture blocks for dots.mocr and Granite Docling V2. Table scores are the same except for one Sarashina2.2-OCR table (0.2401 → 0.2387); character precision and CER improve, and recall drops slightly (precision: Sarashina2.2-OCR Japanese digital 0.896 → 0.920, Qianfan-OCR Korean digital 0.948 → 0.959).

</details>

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

## Results

| Claim | How we checked | Pass |
| :---: | --- | --- |
| Clean tables are transcribed almost as is in all three languages. | TEDS on 144 synthetic tables | ✓ 0.95\~1.00 |
| Chinese and Korean tables in real documents are transcribed. | MDPBench digital, OmniDocBench TEDS | ✓ ZH 0.92\~0.98, KO 0.90\~0.98 (indicative). dots.mocr is ZH 0.81, Granite Docling V2 is ZH 0.74·0.83 |
| Japanese tables in real documents are transcribed. | MDPBench digital TEDS | ✗ 0.48\~0.84 (9 source pages, indicative). Sarashina2.2-OCR is 0.34 |
| Tables hold up on pages photographed with a phone. | Digital and photo pairs of the same table | ✗ ZH −0.11\~−0.24, JA −0.06\~−0.35 (Sarashina2.2-OCR −0.03), KO −0.03\~−0.33 (JA and KO indicative) |
| Photo tables recover when orientation classification and unwarping are on. | PaddleOCR-VL-1.6 on vs off | ✓ rotated photos +0.487 / ✗ upright photos −0.001 (mean) |
| Quality is the same on different devices. | Pairs of the same table on the RTX 4090 and the DGX Spark; for Granite Docling V2, the RTX 4090 and the Mac | ✓ broadly. Exceptions: MinerU2.5-Pro Korean photos −0.067 (the interval includes 0) and Chinese photos +0.017, PaddleOCR-VL-1.6 Korean digital +0.026 and photos −0.027, MonkeyOCRv2-B Japanese photos −0.060 (the interval includes 0). All are DGX Spark − RTX 4090, and most of the difference comes from one or two pages. dots.mocr is on 100 pages, Granite Docling V2 on 6 pages |

### Do clean tables come through in all three languages?

![Korean, Japanese, and Chinese synthetic table pages and the tables transcribed by four models](docs/images/en/synth-tables.jpg)

Figure 2 (RTX 4090): The top row shows our own synthetic table pages (no rules, 2-level header, with merges), and the four rows below are the tables transcribed by PaddleOCR-VL-1.6, MonkeyOCRv2-B, MinerU2.5-Pro, and Granite Docling V2. Cells that differ from the ground truth are colored. All the numbers are right, and there are three kinds of errors inside the tables. PaddleOCR-VL-1.6 and MinerU2.5-Pro wrote the `△` in the Korean table as a formula (`\triangle`). In tables without rules, PaddleOCR-VL-1.6, MonkeyOCRv2-B, and MinerU2.5-Pro are wrong in places about how many rows a merged cell (row-spanning group cell) covers. Granite Docling V2 did not write the merged cell as one cell spanning several rows but split it row by row, with the name in one row only and the other rows left blank. Only the inside of the table is colored. Outside the table on the same pages, PaddleOCR-VL-1.6 dropped the Korean unit line, and PaddleOCR-VL-1.6, MonkeyOCRv2-B, and MinerU2.5-Pro wrote `単位` in the Japanese unit line as `单位`.

Yes. On our 144 synthetic tables, all six models have a TEDS of 0.947 or higher in each language, and on structure alone most are around 0.99.

- Tables without rules were the lowest, but still 0.93\~0.98.
- Granite Docling V2's TEDS and TEDS-S are almost the same. Except for 3 of the 144 tables, all of its lost score came from structure. It is lowest on tables without rules (0.933), where it split the merged cells on the left of the table body row by row, as in Figure 2. Of the 168 merged body cells in tables without rules, Granite Docling V2 wrote 12 and MinerU2.5-Pro 78 as one cell spanning several rows, and the other models wrote 157 or more. Fewer also cover the same rows as the ground truth: PaddleOCR-VL-1.6 110, MonkeyOCRv2-B 103, MinerU2.5-Pro 34, dots.mocr 10, Qianfan-OCR 8, and Granite Docling V2 1. In the two styles with rules, all 168 in each were written as one cell spanning several rows. Horizontal merges in the top header cells were all correct except in one Granite Docling V2 table.
- In Korean, PaddleOCR-VL-1.6 (0.951) and MinerU2.5-Pro (0.947) are low mostly because of how they write `△`. On 46 and 45 of 48 pages they wrote `△` as a formula (`\triangle` or `\Delta`). Rescored with this notation and the surrounding formula marks replaced by `△`, they become 0.993 and 0.989, and the differences from MonkeyOCRv2-B (0.987) and dots.mocr (0.986) are not confirmed. The other models wrote `△` as is. If you pass the output straight to a program that reads `△` as a negative sign, the original score is the right reference; if you can replace the notation, the rescored one is.
- Of the score Granite Docling V2 lost in Korean (0.967), more than half (57%) came from merged cells in tables without rules. The rest came from tables without merges, and on four long tables (2 with horizontal rules only, 2 without rules) it wrote one extra column that does not exist.
- A high TEDS does not mean that every number is right. On one synthetic Chinese table, MonkeyOCRv2-B cut the last digit of the values in 30 cells of the last column (`70,970` → `70,97`), and the TEDS was 0.949.
- TEDS scores only the inside of the table, so a missing unit line above the table (such as `(단위: 백만원)`, "unit: million won") does not lower the score. PaddleOCR-VL-1.6 dropped this line on all 16 Korean synthetic pages without rules, and did not drop it on the 32 Korean pages with rules. In Japanese it was missing on 2 of 48 pages, and in Chinese on none. We reran one Korean page without rules and looked at the layout blocks, and no block had been detected for this line. The cause on the remaining pages was not checked. On the DGX Spark it was missing on the same 16 pages. With MonkeyOCRv2-B this line was not intact on 7 of 48 Korean pages (missing on 1 page, beginning cut off on 3 pages, replaced by an English sentence not in the source on 3 pages). MinerU2.5-Pro, dots.mocr, Granite Docling V2, and Qianfan-OCR had no pages with the line missing.
- On Japanese synthetic tables, many models wrote `単位` in the unit line as simplified Chinese `单位`. PaddleOCR-VL-1.6 did so on 46 pages, MonkeyOCRv2-B on 47, and MinerU2.5-Pro and Qianfan-OCR on 48 (all out of 48 pages), while dots.mocr, Granite Docling V2, and Sarashina2.2-OCR wrote it as is. It is a language conversion not in the source, so it counts as an error. In Japanese tables in real documents too, several models have cells where `増` is written as `增` (many in PaddleOCR-VL-1.6 and MonkeyOCRv2-B). PaddleOCR-VL-1.6 and MinerU2.5-Pro also have cells where `費` is written as `费`.
- Granite Docling V2 dropped the note line below the table on 18 of 48 Korean pages and 13 of 48 Chinese pages. Among the other models, the only case is MonkeyOCRv2-B on 1 Chinese page. Each page has only one table, so we cannot see which table a unit or note belongs to.
- Sarashina2.2-OCR was measured on Japanese synthetic tables only, and its 0.962 is slightly below the other models (0.980\~0.996).
- Synthetic tables have a white background, no tilt or noise, and only one table per page, so they are an easier condition than real documents.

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

### How do text and tables in real documents differ by language?

Character recall on digital pages is 0.91\~0.97 for Korean and Chinese and 0.83\~0.86 for Japanese ([what the metrics mean](#test-setup)). For tables too, Japanese is the lowest for every model except Granite Docling V2 (where Chinese is lower).

- On the 12 tables of the Japanese digital pages, scores are 0.48 (Qianfan-OCR)\~0.84 (MinerU2.5-Pro), and Sarashina2.2-OCR, a Japanese-only model, is at 0.34. With 9 source pages these are indicative values, and we did not find public numbers for Japanese tables elsewhere.
- MinerU2.5-Pro has the best median CER and recall for characters on Korean and Chinese digital pages (CER Korean 0.060, Chinese 0.084). For Japanese, dots.mocr has the lowest median CER (0.185). On Korean photos, however, MinerU2.5-Pro has the lowest recall of the six models at 0.732. Of the 24 Korean photos, 18 have rotation information in the photo file (an EXIF orientation tag), with the pixels lying sideways. The MinerU2.5-Pro client we used opened them without applying this tag; these 18 photos score 0.692, and the remaining 6 score 0.851. The documents differ, so the value cannot be compared directly with the rest, and we did not measure again with the tag applied. For the other models, recall on these 18 photos was not lower than on the rest. A model being weak on rotated text and a client not applying the orientation tag are separate problems, and this value includes the latter.
- PaddleOCR-VL-1.6 and MonkeyOCRv2-B also split on characters. MonkeyOCRv2-B has the lower median CER in five of six groups. PaddleOCR-VL-1.6 has the higher precision in all six groups (mean difference 0.056, interval over source pages 0.020\~0.097). Most of the precision difference comes from pages with repetition loops. Pages that repeat a phrase of 12 characters or fewer more than thirty times in a row number 21 for MonkeyOCRv2-B (9 digital, 12 photographed) and 4 for PaddleOCR-VL-1.6 (all photographed), out of 222 pages. Without just these pages, PaddleOCR-VL-1.6 is 0.955 and MonkeyOCRv2-B 0.944; also without pages more than twice as long as the ground truth (191 pages left), they are nearly the same at 0.965 and 0.963. Recall on digital pages is 0.015 higher for PaddleOCR-VL-1.6 (interval 0.003\~0.028), and on photos it is higher for MonkeyOCRv2-B, but the interval includes 0.
- On digital page tables, Granite Docling V2 is the lowest of the six models in Chinese at 0.735. Korean (0.942) and Japanese (0.747) are similar to the other models. On photos, it is the lowest of the six models in Korean and Chinese. On Japanese photos, Qianfan-OCR (0.210) and Sarashina2.2-OCR (0.316) are lower.
- Sarashina2.2-OCR's character recall in Japanese is 0.860 on digital pages, at the same level as the other models (0.845\~0.862) apart from Qianfan-OCR (0.828), and 0.722 on photos, the lowest after Qianfan-OCR (0.544) (other models 0.755\~0.788). Why its tables are low is described in the [notes by model](#summary).
- Qianfan-OCR's character recall on Korean and Chinese digital pages is 0.05\~0.06 below MinerU2.5-Pro and 0.01 below PaddleOCR-VL-1.6, and similar to MonkeyOCRv2-B (0.916, 0.922). Japanese is the lowest, at 0.828 on digital pages and 0.544 on photos, and on photos many pages repeat the same phrase and precision is also 0.585.
- CER goes up when the reading order differs from the ground truth even if the characters are right, so we report it as a per-page median and look at recall and precision alongside it.
- With strict CER, which keeps signs and decimal points, the lowest model on digital pages stays the same (MinerU2.5-Pro for Korean and Chinese, dots.mocr for Japanese). Between PaddleOCR-VL-1.6 and MonkeyOCRv2-B the order flips on Japanese digital pages, so the groups where MonkeyOCRv2-B is lower go from five to four. The table is in the numbers below.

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

| Model | Korean digital (15, indicative) | Korean photos (45, indicative) | Japanese digital (12, indicative) | Japanese photos (36, indicative) | Chinese digital (32) | Chinese photos (96) | OmniDocBench Chinese (91) |
| :---: | --- | --- | --- | --- | --- | --- | --- |
| PaddleOCR-VL-1.6 | 0.902 / 0.934 | 0.874 / 0.896 | 0.774 / 0.810 | 0.566 / 0.643 | 0.976 / 0.991 | 0.797 / 0.818 | 0.955 / 0.975 |
| MonkeyOCRv2-B | 0.954 / 0.970 | 0.866 / 0.919 | 0.773 / 0.793 | 0.538 / 0.596 | 0.949 / 0.966 | 0.838 / 0.868 | 0.917 / 0.934 |
| MinerU2.5-Pro | 0.975 / 0.986 | 0.817 / 0.892 | 0.836 / 0.854 | 0.654 / 0.737 | 0.980 / 0.992 | 0.801 / 0.845 | 0.948 / 0.968 |
| dots.mocr | 0.933 / 0.958 | 0.770 / 0.820 | 0.544 / 0.555 | 0.482 / 0.512 | 0.814 / 0.830 | 0.660 / 0.691 | 0.935 / 0.958 |
| Granite Docling V2 | 0.942 / 0.965 | 0.614 / 0.736 | 0.747 / 0.762 | 0.392 / 0.502 | 0.735 / 0.798 | 0.587 / 0.653 | 0.829 / 0.869 |
| Qianfan-OCR | 0.959 / 0.973 | 0.761 / 0.821 | 0.479 / 0.499 | 0.210 / 0.236 | 0.939 / 0.958 | 0.698 / 0.760 | 0.942 / 0.959 |
| Sarashina2.2-OCR (Japanese only) | — | — | 0.345 / 0.387 | 0.316 / 0.432 | — | — | — |

RTX 4090. For Granite Docling V2's Japanese photos, characters were counted on 26 pages, leaving out the 1 page with no output, and the 1 table on that page was counted as 0. These values were not measured with MDPBench's official metrics, so they cannot be compared directly with its leaderboard.

</details>

### How much do scores drop on photographed pages?

For all six models, Chinese tables drop by −0.11\~−0.24. This pairs the digital page and the photos of the same source table. Japanese and Korean have 9 and 8 source pages, so their values are indicative.

For most models the drop depends heavily on how the photo was taken. MDPBench records each photo's orientation in its file name.

- **Upright photos** (69 photos): The drop over the three languages combined is −0.05 for PaddleOCR-VL-1.6, −0.07 for MonkeyOCRv2-B, −0.10 for MinerU2.5-Pro and dots.mocr, −0.14 for Qianfan-OCR, and −0.18 for Granite Docling V2. For MinerU2.5-Pro, which includes photos read sideways because the EXIF tag was not applied, it is −0.08 without those tables (on the same tables, PaddleOCR-VL-1.6 −0.06, MonkeyOCRv2-B −0.07).
- **Photos rotated left, right, or upside down** (24 photos): PaddleOCR-VL-1.6 −0.49, Qianfan-OCR −0.54, MonkeyOCRv2-B −0.33, MinerU2.5-Pro −0.31, and dots.mocr and Granite Docling V2 −0.24. For the first four models, TEDS on the 29 tables falls to 0.23\~0.57. The drops have 16 source pages, and the interval for dots.mocr includes 0.
- **Oblique photos** (9 photos): Indicative, with 8 source pages.

PaddleOCR-VL-1.6 has orientation classification and unwarping (UVDoc) stages in its pipeline that can be turned on and off. This experiment ran only the 222 MDPBench pages separately under four conditions, so the off values differ slightly from the main measurement above (Chinese photos 0.807 vs 0.797). With both on, tables in rotated photos rise from 0.375 to 0.863, close to upright photos (0.864, different documents). Upright photos did not change on average (0.866 → 0.864; Korean −0.045 and Japanese +0.042 are indicative). By language, Chinese rises +0.141 and Japanese +0.121 (indicative), and Korean does not rise. Rotated photos hold 19 of the 96 Chinese tables and 8 of the 36 Japanese tables, but only 2 of the 45 Korean tables.

![Table TEDS by photo orientation with orientation classification and unwarping off and on. Rotated photos rise the most, and oblique photos also rise](docs/images/en/photo-preprocess.jpg)

Figure 3 (RTX 4090, PaddleOCR-VL-1.6): TEDS of photo tables split by photo orientation, with lines connecting the values with orientation classification and unwarping off (blue) and on (orange). Table means over the three languages combined. Rotated photos rise from 0.38 to 0.86, close to upright photos, and the mean for upright photos stays the same. Oblique photos also rose, but they are indicative with 8 source pages.

- The gain on rotated photos came from orientation classification (orientation only +0.448, unwarping only +0.087).
- Unwarping helped on oblique photos (+0.204, 8 source pages), but that is indicative. On digital pages nothing changed by more than 0.02 except Japanese with unwarping only (+0.025, 9 source pages, the interval includes 0), so we could not confirm a gain. Mean character recall on Chinese digital pages dropped slightly, from 0.933 to 0.922.
- On upright Korean photos, turning both on lowered the score slightly (−0.045, 8 source pages, indicative). If you can pick out only the photos taken rotated or at an angle, turn it on for those. If you cannot tell photos apart, leave it on all the time. The mean over the 177 photo tables rises from 0.773 to 0.870 when on.
- Qianfan-OCR, MonkeyOCRv2-B, and MinerU2.5-Pro also drop a lot on rotated photos, so turning the photos upright first may help, but we did not measure it.

<details>
<summary>Numbers: photo drop and preprocessing effect</summary>

Photo − digital TEDS: the difference between pairs of the same source table, with the 95% interval over source pages. Several photos of one table were averaged so that each table counts as one difference. Parentheses show the number of tables and source pages.

| Model | Japanese (12 / 9, indicative) | Korean (15 / 8, indicative) | Chinese (32 / 17) | Upright photos, three languages (57 / 32) |
| :---: | --- | --- | --- | --- |
| PaddleOCR-VL-1.6 | −0.208 | −0.028 | −0.180 [−0.311, −0.086] | −0.054 [−0.103, −0.006] |
| MonkeyOCRv2-B | −0.235 | −0.088 | −0.111 [−0.209, −0.045] | −0.072 [−0.117, −0.031] |
| MinerU2.5-Pro | −0.182 | −0.159 | −0.179 [−0.266, −0.101] | −0.098 [−0.148, −0.044] |
| dots.mocr | −0.062 | −0.163 | −0.154 [−0.311, −0.028] | −0.098 [−0.188, −0.011] |
| Granite Docling V2 | −0.345 | −0.328 | −0.149 [−0.261, −0.059] | −0.176 [−0.255, −0.098] |
| Qianfan-OCR | −0.269 | −0.198 | −0.241 [−0.390, −0.132] | −0.140 [−0.214, −0.076] |
| Sarashina2.2-OCR (Japanese only) | −0.029 | — | — | — |

TEDS of photo tables split by photo orientation. Parentheses show the number of tables and source pages. Languages are combined, and the mix of photo orientations differs by language, so use these only to compare models on the same tables.

| Model | Upright (133 / 32) | Rotated (29 / 16) | Oblique (15 / 8, indicative) |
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
| Oblique (15 / 8, indicative) | +0.060 | +0.204 | +0.210 |
| Upright (133 / 32) | −0.012 [−0.030, +0.000] | +0.005 [−0.025, +0.037] | −0.001 [−0.036, +0.033] |

TEDS difference for PaddleOCR-VL-1.6 preprocessing, condition − off (222 MDPBench pages, each condition once).

| Group (tables) | Orientation classification only | Unwarping only | Both |
| :---: | --- | --- | --- |
| Chinese photos (96) | +0.110 [+0.028, +0.226] | +0.055 [+0.013, +0.120] | +0.141 [+0.052, +0.269] |
| Japanese photos (36, indicative) | +0.039 | +0.053 | +0.121 |
| Korean photos (45, indicative) | +0.006 | −0.022 | −0.017 |
| Chinese digital (32) | −0.000 | −0.007 [−0.027, +0.010] | −0.007 [−0.027, +0.010] |

In the preprocessing experiment, the photo − digital difference with it off is −0.229 for Japanese, −0.050 for Korean, and −0.165 for Chinese, and with both on it is −0.127, −0.066, and −0.017.

This amounts to running the same setting (preprocessing off) twice, so it also shows the variation between runs. Table TEDS, from the main measurement → the off condition of the preprocessing experiment, is Korean digital 0.902 → 0.928, photos 0.874 → 0.878, Japanese digital 0.774 → 0.778, photos 0.566 → 0.550, Chinese digital 0.976 → 0.972, and photos 0.797 → 0.807. The largest is 0.026 for Korean digital, which has only 15 tables, and the rest are 0.016 or less, so differences close to the 0.02 we used as the threshold between models could change on a rerun.

Processing time per page was 0.92 s off, 0.81 s with orientation classification, 1.12 s with unwarping, and 1.03 s with both.

</details>

### Where do the models differ?

There are few places where a difference between models can be confirmed. We paired the same ground-truth tables and compared 168 pair-group combinations across the seven models, and counted as differences only the 33 whose 95% interval over source pages does not include 0, whose difference is 0.02 or more, and which have 10 or more source pages. The 0.02 threshold was set for readability and there is no multiple-comparison correction, so treat these as exploratory results.

- The difference between Granite Docling V2 and the other models is the clearest. On Chinese digital pages and photos it is 0.21\~0.25 below PaddleOCR-VL-1.6, MonkeyOCRv2-B, and MinerU2.5-Pro, and on OmniDocBench Chinese 0.09\~0.13 below. Without the one financial report, the gap is 0.12\~0.16 on digital pages and 0.12\~0.18 on photos, and the difference from PaddleOCR-VL-1.6 on photos is not confirmed. On OmniDocBench it is also below dots.mocr (0.106) and Qianfan-OCR (0.113).
- On Chinese photos, Qianfan-OCR is 0.10\~0.14 below PaddleOCR-VL-1.6, MonkeyOCRv2-B, and MinerU2.5-Pro. On Chinese digital pages it is 0.041 below MinerU2.5-Pro, and a difference from the other two was not confirmed. The difference on Japanese photos (0.19\~0.44) is larger, but it is indicative with 9 source pages.
- On Chinese digital pages, dots.mocr is 0.166 below MinerU2.5-Pro. One financial report (`zh-financialpaper-44`) accounts for most of this difference, and without that one it shrinks to 0.950 vs 0.979. On photos it is also 0.14\~0.18 below the three models, but the interval includes 0. Korean and Japanese photos and digital pages are indicative.
- Among PaddleOCR-VL-1.6, MonkeyOCRv2-B, and MinerU2.5-Pro, almost no difference was confirmed on real documents. The only one is that MinerU2.5-Pro is 0.031 above MonkeyOCRv2-B on Chinese digital pages.
- On Korean synthetic tables, MonkeyOCRv2-B, dots.mocr, and Qianfan-OCR come out 0.03\~0.04 above PaddleOCR-VL-1.6 and MinerU2.5-Pro, and this difference disappears when the `△` notation is aligned ([clean tables](#do-clean-tables-come-through-in-all-three-languages)).
- Japanese real documents are all indicative, with 9 source pages. Sarashina2.2-OCR was below the other models except for Qianfan-OCR's photos. On synthetic Japanese tables it is 0.02\~0.03 below PaddleOCR-VL-1.6, MonkeyOCRv2-B, MinerU2.5-Pro, and dots.mocr.
- On characters, PaddleOCR-VL-1.6 and MonkeyOCRv2-B behave differently. PaddleOCR-VL-1.6 has higher precision, and MonkeyOCRv2-B came out with higher recall on photos, but the difference was not confirmed.

<details>
<summary>Numbers: differences paired on the same tables</summary>

P is PaddleOCR-VL-1.6, M is MonkeyOCRv2-B, U is MinerU2.5-Pro, and D is dots.mocr. Each cell is the mean TEDS difference, first model − second model, and bold values are differences by the criteria above. Differences smaller than 0.02 are not bold even when the interval excludes 0, as in synthetic Japanese and Chinese. Groups with fewer than 10 source pages are indicative. Values are scored without replacing `△`. Parentheses show the number of source pages (source documents for OmniDocBench). All are RTX 4090 results.

| Group | Pairs (sources) | U − P | U − M | D − P | D − M | D − U | M − P |
| :---: | --- | --- | --- | --- | --- | --- | --- |
| MDPBench Japanese | 12 (9) | +0.062 (indicative) | +0.063 (indicative) | −0.230 (indicative) | −0.229 (indicative) | −0.292 (indicative) | −0.001 (indicative) |
| MDPBench Japanese photos | 36 (9) | +0.088 (indicative) | +0.116 (indicative) | −0.084 (indicative) | −0.057 (indicative) | −0.172 (indicative) | −0.027 (indicative) |
| MDPBench Korean | 15 (8) | +0.074 (indicative) | +0.021 (indicative) | +0.031 (indicative) | −0.021 (indicative) | −0.042 (indicative) | +0.052 (indicative) |
| MDPBench Korean photos | 45 (8) | −0.057 (indicative) | −0.050 (indicative) | −0.104 (indicative) | −0.096 (indicative) | −0.047 (indicative) | −0.008 (indicative) |
| MDPBench Chinese | 32 (17) | +0.003 | **+0.031** | −0.163 | −0.135 | **−0.166** | −0.028 |
| MDPBench Chinese photos | 96 (17) | +0.004 | −0.037 | −0.137 | −0.178 | −0.141 | +0.041 |
| OmniDocBench Chinese | 91 (55) | −0.006 | +0.031 | −0.019 | +0.018 | −0.013 | −0.037 |
| Synthetic Japanese | 48 (48) | −0.010 | −0.012 | −0.007 | −0.010 | +0.002 | +0.002 |
| Synthetic Korean | 48 (48) | −0.005 | **−0.040** | **+0.034** | −0.001 | **+0.039** | **+0.035** |
| Synthetic Chinese | 48 (48) | −0.008 | −0.010 | −0.005 | −0.007 | +0.003 | +0.002 |

G is Granite Docling V2. The table on the 1 Japanese photographed page for which Granite Docling V2 produced no output is left out of the pairs (36 → 35).

| Group | Pairs (sources) | G − P | G − M | G − U | G − D |
| :---: | --- | --- | --- | --- | --- |
| MDPBench Japanese | 12 (9) | −0.026 (indicative) | −0.026 (indicative) | −0.088 (indicative) | +0.204 (indicative) |
| MDPBench Japanese photos | 35 (9) | −0.174 (indicative) | −0.150 (indicative) | −0.269 (indicative) | −0.092 (indicative) |
| MDPBench Korean | 15 (8) | +0.040 (indicative) | −0.012 (indicative) | −0.033 (indicative) | +0.009 (indicative) |
| MDPBench Korean photos | 45 (8) | −0.260 (indicative) | −0.252 (indicative) | −0.202 (indicative) | −0.156 (indicative) |
| MDPBench Chinese | 32 (17) | **−0.241** | **−0.214** | **−0.244** | −0.079 |
| MDPBench Chinese photos | 96 (17) | **−0.210** | **−0.251** | **−0.214** | **−0.073** |
| OmniDocBench Chinese | 91 (55) | **−0.126** | **−0.088** | **−0.119** | **−0.106** |
| Synthetic Japanese | 48 (48) | −0.014 | −0.016 | −0.004 | −0.006 |
| Synthetic Korean | 48 (48) | +0.016 | −0.020 | **+0.020** | −0.019 |
| Synthetic Chinese | 48 (48) | −0.020 | **−0.021** | −0.011 | −0.014 |

S is Sarashina2.2-OCR (Japanese only). There are 35 photo pairs with Granite Docling V2.

| Group | Pairs (sources) | S − P | S − M | S − U | S − D | S − G |
| :---: | --- | --- | --- | --- | --- | --- |
| MDPBench Japanese | 12 (9) | −0.429 (indicative) | −0.428 (indicative) | −0.491 (indicative) | −0.199 (indicative) | −0.403 (indicative) |
| MDPBench Japanese photos | 36 (9) | −0.250 (indicative) | −0.223 (indicative) | −0.338 (indicative) | −0.166 (indicative) | −0.083 (indicative) |
| Synthetic Japanese | 48 (48) | **−0.031** | **−0.033** | **−0.022** | **−0.024** | −0.018 |

Q is Qianfan-OCR. There are 35 Japanese photo pairs with Granite Docling V2.

| Group | Pairs (sources) | Q − P | Q − M | Q − U | Q − D | Q − G | Q − S |
| :---: | --- | --- | --- | --- | --- | --- | --- |
| MDPBench Japanese | 12 (9) | −0.295 (indicative) | −0.294 (indicative) | −0.357 (indicative) | −0.065 (indicative) | −0.269 (indicative) | +0.134 (indicative) |
| MDPBench Japanese photos | 36 (9) | −0.356 (indicative) | −0.328 (indicative) | −0.444 (indicative) | −0.272 (indicative) | −0.187 (indicative) | −0.106 (indicative) |
| MDPBench Korean | 15 (8) | +0.057 (indicative) | +0.005 (indicative) | −0.017 (indicative) | +0.026 (indicative) | +0.016 (indicative) |  |
| MDPBench Korean photos | 45 (8) | −0.113 (indicative) | −0.106 (indicative) | −0.056 (indicative) | −0.009 (indicative) | +0.146 (indicative) |  |
| MDPBench Chinese | 32 (17) | −0.037 | −0.010 | **−0.041** | +0.125 | **+0.204** |  |
| MDPBench Chinese photos | 96 (17) | **−0.099** | **−0.140** | **−0.103** | +0.038 | +0.112 |  |
| OmniDocBench Chinese | 91 (55) | −0.013 | +0.024 | −0.007 | +0.006 | **+0.113** |  |
| Synthetic Japanese | 48 (48) | −0.011 | −0.014 | −0.002 | −0.004 | +0.002 | +0.020 |
| Synthetic Korean | 48 (48) | **+0.026** | −0.010 | **+0.030** | −0.009 | +0.010 |  |
| Synthetic Chinese | 48 (48) | **−0.022** | **−0.023** | −0.013 | −0.017 | −0.002 |  |

</details>

### Do the models invent or miss tables?

The TEDS mean counts only ground-truth tables and gives no penalty for output tables with no matching ground truth. On the 327 ground-truth tables in real documents, we separately measured how well output tables with matching content are found. This is not a detection score based on position.

| Model | Unmatched output tables | Content-match precision | Content-match recall | TEDS 0.5 or higher | TEDS 0.9 or higher | Mean TEDS | TEDS counting unmatched output tables as 0 |
| :---: | --- | --- | --- | --- | --- | --- | --- |
| PaddleOCR-VL-1.6 | 11 | 0.965 | 0.930 | 0.890 | 0.709 | 0.847 | 0.820 |
| MonkeyOCRv2-B | 19 | 0.942 | 0.942 | 0.878 | 0.667 | 0.845 | 0.798 |
| MinerU2.5-Pro | 99 | 0.760 | 0.957 | 0.902 | 0.697 | 0.855 | 0.656 |
| dots.mocr | 6 | 0.979 | 0.847 | 0.801 | 0.584 | 0.755 | 0.742 |
| Granite Docling V2 | 4 | 0.986 | 0.869 | 0.713 | 0.434 | 0.673 | 0.665 |
| Qianfan-OCR | 9 | 0.969 | 0.859 | 0.783 | 0.581 | 0.748 | 0.728 |

- Unmatched output tables include both tables not in the ground truth and the leftover pieces when one ground-truth table was written in several pieces. Pieces with 95% or more of their cell text inside one ground-truth table number 14 of 19 for MonkeyOCRv2-B, 4 for MinerU2.5-Pro, 3 for dots.mocr, and 2 for Granite Docling V2; PaddleOCR-VL-1.6 and Qianfan-OCR have none. Most of MinerU2.5-Pro's 99 remain even without the pieces.
- Content-match recall is the share of ground-truth tables that have a match, and precision is the share of output tables that have a match. It is a loose criterion that counts a table as found when only a little of the content matches, so we also give the share of ground-truth tables with TEDS of 0.5 or higher and 0.9 or higher.
- TEDS counting unmatched output tables as 0 is the sum of ground-truth table scores divided by (327 ground-truth tables + the number of unmatched output tables). The penalty is the same as adding one ground-truth table with a score of 0 for each unmatched table, so pieces of a split table are penalized too. We defined this value ourselves, so it cannot be compared with other benchmarks.
- Tables written on the 86 pages with no ground-truth table were also counted as unmatched output tables (MinerU2.5-Pro 6, the others 1\~2).
- MinerU2.5-Pro has the highest content-match recall (differences from PaddleOCR-VL-1.6 and MonkeyOCRv2-B not confirmed) but many unmatched output tables. The ranking among the other five models is the same when unmatched output tables are counted.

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

### Can the numbers in tables be used as is?

TEDS measures how similar the whole table is, so it does not drop much even if one number shifts to another cell or loses its last digit. On the 8,806 ground-truth cells in real documents that hold only numbers (years and serial numbers included, cells mixed with units or letters excluded), we measured the share with the same value at the same position after aligning rows and columns. Values with or without commas and different negative notations (`−`, `△`, parentheses) count as the same, and a different sign counts as wrong. All cells of tables with no match (not written, or split into or merged with several tables) were counted as missing.

| Model | All real documents | Digital | Photos | At another position | Wrong value | Missing (not in any other table on the page either) |
| :---: | --- | --- | --- | --- | --- | --- |
| PaddleOCR-VL-1.6 | 95.8% | 98.7% | 93.3% | 1.3% | 1.1% | 1.9% (1.6%) |
| MinerU2.5-Pro | 91.4% | 99.3% | 84.4% | 1.9% | 2.9% | 3.8% (2.2%) |
| MonkeyOCRv2-B | 91.0% | 96.5% | 86.3% | 1.9% | 1.2% | 5.8% (1.8%) |
| Qianfan-OCR | 88.6% | 97.8% | 80.6% | 2.6% | 1.3% | 7.6% (7.1%) |
| dots.mocr | 80.4% | 91.6% | 70.7% | 2.2% | 1.2% | 16.2% (4.0%) |
| Granite Docling V2 | 74.6% | 84.1% | 66.3% | 4.4% | 5.7% | 15.4% (4.4%) |

- "At another position" is when the value is in a different cell of the matched table, and it includes values that are equal by chance. The value outside the parentheses under missing is every cell not at its position, and the value in parentheses is the cells whose value is not in any other table on the page either. For MonkeyOCRv2-B, dots.mocr, and Granite Docling V2, about 70% or more of the missing cells had their value in another table on the same page (including values equal by chance).
- Overall PaddleOCR-VL-1.6 is the highest (on digital, MinerU2.5-Pro is), but the interval for its difference from MonkeyOCRv2-B includes 0. For MinerU2.5-Pro (−0.044) and dots.mocr (−0.153) the upper end of the interval touches 0, so they are borderline. Granite Docling V2 and Qianfan-OCR are below PaddleOCR-VL-1.6 (−0.212, −0.072).
- 22% of the numeric cells came from one financial report (`zh-financialpaper-44`). Without it, dots.mocr rises to 92.3% and its difference from PaddleOCR-VL-1.6 (94.9%) is not confirmed. Granite Docling V2 is at 83.6% even without it.
- On the 144 synthetic tables (13,932 numeric cells), all six models have the right value in 99.5% or more. However, PaddleOCR-VL-1.6 wrote `△` as `\triangle` or `\Delta` in 3.5% and MinerU2.5-Pro in 3.7%, and Qianfan-OCR dropped the thousands separator in 5.0%. The values are the same, but the characters differ from the source.
- Even among real-document tables with TEDS of 0.95 or higher, some have at least one wrong numeric cell: 11 of 132 for Qianfan-OCR, and 4\~5 of 93\~152 for the other models (counting only tables with numeric cells). In one of these tables, six models wrote the same two cells identically as `68` and `54`, different from the ground truth (`6824`, `5420`), so the problem may be in the ground truth.
- We also computed grid-based similarity (GriTS-Con) and neighboring-cell relations (F1), but GriTS-Con has a correlation of 0.98 with TEDS on real documents (0.95 without the ground-truth tables that were not found), so we do not report them separately.

### How fast are the models and how much memory do they use?

Throughput on the RTX 4090 is similar for PaddleOCR-VL-1.6, MonkeyOCRv2-B, and MinerU2.5-Pro at 0.72\~0.78 s per page (settings with 16 and 8 pages in flight and different vLLM preallocation fractions), and dots.mocr is more than 6 times slower at 4.98 s. Time per page is throughput, not the time you wait for one page. Qianfan-OCR is the slowest of the vLLM models at 6.98 s, and the 33 pages that generated for more than 300 s (mostly repetition) took 36% of the total generation time. Granite Docling V2 and Sarashina2.2-OCR read one page at a time with Transformers, so they cannot be compared directly with the other models. Sarashina2.2-OCR is not supported by vLLM. The DGX Spark was slower than the RTX 4090 by 2.5 times for MonkeyOCRv2-B, 2.8 times for MinerU2.5-Pro, and 3.2 times for dots.mocr. Memory cannot be read as a ranking because each model preallocates a different fraction ([Summary](#summary)).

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

The table above is the response time per page (s) on the RTX 4090 for the 426 pages whose scores we report (for Granite Docling V2, the 425 pages with output). It was measured while several pages were in flight, so it is longer than sending one page alone, and the number of requests in flight differs, so do not compare models with each other. The only page that failed to respond because of an error is 1 page of Granite Docling V2. Percentiles use the nearest rank. For Qianfan-OCR, MonkeyOCRv2-B, and dots.mocr, some pages take a long time and p95 is 4\~14 times p50.

- "679 pages (s)" is the time from the first request to the last response. Only for Granite Docling V2 is it the sum of generation times per page. Memory is the MiB value divided by 1,024.
- PaddleOCR-VL-1.6 on the DGX Spark was measured with the layout model on the CPU, so it cannot be used as is to compare devices.
- dots.mocr generates all the blocks of a page at once, with one request per page. With 8 pages in flight, an average of just over 7 requests ran together on the server and the KV cache was only 20% used on average. More requests in flight might be faster, but we did not measure it. The 100 pages on the DGX Spark were picked from the 679-page list at even intervals to match the group proportions, and on the RTX 4090 the generation time per page of these 100 pages was within 4% of the 679-page average.
- MinerU2.5-Pro was broadly the same on different devices. 416 of the 471 tables (including synthetic tables) had the same score, and overall TEDS is 0.888 on the DGX Spark and 0.891 on the RTX 4090. On Korean photos the DGX Spark was 0.067 lower, but the interval includes 0 (8 source pages), and on Chinese photos it was 0.017 higher. The Korean difference came from one photographed page whose whole output changed, so that 4 tables on that page failed together. For dots.mocr, 64 of the 74 tables on the scored pages among the 100 were the same, and one Chinese photographed page produced no table on the DGX Spark even after generating for 570 s (on the RTX 4090 too, only one of its two tables had a match, with TEDS 0.729).
- For PaddleOCR-VL-1.6 and MonkeyOCRv2-B, no device difference was confirmed in most groups. The groups where the interval over source pages of the paired difference on the same tables (RTX 4090 − DGX Spark) excludes 0 are all Korean groups with 8 source pages (PaddleOCR-VL-1.6 digital −0.026 and photos +0.027, MonkeyOCRv2-B photos −0.017), and the end of the interval touches 0, so they are indicative.
- We could not use the vLLM path that the Granite Docling V2 model card describes. The card requires vLLM nightly, and new nightlies are released only for CUDA 13 drivers, so they could not run on the RTX 4090 (CUDA 12.9). With the Transformers backend of vLLM 0.32 the server came up and answered, but its output differed from Transformers, for example with duplicated columns in tables. So we read one page at a time following the card's Transformers example, and the time per page cannot be compared directly with the other models, which had several pages in flight.
- Granite Docling V2's Mac results (MLX) were the same as the RTX 4090 (Transformers) as far as we checked. The table scores of the 6 pages were all the same, and on the 2 pages we checked the output was identical to the byte. The RTX 4090 read the same 6 pages at 7.7 s per page, so the Mac is about 6 times slower. The 12 synthetic table pages took 69 s per page.
- We did not measure the other models on a Mac, and they all install for Linux and NVIDIA GPUs.

## Recommendations

### If you pick only one, PaddleOCR-VL-1.6

If you pick only one for document processing where people cannot check every result, it is PaddleOCR-VL-1.6. It was not chosen on table scores. Mean TEDS on real-document tables is 0.847 for PaddleOCR-VL-1.6, 0.845 for MonkeyOCRv2-B, and 0.855 for MinerU2.5-Pro, and the intervals for all three pairs include 0. The criteria below were chosen after seeing the results, and each of the three models is ahead on other items.

- **MonkeyOCRv2-B has many repetition loops.** 21 pages repeat the same phrase at length, against 4 for PaddleOCR-VL-1.6 (interval of the difference 5\~30 pages).
- **MinerU2.5-Pro has many unmatched output tables and wrong values.** 99 against 11, and numeric cells with a wrong value are 2.9% against 1.1% (both intervals exclude 0). 74 of the 99 came from two exam papers and one newspaper. These two do not separate PaddleOCR-VL-1.6 from MonkeyOCRv2-B (5 unmatched tables without the split pieces, 1.2% wrong values).
- **PaddleOCR-VL-1.6 is the only one we measured with the step that turns photos upright.** The mean over the 177 photo tables rises from 0.773 to 0.870 with orientation classification and unwarping on, 0.09 above MonkeyOCRv2-B with only its own unwarping on (0.784) and MinerU2.5-Pro without preprocessing (0.775, including 18 photos read sideways because EXIF orientation was not applied) (the intervals exclude 0). The difference comes from rotated photos, and upright photos do not separate them. Adding orientation classification in front of the other models could narrow it.

If there are no photos and no exam papers or newspapers, MinerU2.5-Pro is an equal candidate.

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

- A page that repeats is one that repeats a phrase of 12 characters or fewer more than thirty times in a row (the difference from MinerU2.5-Pro was not confirmed). "Orientation and unwarping on" values are all from the preprocessing experiment on 222 MDPBench pages, and the rest are from the main measurement (the off condition of the experiment is 0.375 on rotated photos and 0.773 on all photos). Memory depends on the fraction vLLM preallocates (0.5 for the first two models and 0.25 for MinerU2.5-Pro in our measurements), and there is no advantage in processing time.
- There are also items where PaddleOCR-VL-1.6 is behind. Its share of exact-match tables is 0.073 below MinerU2.5-Pro (interval 0.024\~0.124). It has the most tables scoring 0 of the three, but the interval for the difference from MinerU2.5-Pro ends at 0, and the difference from MonkeyOCRv2-B was not confirmed. Character error rate (median CER) is lower for MonkeyOCRv2-B in five of six groups, and its Korean digital tables came out the lowest of the six models at 0.902 (8 source pages, indicative). On Korean and Chinese digital pages, MinerU2.5-Pro is higher on characters.
- The problems left in use are as follows. The `△` written as a formula can be replaced. The unit line above Korean tables without rules (all 16 synthetic pages) is not in the output and cannot be recovered, so for Korean tables add a step that checks whether the unit line is present. It writes Japanese `単位` as `单位` (46 of 48 synthetic pages), and none of the three models distinguishes header cells.
- In this repository, orientation classification and unwarping are set per request with `straighten`. If you can tell photos apart, turn it on only for photos; if not, leave it on. When on, tables in upright Korean photos drop by 0.045 (interval 0.002\~0.109, 8 source pages, indicative), character recall on Chinese digital pages goes from 0.933 to 0.922, GPU memory rises to 20.4 GB, and time per page rises from 0.92 s to 1.03 s (222 pages).

### When using the other models

The choices that include the other models are in the table in the [Summary](#summary). Below are the conditions to know when using them.

- **MinerU2.5-Pro**: It writes many unmatched tables. On real-document tables the precision of its output tables is 0.760 (the other five models 0.94\~0.99), and counting unmatched output tables as 0 lowers its mean TEDS from 0.855 to 0.656. If you extract only the tables, choose another model or add post-processing that filters out unmatched output tables. Filtering out 2×2 or smaller removes about half, but real small tables such as exam score boxes disappear too. Its character recall on Korean photos is low at 0.73, a value that includes the effect of feeding the photos without applying EXIF orientation ([text and tables](#how-do-text-and-tables-in-real-documents-differ-by-language)). Rotate phone photos to their EXIF orientation before feeding them.
- **PaddleOCR-VL-1.6**: If you can pick out photos taken rotated or at an angle, turn orientation classification and unwarping on only for those; otherwise leave them on all the time ([previous section](#if-you-pick-only-one-paddleocr-vl-16)). We could not confirm a gain on upright photos and digital pages, and did not measure scans. Japanese photo tables are 0.671 with preprocessing on (0.550 off, preprocessing experiment, indicative with 9 source pages), and the highest without preprocessing is MinerU2.5-Pro at 0.654.
- **Qianfan-OCR**: On Korean and Chinese digital documents it is broadly similar to PaddleOCR-VL-1.6, MonkeyOCRv2-B, and MinerU2.5-Pro, but on Chinese digital tables it is 0.041 below MinerU2.5-Pro, and at 6.98 s per page it is about 9 times slower. It uses `<th>` in only some tables (66 of 434). We do not recommend it for photos, especially Japanese photos ([notes by model](#summary)).
- **Granite Docling V2**: It marks header cells with `<th>`. In tables without rules it splits the merged cells on the left row by row, so post-processing is needed.
- **dots.mocr**: When a page has several tables, it sometimes writes them as one. On a clean image with a single table, its synthetic table mean of 0.987 is second to MonkeyOCRv2-B (0.993).

## Reading a page

In the Gradio UI, upload one page image and press `Run Workflow`. With the API, call it like this:

```bash
curl localhost:8090/api/workflows/runs \
  -F workflow_id=recognize-page -F wait_for_completion=true -F output_only=true \
  -F "input.image=@page.png;type=application/octet-stream"
```

The body text comes back as Markdown, with the tables as HTML inside it. For pages taken rotated or at an angle, turn on orientation classification and unwarping. In Gradio check `straighten`; with the API, call it like this:

```bash
curl localhost:8090/api/workflows/runs \
  -F workflow_id=recognize-page -F wait_for_completion=true -F output_only=true \
  -F input.straighten=true \
  -F "input.image=@page.png;type=application/octet-stream"
```

The measurements call the same versions of PaddleOCR's Python pipeline directly. The yml in this repository serves the same pipeline through the PaddleX server; we did not measure the speed and memory of this setup separately.

## Limitations and what we did not measure

### Limitations of the models

- Tables drop on pages photographed with a phone (Chinese −0.11\~−0.24, Japanese −0.06\~−0.35, Korean −0.03\~−0.33; Japanese and Korean are indicative, with fewer than 10 source pages). PaddleOCR-VL-1.6, Qianfan-OCR, MonkeyOCRv2-B, and MinerU2.5-Pro drop especially far on rotated photos (−0.31\~−0.54).
- On Japanese digital pages the body text is the lowest of the three languages, and tables are also the lowest for every model except Granite Docling V2 (where Chinese is lower at 0.735) (recall 0.83\~0.86, tables 0.48\~0.84). Sarashina2.2-OCR, a Japanese-only model, did not make up for this weakness either (tables 0.34). Qianfan-OCR is at 0.48 on Japanese digital page tables.
- MonkeyOCRv2-B used 23.4 GB of GPU memory in the measured setting (vLLM fraction 0.5, 8 pages in flight).
- dots.mocr has the most tables scoring 0 on MDPBench (50 of 236). On 16 of the 136 pages with ground-truth tables it wrote no table at all (Qianfan-OCR too, on 22 pages). It also sometimes writes side-by-side tables as one. At 4.98 s per page it is more than 6 times slower than PaddleOCR-VL-1.6, MonkeyOCRv2-B, and MinerU2.5-Pro (8 pages in flight).
- MinerU2.5-Pro wraps body text such as question text, answer choices, and newspaper paragraphs as tables in exam papers and newspapers (98 unmatched tables on MDPBench, the other models 4\~12). 30 of the 99 in total are not small tables.
- PaddleOCR-VL-1.6 and MinerU2.5-Pro write `△` as a formula (`\triangle` or `\Delta`) (53 and 54 of the pages with `△` in the ground truth, mostly Korean synthetic tables). Scoring with only this notation replaced raises the Korean synthetic table score by about 0.04.
- In tables without rules, Granite Docling V2 does not write the merged cells on the left as one cell spanning several rows but splits them row by row (156 of the 168 merged body cells in synthetic tables). Its output is XML (DocLang), so if a single `&` in the text is not escaped, docling-core cannot read that whole page (1 of 426 pages).
- Sarashina2.2-OCR treats tables on digital newspaper and textbook pages as pictures (coordinate lines), and sometimes writes two tables as one. vLLM does not support it, so it reads one page at a time and takes 21.0 s per page.
- Qianfan-OCR sometimes repeats the same phrase thousands of times and generates for a long time (33 of 426 pages generated for more than 300 s, mostly photos, and 11 of 27 Japanese photographed pages). It is the lowest on Japanese photos, with tables at 0.21 and character recall at 0.54.
- PaddleOCR-VL-1.6, MonkeyOCRv2-B, and MinerU2.5-Pro output tables with `<td>` only. If you need header marks that separate column names from values, extra post-processing is required.

### At which stage do failures show up?

The failures you see differ by how the model reads a page. Below is what we observed, and the last column says whether the stage of the cause was confirmed. This does not mean the way of reading itself is the cause.

| Observation | Model | How it reads | Cause confirmed? |
| --- | --- | --- | --- |
| Missing unit line above the table | PaddleOCR-VL-1.6 | Layout detection, then block by block | Confirmed on one page that there is no layout block. Not confirmed on the rest |
| Wraps body text as tables | MinerU2.5-Pro | Layout detection, then block by block | Not confirmed |
| Merges several tables into one | dots.mocr | Whole-page generation | Confirmed in the output. Reason in the generation stage not confirmed |
| Repeats the same phrase (222 MDPBench pages) | MonkeyOCRv2-B 21 pages, MinerU2.5-Pro 9 pages (short), PaddleOCR-VL-1.6 4 pages | Layout detection, then block by block | Confirmed in the output. Reason not confirmed |
| Repeats the same phrase and generates for more than 300 s | Qianfan-OCR | Whole-page generation | Confirmed in generation time and output. Finish reason was not saved, so not confirmed |
| Splits merged cells row by row | Granite Docling V2 | Whole-page generation | Confirmed in the output. Whether the model or the conversion split them is not confirmed, because responses before conversion were not kept |
| Fails to read the whole page | Granite Docling V2 | Whole-page generation | Confirmed (`&` was not escaped, so docling-core could not read the XML) |

### What we did not measure

- Sarashina2.2-OCR is a Japanese model, so we measured it only on Japanese pages.
- Qianfan-OCR was run only with the cookbook's generation values (temperature 0.3). We did not test other generation values that could reduce repetition (greedy, repetition penalty).
- Granite Docling V2, Qianfan-OCR, and Sarashina2.2-OCR were not measured on the DGX Spark, and Granite Docling V2 read only 18 pages on the Mac. We also did not measure speed with several pages in flight through vLLM.
- The values were not measured with each benchmark's official metrics. Tables were scored with our TEDS, and we picked only some of the pages (MDPBench digital pages include pages without tables, and the rest are only pages with tables). So they cannot be compared directly with scores on public leaderboards.
- There are few real-document sources (MDPBench Korean 8 pages, Japanese 9 pages, Chinese 17 pages, OmniDocBench 55 documents). The photos are the same sources photographed three times each, so more tables does not mean new documents. Korean and Japanese are all indicative, and even in Chinese one source moves the group mean by around 0.1 (dots.mocr, Granite Docling V2).
- There are 19 photos with an EXIF orientation tag (18 Korean, 1 Chinese). Results by photo orientation are split by file name, so 16 of these are in "upright photos", and the only models for which we confirmed in code whether the tag is applied are MinerU2.5-Pro (not applied) and MonkeyOCRv2-B (applied). MinerU2.5-Pro's "upright" value of 0.840 includes photos that were read sideways.
- Photo orientation is mixed with language and document.
- We did not measure preprocessing that rotates photos before feeding them to the other models.
- We did not run experiments that crop only the ground-truth table regions to separate layout from table recognition, that change input resolution or tile settings, or that add a single distortion at a time to photos. These need new inference. The only preprocessing we measured is orientation and unwarping, so we did not separate other photo qualities such as blur, shadow, reflection, or low resolution.
- We did not keep model responses before conversion or the finish reason, so when output is cut off we cannot tell whether the token limit or repetition was the cause.
- Each condition ran only once. The only part that in effect ran twice is the 222 MDPBench pages of PaddleOCR-VL-1.6, and group means changed by at most 0.026 (Korean digital, 15 tables).
- We did not check whether the public benchmark pages were in the models' training data. In particular, OmniDocBench was released by the same organization as MinerU2.5-Pro (OpenDataLab), and several model cards feature scores on this benchmark. Chinese digital table scores may have come out higher than they really are. We made the synthetic tables ourselves and have not published them.
- Vertical writing is only 5 Japanese newspaper pages, so we did not count it as a group. On these 5 pages alone, Qianfan-OCR (0.59) and MinerU2.5-Pro (0.61; 0.89 on horizontally written Japanese pages) had the lowest character recall, PaddleOCR-VL-1.6 had the highest at 0.95, and dots.mocr kept the character order (median CER) best (0.25). Sarashina2.2-OCR had the third lowest recall at 0.70. We did not look separately at Traditional Chinese or at pages with many formulas.
- Chandra OCR 2 and Surya OCR 2.5 were not run because of the license terms of their weights.

### Model card claims we could not confirm

[PaddleOCR-VL-1.6 card](https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.6):

- 96.33 overall and 94.76 table TEDS on OmniDocBench v1.6. (This report sampled only 60 Chinese table pages and got 0.955 with our TEDS, which is not the same condition.)

[MonkeyOCRv2-B-Parsing card](https://huggingface.co/zenosai/MonkeyOCRv2-B-Parsing):

- 83.3 overall, 87.6 Korean, 71.9 Japanese, and 83.6 Chinese on MDPBench. (This report picked some pages per language and measured them with our metrics. The order was the same in that Japanese is the lowest.)

[MinerU2.5-Pro card](https://huggingface.co/opendatalab/MinerU2.5-Pro-2605-1.2B):

- 95.72 overall and 93.62 table TEDS on OmniDocBench v1.6 (2605 version). (The 91 OmniDocBench Chinese tables in this report scored 0.948, which is not the same condition.)

[dots.mocr card](https://huggingface.co/dots-studio/dots.mocr):

- 83.9 overall and 90.7 on tables in olmOCR-Bench. It does not give table scores for OmniDocBench v1.5, saying they are sensitive to detection and matching. (This report had many tables scoring 0. The causes are described in the [notes by model](#summary).)

[Granite Docling V2 card](https://huggingface.co/ibm-granite/granite-docling-v2-2b):

- Page content 1 − NED of 95.8% over 20,502 pages in 10 benchmarks, and about 10 pages per second with vLLM on one H100 (with MTP speculative decoding, about 7 pages without). (This report read one page at a time with Transformers on an RTX 4090 at 10.6 s per page, and tables on real page layouts tended to be lower than the other models.)

[Qianfan-OCR card](https://huggingface.co/baidu/Qianfan-OCR):

- 93.12 overall and 91.02 table TEDS on OmniDocBench v1.5, and 79.8 on olmOCR-Bench. (The 91 OmniDocBench Chinese tables in this report scored 0.942, which is not the same condition. Scores dropped a lot on photos, and Japanese was low even without the pages with long repetition.)

[Sarashina2.2-OCR card](https://huggingface.co/sbintuitions/sarashina2.2-ocr):

- CER 22.6 on a benchmark of vertical Japanese writing and complex layouts (VJRODa), the best of the 6 models on the card, and 0.829 on tables in olmOCR-Bench. (On the 5 vertical Japanese newspaper pages in this report, its character recall of 0.70 was the lowest after Qianfan-OCR and MinerU2.5-Pro, and its Japanese digital tables in real documents were the lowest.)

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
