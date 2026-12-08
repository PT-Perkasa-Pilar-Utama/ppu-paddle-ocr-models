# ppu-paddle-ocr-models

This repository contains models necessarily use by [ppu-paddle-ocr](https://github.com/PT-Perkasa-Pilar-Utama/ppu-paddle-ocr) library.

>[!IMPORTANT]
> We've just added Paddle OCR's PP-OCRv6 model family

It consists of layout, correction, table, formula, text detection, and text recognition models.

The models are onnx sourced from https://www.paddleocr.ai/main/en/index.html, except the [formula model](#formula-models), which has its own license.

`.ort` files are the same models pre-serialised in ONNX Runtime's native FlatBuffers format. They load 3-5x faster than the equivalent `.onnx` (session creation drops from ~24 ms to ~7 ms on M1) while producing byte-identical output. Load them with `session: { graphOptimizationLevel: "disabled" }` so ORT doesn't re-optimise the already-optimised graph.

## Where to fetch from

Fetch from the **Hugging Face mirror**. It serves models and dictionaries from one CDN-backed base, and unlike Git LFS it has no bandwidth budget that can run out and cut off downloads.

```
https://huggingface.co/snowfluke/ppu-paddle-ocr-models/resolve/main
```

Paths are identical on both hosts, so the base is the only part that changes:

```ts
const BASE = "https://huggingface.co/snowfluke/ppu-paddle-ocr-models/resolve/main";

const detection = `${BASE}/detection/ort/PP-OCRv6_tiny_det.ort`;
const recognition = `${BASE}/recognition/ort/PP-OCRv6_tiny_rec.ort`;
const dictionary = `${BASE}/recognition/ppocrv6_dict.txt`;
```

The GitHub copies stay available, because every published `ppu-paddle-ocr` version resolves them at runtime:

```ts
// Git LFS, subject to a bandwidth budget
export const MODEL_BASE_URL =
  "https://media.githubusercontent.com/media/PT-Perkasa-Pilar-Utama/ppu-paddle-ocr-models/main";

// plain files, not LFS
export const DICT_BASE_URL =
  "https://raw.githubusercontent.com/PT-Perkasa-Pilar-Utama/ppu-paddle-ocr-models/main";
```

This repository is the source of truth. The mirror is refreshed by the `Publish to Hugging Face` workflow, which uploads only what changed.

# File tree

```bash
.
├── LICENSE
├── README.md
├── convert
│   ├── README.md
│   ├── main.py
│   ├── multi
│   │   └── japan_PP-OCRv3_mobile_rec_infer
│   │       ├── inference.json
│   │       ├── inference.pdiparams
│   │       └── inference.yml
│   ├── pyproject.toml
│   └── uv.lock
├── correction
│   ├── PP-LCNet_x0_25_textline_ori.onnx
│   ├── PP-LCNet_x1_0_doc_ori.onnx
│   ├── PP-LCNet_x1_0_textline_ori.onnx
│   ├── ArbDR_cnet.onnx
│   ├── ArbDR_fnet.onnx
│   ├── ArbDR_lnet.onnx
│   ├── UVDoc.onnx
│   └── UVDoc_grid.onnx
├── detection
│   ├── PP-OCRv4_mobile_det_infer.onnx
│   ├── PP-OCRv4_server_det_infer.onnx
│   ├── PP-OCRv5_mobile_det_infer.onnx
│   ├── PP-OCRv5_mobile_det_infer.ort
│   ├── PP-OCRv5_server_det_infer.onnx
│   ├── PP-OCRv6_medium_det.onnx
│   ├── PP-OCRv6_small_det.onnx
│   ├── PP-OCRv6_tiny_det.onnx
│   └── ort
│       ├── PP-OCRv6_medium_det.ort
│       ├── PP-OCRv6_small_det.ort
│       └── PP-OCRv6_tiny_det.ort
├── formula
│   ├── LICENSE-pix2text-mfr
│   ├── LICENSE-pix2text-mfr-int8
│   ├── pix2text-mfr-int8_decoder.onnx
│   ├── pix2text-mfr-int8_decoder_with_past.onnx
│   ├── pix2text-mfr-int8_encoder.onnx
│   ├── pix2text-mfr_decoder.onnx
│   ├── pix2text-mfr_encoder.onnx
│   └── pix2text-mfr_tokenizer.json
├── layout
│   ├── PP-DocLayoutV2.onnx
│   ├── PP-DocLayoutV2_labels.txt
│   ├── PP-DocLayoutV3.onnx
│   ├── PP-DocLayoutV3_labels.txt
│   ├── PP-DocLayoutV4.onnx
│   └── PP-DocLayoutV4_labels.txt
├── recognition
│   ├── PP-OCRv3_mobile_rec_infer.onnx
│   ├── PP-OCRv4_mobile_rec_infer.onnx
│   ├── PP-OCRv4_server_rec_doc_infer.onnx
│   ├── PP-OCRv4_server_rec_infer.onnx
│   ├── PP-OCRv5_mobile_rec_infer.onnx
│   ├── PP-OCRv5_server_rec_infer.onnx
│   ├── PP-OCRv6_medium_rec.onnx
│   ├── PP-OCRv6_small_rec.onnx
│   ├── PP-OCRv6_tiny_rec.onnx
│   ├── multi
│   │   ├── arabic
│   │   │   └── v5
│   │   │       ├── arabic_PP-OCRv5_mobile_rec_infer.onnx
│   │   │       └── ppocrv5_arabic_dict.txt
│   │   ├── cyrillic
│   │   │   └── v5
│   │   │       ├── cyrillic_PP-OCRv5_mobile_rec_infer.onnx
│   │   │       └── ppocrv5_cyrillic_dict.txt
│   │   ├── devanagari
│   │   │   └── v5
│   │   │       ├── devanagari_PP-OCRv5_mobile_rec_infer.onnx
│   │   │       └── ppocrv5_devanagari_dict.txt
│   │   ├── el
│   │   │   └── v5
│   │   │       ├── el_PP-OCRv5_mobile_rec_infer.onnx
│   │   │       └── ppocrv5_el_dict.txt
│   │   ├── en
│   │   │   ├── v4
│   │   │   │   ├── en_PP-OCRv4_mobile_rec_infer.onnx
│   │   │   │   └── en_dict.txt
│   │   │   └── v5
│   │   │       ├── en_PP-OCRv5_mobile_rec_infer.onnx
│   │   │       ├── en_PP-OCRv5_mobile_rec_infer.ort
│   │   │       ├── en_PP-OCRv5_mobile_rec_infer_int8.onnx
│   │   │       ├── en_PP-OCRv5_mobile_rec_infer_int8.ort
│   │   │       └── ppocrv5_en_dict.txt
│   │   ├── eslav
│   │   │   └── v5
│   │   │       ├── eslav_PP-OCRv5_mobile_rec_infer.onnx
│   │   │       └── ppocrv5_eslav_dict.txt
│   │   ├── japan
│   │   │   └── v3
│   │   │       ├── japan_PP-OCRv3_mobile_rec_infer.onnx
│   │   │       └── japan_dict.txt
│   │   ├── korean
│   │   │   └── v5
│   │   │       ├── korean_PP-OCRv5_mobile_rec_infer.onnx
│   │   │       └── ppocrv5_korean_dict.txt
│   │   ├── latin
│   │   │   └── v5
│   │   │       ├── latin_PP-OCRv5_mobile_rec_infer.onnx
│   │   │       └── ppocrv5_latin_dict.txt
│   │   ├── ta
│   │   │   └── v5
│   │   │       ├── ppocrv5_ta_dict.txt
│   │   │       └── ta_PP-OCRv5_mobile_rec_infer.onnx
│   │   ├── te
│   │   │   └── v5
│   │   │       ├── ppocrv5_te_dict.txt
│   │   │       └── te_PP-OCRv5_mobile_rec_infer.onnx
│   │   └── th
│   │       └── v5
│   │           ├── ppocrv5_th_dict.txt
│   │           └── th_PP-OCRv5_mobile_rec_infer.onnx
│   ├── hebrew
│   │   ├── LICENSE-paddleocr-hebrew
│   │   ├── NOTICE-paddleocr-hebrew
│   │   ├── charset_v2f.txt
│   │   ├── light-svtrv2small_nrtr_decstep.onnx
│   │   └── light-svtrv2small_nrtr_encoder.onnx
│   ├── ort
│   │   ├── PP-OCRv6_medium_rec.ort
│   │   ├── PP-OCRv6_small_rec.ort
│   │   └── PP-OCRv6_tiny_rec.ort
│   ├── ppocrv3_dict.txt
│   ├── ppocrv4_dict.txt
│   ├── ppocrv4_doc_dict.txt
│   ├── ppocrv5_dict.txt
│   ├── ppocrv6_dict.txt
│   └── ppocrv6_tiny_dict.txt
└── table
    ├── PP-LCNet_x1_0_table_cls.onnx
    ├── RT-DETR-L_wired_table_cell_det.onnx
    ├── RT-DETR-L_wireless_table_cell_det.onnx
    ├── RT-DETR-L_wireless_table_cell_det_official.onnx
    ├── SLANeXt_wired.onnx
    ├── SLANet_plus.onnx
    └── SLANet_plus_official.onnx
```

# OCR Models and Their Supported Languages

| Model                          | Supported Languages                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| korean_PP-OCRv5_mobile_rec     | Korean, English                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| latin_PP-OCRv5_mobile_rec      | French, German, Afrikaans, Italian, Spanish, Bosnian, Portuguese, Czech, Welsh, Danish, Estonian, Irish, Croatian, Uzbek, Hungarian, Serbian (Latin), Indonesian, Occitan, Icelandic, Lithuanian, Maori, Malay, Dutch, Norwegian, Polish, Slovak, Slovenian, Albanian, Swedish, Swahili, Tagalog, Turkish, Latin, Azerbaijani, Kurdish, Latvian, Maltese, Pali, Romanian, Vietnamese, Finnish, Basque, Galician, Luxembourgish, Romansh, Catalan, Quechua |
| eslav_PP-OCRv5_mobile_rec      | Russian, Belarusian, Ukrainian, English                                                                                                                                                                                                                                                                                                                                                                                                                   |
| th_PP-OCRv5_mobile_rec         | Thai, English                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| el_PP-OCRv5_mobile_rec         | Greek, English                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| en_PP-OCRv5_mobile_rec         | English                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| cyrillic_PP-OCRv5_mobile_rec   | Russian, Belarusian, Ukrainian, Serbian (Cyrillic), Bulgarian, Mongolian, Abkhazian, Adyghe, Kabardian, Avar, Dargin, Ingush, Chechen, Lak, Lezgin, Tabasaran, Kazakh, Kyrgyz, Tajik, Macedonian, Tatar, Chuvash, Bashkir, Malian, Moldovan, Udmurt, Komi, Ossetian, Buryat, Kalmyk, Tuvan, Sakha, Karakalpak, English                                                                                                                                    |
| arabic_PP-OCRv5_mobile_rec     | Arabic, Persian, Uyghur, Urdu, Pashto, Kurdish, Sindhi, Balochi, English                                                                                                                                                                                                                                                                                                                                                                                  |
| devanagari_PP-OCRv5_mobile_rec | Hindi, Marathi, Nepali, Bihari, Maithili, Angika, Bhojpuri, Magahi, Santali, Newari, Konkani, Sanskrit, Haryanvi, English                                                                                                                                                                                                                                                                                                                                 |
| ta_PP-OCRv5_mobile_rec         | Tamil, English                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| te_PP-OCRv5_mobile_rec         | Telugu, English                                                                                                                                                                                                                                                                                                                                                                                                                                           |

# Hebrew recognition model

Reads printed Hebrew lines, with Latin letters and digits, one character at a time (NRTR). `ppu-paddle-ocr` loads it only with `document.scripts: ["hebrew"]`. Its output is in reading order.

- light-svtrv2small

| File | SHA-256 |
| :--- | :--- |
| `light-svtrv2small_nrtr_encoder.onnx` | `9bb27c23dae969f70d942eef12f34857def6122d0af2ff3bdd9a6462aded91f8` |
| `light-svtrv2small_nrtr_decstep.onnx` | `4f43581aa826a006f69f077e856e9ca9ce940be5e399dc87d725dcfb8e98affd` |
| `charset_v2f.txt` | `1bdb9e6baaf155ba0661c1a0687bd84ad2bb140a912e0a7c8e5c10eb496b4766` |

- Size: 28.2 MB and 27.1 MB
- Source: [Rivok/paddleocr-hebrew](https://huggingface.co/Rivok/paddleocr-hebrew), folder `light-svtrv2small`, at commit `215f84285ffd7c117b348ba8aad9396e3d67b122`. The files are renamed and otherwise unchanged.
- License: Apache-2.0. It is fine-tuned from PaddleOCR models. See [LICENSE-paddleocr-hebrew](./recognition/hebrew/LICENSE-paddleocr-hebrew) and [NOTICE-paddleocr-hebrew](./recognition/hebrew/NOTICE-paddleocr-hebrew).

# Layout models

Model use for document layout analysis includes 20 common categories: document title, paragraph title, text, page number, abstract, table, references, footnotes, header, footer, algorithm, formula, formula number, image, table, seal, figure_table title, chart, and sidebar text and lists of references

- PP-DocLayoutV2
- PP-DocLayoutV3
- PP-DocLayoutV4

| File | SHA-256 |
| :--- | :--- |
| `PP-DocLayoutV4.onnx` | `d4763dc54d35c8c322abac08ef931db57d82fb35261b3d103652af596728c547` |

- Size: 134.1 MB
- Source: [PaddlePaddle/PP-DocLayoutV4_onnx](https://huggingface.co/PaddlePaddle/PP-DocLayoutV4_onnx) `inference.onnx` at commit `70eac53301e3c064b848e7c9ec89b30a6f8d65ff`, renamed, with unused nodes removed. The labels file is the `label_list` of its `inference.yml`.
- License: Apache-2.0.

We only converted the layout analysis model, which by default already implemented layout detection. The difference is that layout analysis model doing extra for analyze the reading order. If you want an individual model that just do the layout detection, go check out: https://paddlepaddle.github.io/PaddleX/latest/en/module_usage/tutorials/ocr_modules/layout_detection.html#ii-supported-model-list

# Correction models

## Document Image Orientation Classification

The document image orientation classification module is aim to distinguish the orientation of document images and correct them through post-processing.

- PP-LCNet_x1_0_doc_ori

## Text Image Unwarping

Perform geometric transformations on images in order to correct issues such as document distortion, tilt, perspective deformation, etc., enabling more accurate recognition by subsequent text recognition modules.

- UVDoc
- UVDoc_grid

`UVDoc_grid.onnx` is `UVDoc.onnx` cut so that it returns the deformation grid instead of a corrected image. The weights are the same. The cut removes the input resize, the grid resize, and the `GridSample` node. `ppu-paddle-ocr` loads this file for its document unwarping stage (`unwarping: { enabled: true }`), because the grid lets it map text boxes back to the photo and check a correction before it applies it.

| File              | Input                                              | Output                                             |
| :---------------- | :------------------------------------------------- | :------------------------------------------------- |
| `UVDoc.onnx`      | `image` float32 `[N, 3, H, W]`, any size           | corrected image float32 `[N, 3, H, W]`             |
| `UVDoc_grid.onnx` | `image` float32 `[1, 3, 712, 488]` (4.2 MB tensor) | `grid` float32 `[1, 2, 45, 31]`, x then y, -1 to 1 |

Both files take pixel values divided by 255 with the channels in B, G, R order. For `UVDoc_grid.onnx` the caller resizes the photo to 488 x 712 itself (bilinear, corners aligned), which the removed resize node did before.

- Size: 31,587,333 bytes
- SHA-256: `5f7c399b3ecd8c9ba965cfa0a8ec5f5dd6e3ca6deef7b61a47b1b10dea54f168`
- Built with [`examples/export-unwarping-grid-onnx.py`](https://github.com/PT-Perkasa-Pilar-Utama/ppu-paddle-ocr/blob/main/examples/export-unwarping-grid-onnx.py) from `UVDoc.onnx`
- License: Apache-2.0, as for UVDoc. This file is a modified copy; the list above states the modification.

- ArbDR

Three stages of one model: L-Net finds the page, C-Net its bend, and F-Net one correction. `ppu-paddle-ocr` loads them with `unwarping: { method: "arbdr" }`.

| File              | Input                                     | Output                                               |
| :---------------- | :---------------------------------------- | :--------------------------------------------------- |
| `ArbDR_lnet.onnx` | `image` float32 `[1, 3, 712, 488]`, R G B | `grid2d` float32 `[1, 2, 45, 31]`, x then y, -1 to 1 |
| `ArbDR_cnet.onnx` | the same                                  | the same                                             |
| `ArbDR_fnet.onnx` | the same                                  | the same                                             |

| File              | Size (bytes) | SHA-256                                                            |
| :---------------- | -----------: | :----------------------------------------------------------------- |
| `ArbDR_lnet.onnx` |   31,601,034 | `9f18453c365465f45572d9506d551d1c5bedc0ff33731e8d0693be59ac647e18` |
| `ArbDR_cnet.onnx` |   31,600,170 | `1554c78b77d255fa2e1f2906b295f92fc4d98667ea927240ca143730398721ec` |
| `ArbDR_fnet.onnx` |   31,601,034 | `dfcec19e898859628c2eaea59cc6b4d8854f5038ee599a78de869851c2103cdd` |

- Source: [Chao-Yun/ArbDR](https://huggingface.co/Chao-Yun/ArbDR) at commit `7dea00e09849d6c7e91c9e525c9e79b8319d7fdc`, `onnx/`, renamed. Paper: Wang et al., "Cascaded Robust Rectification for Arbitrary Document Images", IEEE TMM 2026; code at [chaoyunwang/ArbDR](https://github.com/chaoyunwang/ArbDR).
- License: Apache-2.0

## Text Line Orientation Classification

The text line orientation classification module primarily distinguishes the orientation of text lines and corrects them using post-processing.

- PP-LCNet_x0_25_textline_ori
- PP-LCNet_x1_0_textline_ori

# Table models

## Table Structure Recognition

- SLANet_plus
- SLANet_plus_official

`SLANet_plus_official.onnx` is PaddlePaddle's own export, unchanged. `ppu-paddle-ocr` loads it for its document pipeline, because onnxruntime-web 1.29.0 rejects `SLANet_plus.onnx` with a `ShapeInferenceError`. Both load in onnxruntime-node.

- Size: 7.78 MB
- SHA-256: `7790c0c13ce064782c9d22ebeb16b4da8216f83d3ba576da962c106ef58386da`
- Source: [PaddlePaddle/SLANet_plus_onnx](https://huggingface.co/PaddlePaddle/SLANet_plus_onnx) at commit `7dbe640e127602bf506815e822c09758de73c482`
- License: Apache-2.0

- SLANeXt_wired

`SLANeXt_wired.onnx` is PaddlePaddle's own export, unchanged. `ppu-paddle-ocr` loads it only when its accurate table option is on, and uses the rows and columns it finds. Its cell boxes are not accurate, so they come from `RT-DETR-L_wireless_table_cell_det_official.onnx`.

- Size: 367.74 MB
- SHA-256: `0a6e063b56e35a434eb6669eb2342113c6bd76a6ce5acaa0331f370c9e00732f`
- Source: [PaddlePaddle/SLANeXt_wired_onnx](https://huggingface.co/PaddlePaddle/SLANeXt_wired_onnx) at commit `04356de883011f433f83e5098793f3a501a9af6e`
- License: Apache-2.0

## Table Classification

- PP-LCNet_x1_0_table_cls

## Table Cell Detection

- RT-DETR-L_wired_table_cell_det
- RT-DETR-L_wireless_table_cell_det
- RT-DETR-L_wireless_table_cell_det_official

`RT-DETR-L_wireless_table_cell_det_official.onnx` is PaddlePaddle's own export, unchanged. `ppu-paddle-ocr` loads it only when its accurate table option is on. It is another export than `RT-DETR-L_wireless_table_cell_det.onnx`, which was not tested with that option.

- Size: 129.35 MB
- SHA-256: `47515940ec5c37156e09aa9acb20c4e7e22456cad6ce49473661f1762fb46a78`
- Source: [PaddlePaddle/RT-DETR-L_wireless_table_cell_det_onnx](https://huggingface.co/PaddlePaddle/RT-DETR-L_wireless_table_cell_det_onnx) at commit `94c021be206064f0136ef1383fbd4b68b168fa61`
- License: Apache-2.0

# Formula models

Reads an image of a formula as LaTeX. `ppu-paddle-ocr` loads this model for its document pipeline. It is not a PaddleOCR model: PaddlePaddle publishes no ONNX formula model.

- pix2text-mfr

| File                          | SHA-256                                                            |
| :---------------------------- | :----------------------------------------------------------------- |
| `pix2text-mfr_encoder.onnx`   | `bd8d5c322792e9ec45793af5569e9748f82a3d728a9e00213dbfc56c1486f37d` |
| `pix2text-mfr_decoder.onnx`   | `fd0f92d7a012f3dae41e1ac79421aea0ea888b5a66cb3f9a004e424f82f3daed` |
| `pix2text-mfr_tokenizer.json` | `3e2ab757277d22639bec28c9d7972e352d3d1dba223051fa674002dc5ab64df3` |

- Source: [breezedeus/pix2text-mfr](https://huggingface.co/breezedeus/pix2text-mfr) at commit `bea257edb2653f2ae413b084f2ac0e8299d08df0`. The files are renamed and otherwise unchanged.
- License: MIT, not this repository's Apache-2.0. See [formula/LICENSE-pix2text-mfr](./formula/LICENSE-pix2text-mfr).

- pix2text-mfr int8, with a decoder cache

| File                                       | SHA-256                                                            |
| :----------------------------------------- | :----------------------------------------------------------------- |
| `pix2text-mfr-int8_encoder.onnx`           | `7a1a0b2152f4b2fc0ab86ca1de47224724e4198ba237f3d75650175427184d12` |
| `pix2text-mfr-int8_decoder.onnx`           | `e13b85a47701d8a45754a92109eea0e064d167808f34b64e3ee4a58d672d106d` |
| `pix2text-mfr-int8_decoder_with_past.onnx` | `8c872acc11d0d8dbb7a07f1da49942456c5cdd5c2fda90fdea2b56c7a35af8e1` |

- Source: [allahurodrigues/pix2text-mfr-int8-kv](https://huggingface.co/allahurodrigues/pix2text-mfr-int8-kv) at commit `5898078734e94d1a83047245e43fe9c8d66ae202`, renamed. It uses the tokenizer above.
- License: MIT. See [formula/LICENSE-pix2text-mfr-int8](./formula/LICENSE-pix2text-mfr-int8).
