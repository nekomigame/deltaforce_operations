---
title: 弾薬とアーマーのティア仕様（貫通・ダメージ軽減メカニズム）
category: gear_and_items
last_updated: 2026-12-09
season_or_version: 調査時点（2026-12-09）
status: verified
---

# 弾薬とアーマーのティア仕様（貫通・ダメージ軽減メカニズム）

## 概要
デルタフォース「オペレーションズ（Operations）」では、弾薬・ボディアーマー・ヘルメットに **Lv.1（白/灰）〜 Lv.6（赤）**（一部重狙撃弾は Lv.7）のティアが設定されています。

戦闘時のHPダメージは、武器自体の基礎威力だけでなく**「弾薬の貫通レベル」と「相手のアーマーレベル」の差**によって **0%〜100%** の範囲で大きく変動します。

---

## 詳細仕様・メカニズム

### 1. ティア（レベル）の分類

| レベル | カラー表記（目安） | 主な用途・位置づけ |
| :---: | :--- | :--- |
| **Lv.1** | 白 / 灰（Common） | 最低ランク。初期装備・低難度AI向け。 |
| **Lv.2** | 緑（Uncommon） | 予算を抑えた探索・低コスト装備向け。 |
| **Lv.3** | 青（Rare） | 通常マップ（Easy）での基本的なライン。 |
| **Lv.4** | 紫（Epic） | 中〜高難度マップ向けの標準〜準主力クラス。 |
| **Lv.5** | 金（Legendary） | 機密（Normal）以上の高難度マップにおける主力クラス。 |
| **Lv.6** | 赤（Ultimate） | 最高峰のエンドゲーム装備・高リスク高リターン向け。 |
| **Lv.7** | 特殊（一部大口径弾） | 特定の重スナイパー用（.338 / .50 BMG 等）の特殊弾薬。 |

---

### 2. レベル差によるHPダメージ貫通率・軽減率

アーマーで保護された部位（胸部・頭部）に命中した際、**「弾薬レベル − アーマーレベル」**の差によってダメージの通り方が以下のように決まります。

| レベル差（弾薬 − 防具） | 例（弾薬 vs 防具） | HPへのダメージ貫通率 | アーマーによる軽減率 | 挙動の詳細 |
| :---: | :--- | :---: | :---: | :--- |
| **+2 以上** | 金弾(Lv.5) vs 青防具(Lv.3) | **約 100%** | ほぼ 0% | 過貫通に近い挙動。アーマーによるHP軽減をほぼ受けず、武器・弾薬本来のダメージがそのまま通る。 |
| **+1** | 紫弾(Lv.4) vs 青防具(Lv.3) | **約 75%** | 約 25% | 高い貫通力を発揮し、わずかな軽減のみで大きなHPダメージを与える。 |
| **±0（同レベル）** | 紫弾(Lv.4) vs 紫防具(Lv.4) | **約 50%** | 約 50% | アーマーが約半分を軽減する（※過去の調整環境では25%貫通とされていた時期あり）。 |
| **-1** | 青弾(Lv.3) vs 紫防具(Lv.4) | **約 25%（〜 0%）** | 約 75%（〜 100%） | 大幅に軽減される。情報源・時期によって「約25%貫通」とする解説と「アーマー破壊まで0%」とする解説の両方が存在する。 |
| **-2 以下** | 青弾(Lv.3) vs 金防具(Lv.5) | **0%** | **100%（完全ブロック）** | **アーマー耐久値が0になるまでHPダメージが一切通らない**。防具の耐久値を削り切って破壊した後の弾から通常ダメージが通る。 |

> **バージョン・情報源による差異の注記**
> - 同レベル時（±0）の貫通率は、初期環境（約25%）からバランス調整を経て約50%へ緩和された経緯が複数の英語圏ガイドで言及されています。
> - 格上防具（特に -1 と -2 以下）の境界については、「-1 で約25%貫通、-2 以下で 0%」とする資料と、「アーマーレベルが弾薬レベルを上回っている間はすべて 0%」とする資料の双方が確認されています。

---

### 3. 貫通レベル以外にダメージを左右する要素

1. **基本ダメージ倍率（肉ダメージ倍率）とアーマーダメージ倍率**
   - 各弾薬には、無装甲部位へ与える**基本ダメージ倍率（Damage Ratio）**と、防具の耐久値を削る**アーマーダメージ倍率（Armor Penetration / AP）**が個別に設定されています。
   - 低ティア弾や肉ダメージ特化弾は「貫通レベルが低い代わりに肉ダメージ倍率が高い（100%超）」傾向があり、高ティア徹甲弾は「貫通レベルが高い代わりに肉ダメージ倍率が控えめ（例：0.85〜1.0倍程度）」な調整を受ける場合があります。
