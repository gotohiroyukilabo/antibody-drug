---
generic_name: sutimlimab
brand_names:
  - Enjaymo
  - エジャイモ
developers:
  - True North Therapeutics
  - Bioverativ
  - Sanofi
  - Recordati Rare Diseases
targets:
  - complement C1s
modality: monoclonal_antibody
antibody_format: humanized_engineered_IgG4_kappa
therapeutic_areas:
  - immunology
  - hematology
diseases:
  - cold agglutinin disease
first_approval_year: 2022
report_date: 2026-12-03
evidence_cutoff: 2026-12-03
status: published
---

# スチムリマブ（エジャイモ／Enjaymo）

## まず3行で

- 寒冷凝集素症で起こる補体依存性の赤血球破壊を抑え、貧血や疲労を改善する抗体である。
- 古典的補体経路だけに必要な酵素C1sを阻害し、赤血球へのC3断片沈着と肝臓での貪食を上流で止める。
- 自己抗体を作るB細胞を除かずに溶血を速やかに制御する、初の寒冷凝集素症治療薬を実現した。

## 1. どんな病気か

寒冷凝集素症（CAD）は、主に高齢者に生じるまれな自己免疫性溶血性貧血である。骨髄の小さなクローン性B細胞集団が、赤血球I抗原を認識するIgM「寒冷凝集素」を産生する。54例の骨髄研究では、多くにCAD特有の低悪性度B細胞増殖が確認され、単なる寒冷刺激への過敏反応ではないことが示された。[Randenら](https://pmc.ncbi.nlm.nih.gov/articles/PMC3943313/)

末梢が冷えるとIgMが赤血球を架橋して凝集させ、同時にC1複合体を呼び込む。C1sがC4とC2を切断するとC3転換酵素が生じ、C3bで標識された赤血球は主に肝臓のマクロファージに除去される。結果は慢性貧血、強い疲労、息切れ、黄疸、寒冷時の先端チアノーゼやレイノー症状、血栓リスクである。保温と輸血は根本策ではなく、B細胞を減らすリツキシマブ治療は効果発現まで時間がかかり、全例には効かなかった。

## 2. なぜこの分子を標的にするのか

C1sはC1q・C1rとともにC1複合体を作るセリンプロテアーゼで、抗体が引き金を引く古典的経路の最初の増幅段階を担う。CADでは病因IgMと溶血の間にC1sが位置するため、ここを止めればC3オプソニン化と血管外溶血を一度に遮断できる。患者検体を用いた前駆抗体TNT003の実験では、C3断片沈着とマクロファージ様細胞による赤血球貪食が抑制された。[Shiら](https://pubmed.ncbi.nlm.nih.gov/24695853/)

C1sはレクチン経路と第二経路には不要であり、C3やC5を共通・終末段階で止めるより補体機能を選択的に残せる。一方、古典的経路も莢膜形成細菌への防御や免疫複合体処理を担うため感染リスクは消えない。またIgMの産生と赤血球凝集は止めないので、先端循環症状は残り得る。

## 3. どんな抗体として設計されたか

### 開発企業と基本設計

True North Therapeuticsがマウス抗C1s抗体TNT003を選択し、可変部をヒト化してTNT009（後のスチムリマブ）を創製した。Bioverativが2017年に同社を買収し、SanofiによるBioverativ買収後に臨床開発・承認を進めた。Recordati Rare Diseasesは2024年にSanofiから世界権利を取得し、現在の製造販売を担う。[Bioverativ SEC資料](https://www.sec.gov/Archives/edgar/data/1681689/000155837018000672/R9.htm) [Recordati](https://recordati.com/enjaymo/)

本剤は約145 kDaのヒト化IgG4κ抗体である。IgG4は補体を自ら活性化しにくく、さらにコアヒンジ安定化とFcγ受容体結合低下を目的とする2つのH鎖置換を持つ。これはC1sを酵素として阻害しつつ、細胞傷害や新たな補体活性化を避ける設計である。[PMDA審査報告書](https://www.pmda.go.jp/drugs/2022/P20220616001/780069000_30400AMX00202000_A100_1.pdf)

### 作用と設計上の工夫

FabがC1sに結合してC4切断を阻害し、古典的経路を選択的に止める。ペイロードや細胞除去機能は持たない。血中に豊富な可溶性標的を継続して抑えるため投与量は大きく、体重75 kg未満は6.5 g、75 kg以上は7.5 gを静注する。初回と1週後、その後は2週ごとで、間隔が空くとブレイクスルー溶血が起こり得る。[PMDA添付文書](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/870276_6399431A1023_2_02)

## 4. 病態から作用まで

```mermaid
flowchart LR
    A["クローン性B細胞が寒冷凝集素IgMを産生"] --> B["低温部でIgMが赤血球I抗原を架橋"]
    B --> C["C1sがC4・C2を切断"]
    C --> D["C3bが赤血球へ沈着"]
    D --> E["肝マクロファージが除去し貧血"]
    F["スチムリマブがC1sを阻害"] -.-> C
    F --> G["古典的経路と溶血を速やかに抑制"]
```

## 5. 何が画期的だったのか

従来は、輸血で失われた赤血球を補うか、化学免疫療法で自己抗体の供給源を減らす必要があった。スチムリマブは、病因クローンを消さず「自己抗体が赤血球を壊す実行回路」を選択的に遮断した。前治療輸血歴のある患者では溶血指標が早期に改善し、輸血歴のない患者を含むプラセボ対照試験でも貧血・疲労改善が再現された。[Röthら 2021](https://pubmed.ncbi.nlm.nih.gov/33826820/) [Röthら 2022](https://pmc.ncbi.nlm.nih.gov/articles/PMC9437710/)

米国で2022年2月に世界初承認され、日本でも同年6月に承認された。日本ではCADに対する初の治療薬であり、C1sという経路固有酵素を臨床標的として実証した点が重要である。[厚生労働省](https://www.mhlw.go.jp/content/12404000/000974956.pdf)

> **一言で評価：** この抗体の革新性は、寒冷凝集素を消すのではなく、その病原性が補体依存性溶血へ変換されるC1sの一点を選択的に断ったことにある。

## 6. 実際の医療での位置づけ

2026年12月3日時点、日本では成人の寒冷凝集素症に継続静注する。溶血性貧血を速やかに抑えたい患者、特に輸血を要する例や症候性貧血で価値が高い。治癒薬ではなく、休薬すると古典的経路が戻り再溶血し得る。IgM依存の凝集を直接止めないため、先端チアノーゼやレイノー症状だけが主問題の患者では効果が限定的である。

投与前に原則として髄膜炎菌・肺炎球菌ワクチンを接種し、感染徴候を監視する。重要な副作用は重篤な感染症、髄膜炎菌感染症、注入時反応である。残る課題は2週ごとの大量静注、長期補体阻害の安全性、溶血と循環症状を同時に制御する方法である。[PMDA添付文書](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/870276_6399431A1023_2_02)

## 7. 類薬との違い

| 項目 | スチムリマブ | リツキシマブ | エクリズマブ |
|---|---|---|---|
| 標的 | C1s | CD20 | C5 |
| 抗体形式 | ヒト化IgG4κ、Fc機能低減 | キメラIgG1κ | ヒト化IgG2/4κ |
| 作用の特徴 | 古典的経路を上流で選択阻害 | 寒冷凝集素を作るB細胞を減らす | 終末補体経路を阻害 |
| 強み | 溶血への作用が速く、C3沈着を防ぐ | 病因クローンへ上流から作用 | 血管内溶血とC5aを抑える |
| 弱点 | 凝集・IgM産生は残り、継続投与が必要 | 効果発現が遅く、無効・再発がある | CADの主なC3依存性血管外溶血が残る |

最重要点は阻害位置である。CADの赤血球破壊は主にC3沈着後の血管外溶血なので、C5より上流かつ古典的経路に限定されたC1sが、病態に合った切断点となる。

## 8. この抗体から学べること

- **疾患生物学：** 自己抗体の存在だけでなく、それを組織障害へ変換する補体段階が治療点になる。
- **標的選択：** 共通経路ではなく病的な入口に固有の酵素を狙えば、正常機能を一部温存できる。
- **抗体設計：** 可溶性酵素の中和には、Fc作用を抑えた安定化IgG4が適する。
- **残る課題：** 病因B細胞、赤血球凝集、溶血を一つの治療だけでは全て解決できない。
- **次に読む抗体：** 終末補体を止めるエクリズマブ、B細胞を除去するリツキシマブ。

## 参考文献

1. エジャイモ点滴静注1.1g 電子添文（2026年11月改訂）. 医薬品医療機器総合機構, 2026. [PMDA](https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/870276_6399431A1023_2_02)（2026年12月3日アクセス）
2. エジャイモ点滴静注1.1g 審査報告書. 医薬品医療機器総合機構, 2022. [PMDA](https://www.pmda.go.jp/drugs/2022/P20220616001/780069000_30400AMX00202000_A100_1.pdf)（2026年12月3日アクセス）
3. ENJAYMO Prescribing Information. National Library of Medicine / FDA, 2026. [DailyMed](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0a25363a-7781-d9f8-cb1c-be22987bf03b)（2026年12月3日アクセス）
4. 新医薬品の薬価算定について：エジャイモ点滴静注1.1g. 厚生労働省, 2022. [厚生労働省](https://www.mhlw.go.jp/content/12404000/000974956.pdf)（2026年12月3日アクセス）
5. Randen U, et al. Primary cold agglutinin-associated lymphoproliferative disease. *Haematologica*. 2014;99:497–504. [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC3943313/)
6. Shi J, et al. TNT003, an inhibitor of the serine protease C1s, prevents complement activation induced by cold agglutinins. *Blood*. 2014;123:4015–4022. [PubMed](https://pubmed.ncbi.nlm.nih.gov/24695853/)
7. Röth A, et al. Sutimlimab in Cold Agglutinin Disease. *N Engl J Med*. 2021;384:1323–1334. [PubMed](https://pubmed.ncbi.nlm.nih.gov/33826820/)
8. Röth A, et al. Sutimlimab in patients with cold agglutinin disease: results of the randomized placebo-controlled phase 3 CADENZA trial. *Blood*. 2022;140:980–991. [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC9437710/)
9. Bioverativ Inc. Acquisition of True North Therapeutics. SEC filing, 2017. [SEC](https://www.sec.gov/Archives/edgar/data/1681689/000155837018000672/R9.htm)（2026年12月3日アクセス）
10. Enjaymo global rights acquisition. Recordati, 2024. [Recordati](https://recordati.com/enjaymo/)（2026年12月3日アクセス）
