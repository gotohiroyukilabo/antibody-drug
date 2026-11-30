---
generic_name: bimekizumab
brand_names:
  - Bimzelx
  - ビンゼレックス
developers:
  - UCB Pharma
  - UCB Japan
targets:
  - IL-17A
  - IL-17F
  - IL-17A/F heterodimer
modality: monoclonal_antibody
antibody_format: humanized_IgG1_kappa_dual_IL17A_IL17F
therapeutic_areas:
  - immunology
diseases:
  - plaque psoriasis
  - psoriatic arthritis
  - axial spondyloarthritis
  - hidradenitis suppurativa
first_approval_year: 2021
report_date: 2026-11-30
evidence_cutoff: 2026-11-30
status: published
---

# ビメキズマブ（ビンゼレックス／Bimzelx）

## まず3行で

- 尋常性乾癬を中心に、乾癬性関節炎、体軸性脊椎関節炎、化膿性汗腺炎へ使われる抗体である。
- IL-17Aだけでなく、構造と働きが重なるIL-17FおよびIL-17A/F複合体も中和し、角化細胞を駆動する炎症を抑える。
- 二重特異性抗体を組まず、同じ結合部位を親和性成熟させて2種類のサイトカインを覆う「二重選択的中和」を承認薬として実用化した。

## 1. どんな病気か