2. **無装甲部位（手足・顔の露出部）のダメージ**
   - 腕・脚などの四肢はアーマーで保護されていないため、**どのティアの弾薬でもアーマーによる軽減を受けず直接HPダメージが通ります**（武器・弾薬固有の部位倍率および距離減衰は適用）。
3. **アーマー耐久値（Durability）の消耗と破壊**
   - 格下の弾でHPダメージがブロックされている間も、命中ごとにアーマー耐久値は削れていきます。耐久値が0になった後は防具が破損し、以降の弾は通常通りHPへ通ります。
4. **距離減衰（Range Falloff）**
   - 武器ごとの射程距離を超えると、貫通判定とは別に基礎ダメージおよび貫通性能が減衰します。

---

## 運用・攻略のポイント

- **出撃難易度に見合った弾薬を優先する**:
  - 同レベル帯（50%軽減）と2段階格上の弾（100%貫通）では、アーマー破壊前の1発あたりHPダメージに約2倍の差が生じます。予算が限られる場合でも、防具以上に**弾薬のティア（最低でも青 Lv.3、機密以上なら紫 Lv.4〜金 Lv.5）**をケチらないことが勝率に直結します。
- **低ティア弾で格上と戦う場合の対抗策**:
  - コスパ装備や装備チケットなどで低ティア弾（Lv.1〜2）しか持っていない状態で高ティアアーマーの敵に遭遇した場合は、胴体を撃ってもダメージが通りにくいため、**無装甲の脚（レッグメタ）や露出部**を狙うのが有効です。
- **金庫（セーフボックス）による弾薬保護**:
  - 金弾（Lv.5）や赤弾（Lv.6）は1発あたりの単価が非常に高いため、予備弾薬をセーフボックス（金庫 / Safe Box）に入れておき、リロード分だけリグやポケットへ補充する運用が定番です。

---

## 参照元
- [TimeSaver.gg - Delta Force Operations Ammo & Armor Guide](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEQKJXY1yHCCGJ40iuH1ht1k6h_bwE90MaNTauyimzYgpRHZPJfHjv6ubd_yRWGGsuyA8oPZ04ADNkkRQlGAmcHjNy2L0SLh-sDoTUqUPd6GFTeg9DsQcfV9aFWNu5faxz0eKwXN03Dg5DuPKMX83ewpyBV_veJVQ==)（確認日: 2026-12-09）
- [Guides Factory - Delta Force Ammo Penetration & Armor Mechanics](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHe4TM2AwxgctyhDQy4NozWgZcscdOZOJcvgden0dBhF0MT0BSSn34cUdZpuyBY5-DEB_Hdd6WMXLj4vFNzDOf4ZAqJ1Deo9RU3S9gFqwcGEvMc8A0mFj2jUGYiODmL_WT8oCYvRaWGeEeQHazt50EMxISI8MLeFd-sARwKNWPvpjMQoin88PrVJEmW7f9Rmqgoy0FyctkoskN-Zlw51w==)（確認日: 2026-12-09）
- [The Delta Handbook - Ballistics & Damage Mechanics](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGd3ZSh4AZ6GPKj03ozDRlKRTC8pJk_uLJSM_YB8GoIM8WISFOEe5xiEXOPItuYOrwm8SWx8rCHZhMvuKjvV0LVI6v_tx5UqvgWMgXR0iIgI-RLLXxiDRTc3p9s)（確認日: 2026-12-09）
- [GameWith デルタフォース攻略 - 弾薬・防具解説](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQES3_mwVr4uL6gNDiOlqATCp8bFCdt3ZkhxFhA7vak8NxU6Ooj2wBBxL1aqFU_faTMGLnZ_PCCfVqOcYZE79dCIKSgC2ko5gyQKZB17Xc1gP2HW2G2lIBs4vOIX)（確認日: 2026-12-09）
- [note - デルタフォース オペレーションズ 弾薬・アーマー検証記事](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEzuR3abG5JYBBtI5pfeVJxCd0pk8d83T-IFJ_MA-_bGA2l_NW1szQKf8GKSf3ppg-Cr1Vmo-LYnmZtMx6pImH0-uy-5OkwgVhLGejOsrX7L_6GFm4kN3I_Auo25QPLr1-sliqJcPR7)（確認日: 2026-12-09）
