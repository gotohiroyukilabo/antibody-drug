---
generic_name: tarlatamab
brand_names:
  - Imdelltra
  - イムデトラ
developers:
  - Amgen
targets:
  - DLL3
  - CD3 epsilon
modality: bispecific_T_cell_engager
antibody_format: single_chain_DLL3xCD3_scFv_scFv_scFc_half_life_extended_BiTE
therapeutic_areas:
  - oncology
  - immuno_oncology
diseases:
  - small cell lung cancer
first_approval_year: 2024
report_date: 2026-12-06
evidence_cutoff: 2026-12-06
status: published
---

# タルラタマブ（Imdelltra／イムデトラ）

## まず3行で

- 化学療法後に増悪した小細胞肺がんに用いる、DLL3×CD3二重特異性T細胞エンゲージャーである。
- 腫瘍細胞上のDLL3とT細胞上のCD3をつなぎ、元来の抗原特異性に依存せずT細胞傷害を起こす。
- 短半減期BiTEにエフェクター機能を抑えたFcを加え、固形がんで2週ごとのT細胞リダイレクトを実用化した点が重要である。

## 1. どんな病気か

小細胞肺がん（SCLC）は、神経内分泌形質を持つ肺がんで、増殖と遠隔転移が速い。咳、呼吸困難、胸痛のほか、異所性ホルモン産生を来すことがある。多くは診断時に片側胸郭を越えた進展型で、白金製剤＋エトポシドと抗PD-L1抗体にいったん反応しても再増悪しやすい。[NCI](https://www.cancer.gov/types/lung/hp/small-cell-lung-treatment-pdq)

ほぼ一様なTP53・RB1機能喪失を背景に、ASCL1、NEUROD1、POU2F3などの転写因子で特徴づけられる複数の細胞状態が共存・移行する。再発時には薬剤耐性と腫瘍内不均一性が増し、免疫チェックポイント阻害だけでは十分なT細胞応答を作れない患者が多い。そこで、腫瘍表面へT細胞を物理的に連れてくる戦略が必要になった。一方、どの細胞状態が長期反応を決めるかは未解明である。

## 2. なぜこの分子を標的にするのか

DLL3はNotchリガンド様蛋白で、正常発生では主に細胞内でNotchをcis阻害する。SCLCでは神経内分泌転写因子ASCL1の下流で増え、通常と異なって細胞表面に提示される。正常組織での表面発現が乏しく、多数のSCLCで発現するため、T細胞を誘導する「腫瘍の住所」として価値がある。[PMDA審査報告書](https://www.pmda.go.jp/drugs/2025/P20250114001/112292000_30600AMX00310_A100_1.pdf)

DLL3を塞ぐだけで腫瘍を止めるのではなく、CD3架橋で細胞傷害を持ち込む点が本剤の標的設計である。低い抗原密度でも前臨床では傷害できたが、DLL3発現は不均一で変化し得る。組織DLL3検査は現行承認で必須ではなく、発現量、T細胞機能、腫瘍量を統合した反応予測法はまだ確立していない。[Mishraら](https://pmc.ncbi.nlm.nih.gov/articles/PMC13067943/)

## 3. どんな抗体として設計されたか

### 開発企業

AmgenがBiTE技術を基盤にAMG 757として創製し、前臨床から国際共同臨床開発、承認、販売まで担った。日本の審査資料でも申請者による創製とされる。

### 基本設計と作用の仕組み

抗DLL3 scFvと抗CD3ε scFvを直列につなぎ、さらにヒトIgG1由来の一本鎖Fc（scFc）を融合した、982アミノ酸の一本鎖二価二重特異性蛋白である。DLL3陽性腫瘍とT細胞を近接させると、MHCによる抗原提示に依存せず免疫シナプスが形成され、パーフォリン／グランザイム放出と連続的な腫瘍細胞傷害が起こる。[Giffinら](https://pubmed.ncbi.nlm.nih.gov/33203642/)

### 設計上の工夫

scFcの6残基置換は安定性を高め、Fcγ受容体・C1q結合とADCC／CDCを抑える。目的はFcによる非特異的なT細胞架橋を避けることにある。一方、FcRn結合は保たれ、Fcなしブリナツモマブの約2時間という半減期に対し、臨床で終末相半減期約5.7日を得て2週ごとの投与を可能にした。初回1 mgから10 mgへ段階増量し、副腎皮質ホルモン前投与と輸液を組み合わせるのは、最初の急なサイトカイン放出を弱めるためである。[PMDA審査報告書](https://www.pmda.go.jp/drugs/2025/P20250114001/112292000_30600AMX00310_A100_1.pdf)

## 4. 病態から作用まで

```mermaid
flowchart LR
    A["ASCL1優位の神経内分泌SCLC"] --> B["腫瘍表面にDLL3を提示"]
    C["タルラタマブの抗DLL3 scFv"] --> B
    C --> D["抗CD3 scFvでT細胞を近接"]
    D --> E["免疫シナプス形成・T細胞活性化"]
    E --> F["パーフォリン／グランザイム放出"]
    F --> G["DLL3陽性腫瘍細胞を傷害"]
```

## 5. 何が画期的だったのか

2024年に米国で迅速承認され、DLL3標的薬として、またSCLCに対するT細胞エンゲージャーとして初の承認薬となった。2025年には、白金製剤後の第III相比較試験で標準化学療法に対する全生存期間延長（中央値13.6対8.3カ月）が示され、米国で通常承認へ移行した。[FDA](https://www.fda.gov/drugs/cancer-approvals/fda-grants-traditional-approval-tarlatamab-dlle-extensive-stage-small-cell-lung-cancer) 重要なのは、BiTEの小型な細胞架橋部とFcRn再利用を一分子に統合し、血液がん中心だったT細胞リダイレクトを、反復静注可能な固形がん治療へ進めたことである。

> **一言で評価：** この抗体の革新性は、SCLCの神経内分泌系譜を示すDLL3を足場に、半減期延長型BiTEでT細胞を固形腫瘍へ強制的に動員したことにある。

## 6. 実際の医療での位置づけ

2026年12月6日時点の日本では、がん化学療法後に増悪したSCLCへ単剤で用いる。1日目1 mg、8日目10 mg、15日目以降10 mgを2週ごとに1時間かけて静注する。一次治療での有効性・安全性や他の抗悪性腫瘍薬との併用は承認上確立していない。[PMDA電子添文](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/112292_4291477D1029_1_03)

重要な毒性は、作用機序と直結するサイトカイン放出症候群（CRS）と、ICANSを含む神経学的事象である。特に初回・2回目は前投薬、輸液、緊急対応可能な施設での監視を要する。血球減少、感染症、肝障害にも注意する。全例に効くわけではなく、抗原低下、神経内分泌形質の変化、T細胞機能不全が抵抗性候補だが、臨床的な寄与は研究途上である。

## 7. 類薬との違い

| 項目 | タルラタマブ | ブリナツモマブ |
|---|---|---|
| 腫瘍側標的 | DLL3（SCLC） | CD19（B細胞性ALL） |
| 形式 | scFv–scFv–scFc、約105 kDa | FcなしタンデムscFv、約54 kDa |
| 投与 | 段階増量後、2週ごと静注 | 28日間持続静注 |
| 設計上の特徴 | Fcエフェクター抑制＋FcRnによる半減期延長 | 小型・Fcなしだが半減期が短い |
| 主な制約 | CRS、ICANS、初期監視、DLL3不均一性 | CRS、神経毒性、持続輸液、CD19逃避 |

最重要の違いは、タルラタマブがBiTEの細胞架橋原理を保ちながらscFcで体内滞留を延ばし、固形がんで間欠投与を成立させた点である。[ビーリンサイト電子添文](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/112292_4291445D1029_2_03)

## 8. この抗体から学べること

- **疾患生物学：** SCLCの神経内分泌細胞状態は、治療標的DLL3の発現と耐性の両方を規定し得る。
- **標的選択：** 必須ドライバーでなくても、腫瘍選択的な表面抗原は免疫細胞を呼ぶ住所になる。
- **抗体設計：** Fcは細胞傷害を担わせず、FcRnによる滞留だけを利用するよう役割を再設計できる。
- **残る課題：** DLL3検査の標準化、一次・獲得耐性、長期反応患者の選別、CRS・神経毒性の負担軽減。
- **次に読む抗体：** FcなしBiTEのブリナツモマブ、完全長IgG型T細胞エンゲージャーのグロフィタマブ。

## 参考文献

1. イムデトラ点滴静注用1 mg／10 mg 電子添文（第5版）. 医薬品医療機器総合機構, 2026. [PMDA](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/112292_4291477D1029_1_03)（2026年12月6日アクセス）
2. イムデトラ点滴静注用1 mg／10 mg 審査報告書. 医薬品医療機器総合機構, 2024. [PMDA](https://www.pmda.go.jp/drugs/2025/P20250114001/112292000_30600AMX00310_A100_1.pdf)（2026年12月6日アクセス）
3. IMDELLTRA Prescribing Information. U.S. Food and Drug Administration, 2026. [FDA](https://www.accessdata.fda.gov/drugsatfda_docs/label/2026/761344s002lbl.pdf)（2026年12月6日アクセス）
4. FDA grants traditional approval to tarlatamab-dlle for extensive-stage small cell lung cancer. U.S. Food and Drug Administration, 2025. [FDA](https://www.fda.gov/drugs/cancer-approvals/fda-grants-traditional-approval-tarlatamab-dlle-extensive-stage-small-cell-lung-cancer)（2026年12月6日アクセス）
5. Small Cell Lung Cancer Treatment (PDQ®). National Cancer Institute. [NCI](https://www.cancer.gov/types/lung/hp/small-cell-lung-treatment-pdq)（2026年12月6日アクセス）
6. Giffin MJ, et al. AMG 757, a half-life extended, DLL3-targeted bispecific T-cell engager, shows high potency and sensitivity in preclinical models of small-cell lung cancer. *Clin Cancer Res*. 2021;27:1526–1537. [PubMed](https://pubmed.ncbi.nlm.nih.gov/33203642/)
7. Ahn MJ, et al. Tarlatamab for patients with previously treated small-cell lung cancer. *N Engl J Med*. 2023;389:2063–2075. [PubMed](https://pubmed.ncbi.nlm.nih.gov/37861218/)
8. Mountzios G, et al. Tarlatamab in small-cell lung cancer after platinum-based chemotherapy. *N Engl J Med*. 2025;393:349–361. [PubMed](https://pubmed.ncbi.nlm.nih.gov/40454646/)
9. Mishra A, et al. Circulating tumor cells predict response to the DLL3-targeting bispecific antibody tarlatamab. *Cancer Discov*. 2026;16:911–930. [PubMed](https://pubmed.ncbi.nlm.nih.gov/41532856/)
10. ビーリンサイト点滴静注用35 μg 電子添文. 医薬品医療機器総合機構, 2026. [PMDA](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/112292_4291445D1029_2_03)（2026年12月6日アクセス）