尋常性乾癬は、境界の明瞭な赤い局面に銀白色の鱗屑が重なり、かゆみや痛みを伴う慢性免疫疾患である。免疫系の過活動によって表皮細胞の更新が速まり、皮膚だけでなく関節炎や生活の質低下も起こり得る。[NIAMS](https://www.niams.nih.gov/health-topics/psoriasis)

病変では樹状細胞がIL-23を介してTh17細胞などを維持し、IL-17A、IL-17F、IL-17A/Fが角化細胞のIL-17RA/RC受容体を刺激する。角化細胞は抗菌ペプチド、サイトカイン、好中球を呼ぶケモカインを産生し、炎症と表皮肥厚を自己増幅させる。IL-17Aは強力だが、IL-17Fも病変で増え、異なる細胞集団から供給されるため、Aだけの阻害後にも炎症入力が残り得る。[Glattら](https://pubmed.ncbi.nlm.nih.gov/29275332/) ただし個々の患者でFの寄与を予測する指標や、寛解・再燃を決める組織常在細胞の役割は未確立である。

## 2. なぜこの分子を標的にするのか

IL-17AとIL-17Fはホモ二量体またはA/Fヘテロ二量体を作り、共通のIL-17RA/RCを介してバリア組織の感染防御を促す。乾癬では同じ受容体へ入る重複信号が病的炎症を支えるため、両リガンドを同時に捕らえると、片方だけを止めるより角化細胞・線維芽細胞の炎症応答と好中球遊走を深く抑えられる、という標的仮説が立つ。[Adamsら](https://pubmed.ncbi.nlm.nih.gov/32973785/)

弱点も同じ生物学から生じる。IL-17系は皮膚・粘膜でCandidaなどを防ぐので、二重阻害では口腔カンジダ症が特徴的なオンターゲット有害事象となる。IL-17経路阻害で炎症性腸疾患が新生・増悪することもあり、活動性疾患では使わず症状を監視する必要がある。[米国添付文書](https://www.accessdata.fda.gov/drugsatfda_docs/nda/2026/0761151Orig1s005%2C6%2C7.pdf)

## 3. どんな抗体として設計されたか

### 開発企業と基本設計

UCB Pharmaが創製・国際開発し、UCB Japanが国内申請と製造販売を担った。ビメキズマブはラット抗体の相補性決定部をヒト骨格へ移した約150 kDaのヒト化IgG1κ通常抗体で、CHO細胞から産生される。[PMDA申請資料](https://www.pmda.go.jp/drugs/2022/P20220106001/820110000_30400AMX00010_E100_1.pdf)

出発抗体496.g1はIL-17Aには強く、IL-17Fには弱く結合した。可変部を親和性成熟した496.g3（ビメキズマブ）は、Aへの結合を保ちながらFへの親和性を大きく高めた。結晶構造では、FabがAとFに共通するエピトープを捉える設計が裏づけられた。[Adamsら](https://pubmed.ncbi.nlm.nih.gov/38631666/)

### 作用と設計上の工夫

2本のFabは同一で、各結合部位がIL-17A、IL-17F、A/Fを認識して受容体への結合を阻む。したがって標的が2つでも、異なるFabを組み合わせた二重特異性抗体ではない。Fc改変、ペイロード、細胞除去を主作用とせず、通常IgGの二価性と持続性を利用した可溶性サイトカイン中和薬である。

乾癬では320 mgを16週まで4週ごと、その後8週ごとに皮下注射する。320 mgオートインジェクターは従来の160 mg製剤2本分を1本にまとめ、自己注射の負担を減らした。[PMDA添付文書](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/820110_3999464G1020_1_06)

## 4. 病態から作用まで

```mermaid
flowchart LR
    A["IL-23が17型免疫を維持"] --> B["IL-17A・IL-17F・A/F"]
    B --> C["角化細胞のIL-17RA/RC"]
    C --> D["炎症因子・好中球動員・表皮肥厚"]
    D --> B
    E["ビメキズマブがAとFを中和"] -.-> C
    E --> F["重複する炎症入力を同時に遮断"]
```

## 5. 何が画期的だったのか

従来のIL-17薬は主にIL-17Aまたは受容体を狙った。ビメキズマブは、Fもヒトの慢性組織炎症に寄与するという仮説を、単一パラトープの親和性成熟で薬に変えた。IL-17Aのみを中和するセクキヌマブとの直接比較では皮膚完全消失が多い一方、口腔カンジダ症も多く、経路を深く塞ぐ利点と代償を同時に示した。[Warrenら](https://pubmed.ncbi.nlm.nih.gov/33891380/) EUで2021年に初承認され、日本では2022年に上市された。[EMA](https://www.ema.europa.eu/en/documents/product-information/bimzelx-epar-product-information_en.pdf)

> **一言で評価：** この抗体の革新性は、IL-17AとIL-17Fの機能的重複を、一つの通常型IgGの同一結合部位で同時に断つ設計へ落とし込んだことにある。

## 6. 実際の医療での位置づけ

2026年11月30日時点、日本では既存治療で効果不十分な乾癬、乾癬性関節炎、強直性脊椎炎、X線基準を満たさない体軸性脊椎関節炎、化膿性汗腺炎に使う。単剤皮下注射で、疾患により160 mgまたは320 mg、投与間隔が異なる。迅速で深い皮膚改善が期待できるが、治癒薬ではなく継続投与を要する。

開始前に重篤な感染症と結核を評価し、生ワクチンを避ける。重要なリスクは感染症、特に粘膜皮膚カンジダ症、好中球減少、重篤な過敏症、炎症性腸疾患である。長期安全性、まれな事象、どの患者でA/F二重阻害がA単独阻害より有利かは引き続き検証が必要である。[PMDA審査報告書](https://www.pmda.go.jp/drugs/2022/P20220106001/820110000_30400AMX00010_A100_3.pdf)

## 7. 類薬との違い

| 項目 | ビメキズマブ | セクキヌマブ | ブロダルマブ |
|---|---|---|---|
| 標的 | IL-17A、F、A/F | IL-17A、A/F | IL-17RA |
| 抗体形式 | ヒト化IgG1κ | 完全ヒトIgG1κ | 完全ヒトIgG2κ |
| 作用の特徴 | A/Fの重複入力を中和 | A中心にリガンド中和 | A、F、Cなど複数リガンドの受容体信号を遮断 |
| 強み | 深い経路遮断、8週維持が可能 | 長い使用経験、標的が比較的狭い | IL-17受容体経路を広く遮断 |
| 弱点 | 口腔カンジダ症、二重阻害の上乗せ予測が困難 | F単独信号が残り得る | 正常なIL-17系への影響が広い |

最重要点は「広さ」の作り方である。ビメキズマブは受容体全体ではなくAとFに範囲を限定しつつ、A単独中和より広げた中間の標的設計である。

## 8. この抗体から学べること

- **疾患生物学：** 同じ受容体へ入る近縁サイトカインの冗長性が、残存炎症を支え得る。
- **標的選択：** 単一リガンドと共有受容体の間に、近縁リガンドだけを束ねて阻害する選択肢がある。
- **抗体設計：** 1つのパラトープを親和性成熟すれば、通常IgGのまま二つの標的を覆える場合がある。
- **残る課題：** 二重阻害の上乗せ効果を予測するバイオマーカーと、長期の感染・腸管安全性である。
- **次に読む抗体：** IL-17A単独中和のセクキヌマブ、IL-23p19を上流で中和するグセルクマブ。

## 参考文献

1. ビンゼレックス皮下注 電子添文（2025年5月改訂）. 医薬品医療機器総合機構, 2025. [PMDA](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/820110_3999464G1020_1_06)（2026年11月30日アクセス）
2. ビンゼレックス皮下注 審査報告書. 医薬品医療機器総合機構, 2022. [PMDA](https://www.pmda.go.jp/drugs/2022/P20220106001/820110000_30400AMX00010_A100_3.pdf)（2026年11月30日アクセス）
3. Bimzelx: EPAR Product Information. European Medicines Agency, 2026. [EMA](https://www.ema.europa.eu/en/documents/product-information/bimzelx-epar-product-information_en.pdf)（2026年11月30日アクセス）
4. BIMZELX Prescribing Information. U.S. Food and Drug Administration, 2026. [FDA](https://www.accessdata.fda.gov/drugsatfda_docs/nda/2026/0761151Orig1s005%2C6%2C7.pdf)（2026年11月30日アクセス）
5. Psoriasis: Symptoms, Causes, & Risk Factors. National Institute of Arthritis and Musculoskeletal and Skin Diseases, 2023. [NIAMS](https://www.niams.nih.gov/health-topics/psoriasis)（2026年11月30日アクセス）
6. Adams R, et al. Bimekizumab, a Novel Humanized IgG1 Antibody That Neutralizes Both IL-17A and IL-17F. *Front Immunol*. 2020;11:1894. [PubMed](https://pubmed.ncbi.nlm.nih.gov/32973785/)
7. Glatt S, et al. Dual IL-17A and IL-17F neutralisation by bimekizumab in psoriatic arthritis. *Ann Rheum Dis*. 2018;77:523–532. [PubMed](https://pubmed.ncbi.nlm.nih.gov/29275332/)
8. Adams R, et al. Crystal Structure of Bimekizumab Fab Fragment in Complex with IL-17F. *J Invest Dermatol*. 2024;144:2581–2583.e2. [PubMed](https://pubmed.ncbi.nlm.nih.gov/38631666/)
9. Warren RB, et al. Bimekizumab versus Secukinumab in Plaque Psoriasis. *N Engl J Med*. 2021;385:142–152. [PubMed](https://pubmed.ncbi.nlm.nih.gov/33891380/)
10. Brembilla NC, et al. Signalling of multiple IL-17 family cytokines via IL-17 receptor A drives psoriasis-related inflammatory pathways. *Br J Dermatol*. 2021;185:585–594. [PubMed](https://pubmed.ncbi.nlm.nih.gov/33792895/)
