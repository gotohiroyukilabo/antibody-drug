---
generic_name: zolbetuximab
brand_names:
  - Vyloy
  - ビロイ
developers:
  - Ganymed Pharmaceuticals
  - Astellas Pharma
targets:
  - claudin 18 isoform 2 (CLDN18.2)
modality: monoclonal_antibody
antibody_format: chimeric_IgG1_kappa
therapeutic_areas:
  - oncology
diseases:
  - CLDN18.2-positive unresectable advanced or recurrent gastric cancer
first_approval_year: 2024
report_date: 2026-12-12
evidence_cutoff: 2026-12-12
status: published
---

# ゾルベツキシマブ（Vyloy／ビロイ）

## まず3行で

- CLDN18.2陽性かつHER2陰性の治癒切除不能な進行・再発胃癌に、化学療法と併用する抗体である。
- 胃上皮のタイトジャンクション蛋白CLDN18.2に結合し、IgG1のFcを介するADCCとCDCで腫瘍細胞を傷害する。
- 正常組織では抗体が届きにくい「胃の分化抗原」を、癌での極性崩壊による露出と病理検査で治療標的へ変えた点が重要である。

## 1. どんな病気か

胃癌の大半は腺癌で、進行すると食欲低下、体重減少、腹痛、出血や通過障害を来し、肝臓、腹膜、リンパ節などへ転移する。切除不能・再発例ではフッ化ピリミジンと白金製剤を軸に、HER2、PD-L1、MSIなどに応じて分子標的薬や免疫療法を組み合わせるが、長期寛解はなお少ない。[NCI](https://www.cancer.gov/types/stomach/hp/stomach-treatment-pdq)

胃腺癌は分子・組織学的に不均一で、単一の増殖ドライバーだけでは捉えにくい。一方、腫瘍化しても胃上皮の分化形質CLDN18.2を保つ一群がある。発現は腫瘍内・転移巣間で不均一になり得るため、陽性細胞の割合と膜染色強度を測る患者選択が必要である。発現消失が臨床的耐性をどの程度説明するかは未解明である。

## 2. なぜこの分子を標的にするのか

CLDN18.2は4回膜貫通型クローディンの胃型スプライスバリアントで、正常では分化した胃粘膜上皮の細胞間を密着させ、極性とバリアを保つ。胃幹細胞領域や多くの他臓器では乏しく、肺型CLDN18.1とは細胞外配列が異なる。正常胃では細胞間接着部に埋もれて抗体が近づきにくいが、悪性化で極性と組織構築が崩れると、保持されたCLDN18.2が腫瘍細胞表面に露出する。[Sahinら](https://pubmed.ncbi.nlm.nih.gov/19047087/)

したがってCLDN18.2は、癌の増殖を必須に駆動する酵素というより、腫瘍選択的に免疫傷害を届ける「住所」である。胃癌以外でも膵癌などに異所性発現し得る利点がある反面、正常胃にも存在するため完全な腫瘍特異抗原ではない。発現量が低い細胞や抗原陰性クローンには効きにくい。

## 3. どんな抗体として設計されたか

### 開発企業

Ganymed PharmaceuticalsがCLDN18.2を同定し、マウス抗体の可変部とヒトIgG1定常部からなるIMAB362を創製して初期臨床開発を行った。Astellas Pharmaは2016年にGanymedを買収し、国際第III相試験、承認、販売を担った。[PMDA審査報告書](https://www.pmda.go.jp/drugs/2024/P20240422003/800126000_30600AMX00130_A100_1.pdf)

### 基本設計と作用の仕組み

約150 kDaのキメラIgG1κ抗体で、CHO細胞で産生される。CLDN18.1を避け、CLDN18.2の第1細胞外ドメインに結合する。Fabが露出した標的を認識すると、Fcγ受容体を持つNK細胞などによる抗体依存性細胞傷害（ADCC）と、C1qから始まる補体依存性細胞傷害（CDC）を誘導する。抗原密度が高いほど両作用は強く、前臨床では化学療法が結合量と傷害を増強した。[PMDA審査報告書](https://www.pmda.go.jp/drugs/2024/P20240422003/800126000_30600AMX00130_A100_1.pdf)

### 設計上の工夫

Fcや糖鎖を特殊改変した抗体ではなく、エフェクター機能を保つIgG1を選んだこと自体が設計の要点である。標的はシグナル阻害だけでは死滅しないため、Fcを免疫細胞と補体の「殺傷装置」として使う。初回800 mg/m²の負荷後、600 mg/m²を3週ごと、または400 mg/m²を2週ごとに点滴し、併用化学療法の周期に合わせられる。

## 4. 病態から作用まで

```mermaid
flowchart LR
    A["胃上皮由来の腫瘍化"] --> B["極性・タイトジャンクション構造の崩壊"]
    B --> C["CLDN18.2が腫瘍細胞表面に露出"]
    C --> D["ゾルベツキシマブが結合"]
    D --> E["Fcγ受容体によるADCC"]
    D --> F["C1qから始まるCDC"]
    E --> G["CLDN18.2陽性細胞を傷害"]
    F --> G
```

## 5. 何が画期的だったのか

2024年3月に日本で世界初承認され、CLDN18.2を治療標的として臨床実証した最初の薬となった。新規性は複雑な抗体形式ではなく、正常胃では構造的に隠れ、癌では露出する分化抗原を見いだし、IHCコンパニオン診断とFc依存性傷害を一体化したことにある。二つの第III相試験で、化学療法への追加が無増悪生存期間と全生存期間を延長した。[SPOTLIGHT](https://pubmed.ncbi.nlm.nih.gov/37068504/) [GLOW](https://pubmed.ncbi.nlm.nih.gov/37524953/)

> **一言で評価：** この抗体の革新性は、胃上皮の系譜を示すCLDN18.2の「癌での露出」を利用し、ドライバー変異に依存しない精密免疫療法を成立させたことにある。

## 6. 実際の医療での位置づけ

2026年12月12日時点の日本では、承認済み検査でCLDN18.2陽性と確認されたHER2陰性の治癒切除不能な進行・再発胃癌に、一次治療から化学療法と併用する。主要試験での陽性定義は、腫瘍細胞の75%以上に中等度〜強い膜染色があることだった。単剤、術後補助療法、HER2陽性例での有効性は確立していない。[PMDA電子添文](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/800126_4291471D1021_1_04)

重要な負担は、特に初回サイクルの悪心・嘔吐、過敏症、infusion reactionである。制吐薬の予防投与、補液、投与速度調節が必要となる。悪心・嘔吐と正常胃CLDN18.2へのオンターゲット作用との関係は生物学的に示唆されるが、発症機序は確定していない。化学療法由来の骨髄抑制や末梢神経障害も重なる。

## 7. 類薬との違い

| 項目 | ゾルベツキシマブ | トラスツズマブ | ニボルマブ |
|---|---|---|---|
| 主な選択指標 | CLDN18.2高発現・HER2陰性 | HER2陽性 | PD-L1等を含む臨床判断 |
| 標的の意味 | 胃系譜の表面住所 | 増殖受容体 | T細胞の抑制受容体 |
| 主作用 | ADCC・CDC | HER2シグナル抑制・ADCC | 免疫チェックポイント解除 |
| 主な制約 | 悪心・嘔吐、抗原不均一性 | HER2陽性例に限定、心機能障害 | 免疫関連有害事象、反応予測の不確実性 |

最も重要な違いは、ゾルベツキシマブが癌の依存シグナルではなく、組織系譜と膜上の位置関係をバイオマーカーにしたことである。これによりHER2陰性胃癌の一部を、新たな抗体標的集団として切り分けた。

## 8. この抗体から学べること

- **疾患生物学：** 腫瘍は遺伝子変異だけでなく、由来組織の分化抗原も治療可能な弱点として残す。
- **標的選択：** 正常組織での発現だけでなく、抗体から見える位置と腫瘍での露出を評価する必要がある。
- **抗体設計：** シグナル阻害能がなくても、IgG1 FcのADCC・CDCを使えば表面抗原を殺傷標的にできる。
- **残る課題：** 発現不均一性、陰性化耐性、悪心・嘔吐の機序、免疫チェックポイント阻害薬との最適な組合せ。
- **次に読む抗体：** 増殖ドライバーを止めるトラスツズマブ、胃癌の免疫抑制を解除するニボルマブ。

## 参考文献

1. ビロイ点滴静注用100 mg／300 mg 電子添文（第5版）. 医薬品医療機器総合機構, 2025. [PMDA](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/800126_4291471D1021_1_04)（2026年12月12日アクセス）
2. ビロイ点滴静注用100 mg 審査報告書. 医薬品医療機器総合機構, 2024. [PMDA](https://www.pmda.go.jp/drugs/2024/P20240422003/800126000_30600AMX00130_A100_1.pdf)（2026年12月12日アクセス）
3. VYLOY Prescribing Information. U.S. Food and Drug Administration, 2026. [DailyMed](https://dailymed.nlm.nih.gov/dailymed/drugInfo.cfm?setid=e7695a21-abb6-47ac-93f8-0ece5a9c4409)（2026年12月12日アクセス）
4. Gastric Cancer Treatment (PDQ®). National Cancer Institute. [NCI](https://www.cancer.gov/types/stomach/hp/stomach-treatment-pdq)（2026年12月12日アクセス）
5. Sahin U, et al. Claudin-18 splice variant 2 is a pan-cancer target suitable for therapeutic antibody development. *Clin Cancer Res*. 2008;14:7624–7634. [PubMed](https://pubmed.ncbi.nlm.nih.gov/19047087/)
6. Türeci Ö, et al. Characterization of zolbetuximab in pancreatic cancer models. *Oncoimmunology*. 2019;8:e1523096. [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC6287799/)
7. Shitara K, et al. Zolbetuximab plus mFOLFOX6 in CLDN18.2-positive gastric or gastro-oesophageal junction cancer: SPOTLIGHT. *Lancet*. 2023;401:1655–1668. [PubMed](https://pubmed.ncbi.nlm.nih.gov/37068504/)
8. Shah MA, et al. Zolbetuximab plus CAPOX in CLDN18.2-positive gastric or gastroesophageal junction adenocarcinoma: GLOW. *Nat Med*. 2023;29:2133–2141. [PubMed](https://pubmed.ncbi.nlm.nih.gov/37524953/)
9. FDA approves zolbetuximab-clzb with chemotherapy for gastric or gastroesophageal junction adenocarcinoma. U.S. Food and Drug Administration, 2024. [FDA](https://www.fda.gov/drugs/resources-information-approved-drugs/fda-approves-zolbetuximab-clzb-chemotherapy-gastric-or-gastroesophageal-junction-adenocarcinoma)（2026年12月12日アクセス）
10. 独Ganymed社買収完了のお知らせ. アステラス製薬, 2016. [Astellas](https://jp.newsroom.astellas.com/2016-12-21-Ganymed)（2026年12月12日アクセス）
