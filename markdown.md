---
marp: true
theme: customLT
class: lead
paginate: true
size: 16:9
---

<!---_class: title--->
# MarkdownからスライドとブログとLPを生成する話
<br>
<br>
<br>

> # テーマ
>
> ### AI時代のキャリアとの付き合い方

<br>
<br>
<br>
角田 智寛(Tomohiro Kakuta)

---

<!-- _header: 自己紹介 -->
# 合同会社TecH-X　![height:50](./img/logo.png)
# 代表 角田 智寛(かくたともひろ)

## 経歴
### 2016年 外資系IT企業へ入社
### 2018年 フリーランスエンジニアとして独立
### 2023年 合同会社TecH-Xを設立　代表に就任
### 2026年　shopifyアプリ開発/ITスクール講師/AWS構築

## 趣味
- 餃子、ワイン、日本酒、映画、読書

![bg right:33% height:400](./img/me.jpg)
<!-- footer: 20260129LT会 -->

---

<!-- _header: Markdownとは -->

# web向けの文章用フォーマット

<br>

## 活用事例
- githubのREADME
- APIリファレンス
- ブログ記事(QiitaやZenn)
- Wordpressでのホームページ


# エンジニアは**Markdownが得意**


![bg right:45% height:400](./img/flow.drawio.svg)

---

<!-- _header: MARPについて -->

# markdownからスライドをつくるツール


## 従来のスライド作成
- レイアウト調整が大変(4:3から16:9など)
- ファイル管理が面倒

## Marpなら
- **構成に集中できる**
- Git管理できる
- 再利用しやすい

![bg right:40% height:300](./img/marp.png)

---

<!-- _header: MarkdownからLP -->

# chatGPTにMarkdownを読み込ませてHTML形式への変換

<br>
<br>

##  cloudflareにて連携すれば、markdownの変更から再度生成するごとにページが自動で更新される

![bg right:40% height:300](./img/cloud.png)


---

<!-- _header: Markdownからブログへ -->

# ・QiitaやZennであればmarkdownをそのまま使える
# ・noteの場合は編集が必要

<br>
<br>

---
<!-- _header: 本題：エンジニアのキャリア選択について -->

# 厚生労働省の資料より
「IT・デジタル人材の労働市場に関する研究調査事業」より

- 職種 < スキル  
- 業務内容は常に変化  
- 学び直しが前提

# AI時代でも価値が高い領域

- 企画・設計・要件定義  
- プロジェクト管理  
- 技術とビジネスをつなぐ役割  

## 単純作業は自動化され、判断や設計が価値になる


---

<!-- _header: スキルレベルの把握方法 -->

# 面談をより重要視する傾向に


- 現場担当者が、履歴書に記載されたプロジェクト内容を*面接時*に深く掘り下げることで、ITスキルのレベル等を正確に把握することを心掛けている。

- 現場担当者が*一次面接*などにおいて社内の人材と照らし合わせることで、候補者のITスキルレベルの把握を試みている。

- 履歴書に記載されたプロジェクトの規模やプロジェクト内での立ち位置などを面接時に掘り下げつつ、*業界歴30年の代表取締役自らが面談*する中で、ITスキルのレベルを総合的に判断している。

## ロート製薬はエントリーシートの書類選考廃止<br>対話を起点とした「Entry Meet採用」を導入

参考：https://www.rohto.co.jp/news/release/2025/1215_01
　　　「IT・デジタル人材の労働市場に関する研究調査事業」

![bg left:40% height:300](./img/meet.png)

---
<!-- _header: 本題：スキルレベルの把握方法 -->

# 最初は年次で自動昇格、それ以降はヒューマンスキルが必要に
<br>

- 下位者は年次での自動昇格となるが、等級がそれ以上の技術職は
  「ITSS（ITSSDSおよびiCD）」に沿って、昇格（昇進）を決定(A社)

- 知識そのもののは重要ではないため、
*メンバーシップや問題解決能力、資料作成能力等*を重視して評価(B社)

- 管理職に昇進できるのは、技術力だけではなく*マネジメント能力*もある社員(C社)

※ITSS：IPAが定めるITスキルを評価する指標のこと

参考：IT・デジタル人材の労働市場に関する研究調査事業


---
<!-- _header: 実際にあった話 -->

![bg left ](./img/robot.png)

# 2025年6月<br>カスタマーサポート案件が終了

## 理由<br>他社から「AIチャットボット + 少人数」の提案があったため


---


---


<!-- _header: 参考文献 -->

# 

# Marp Basic Sample
https://speakerdeck.com/yhatt/marp-basic-example?slide=12


---


1. **Bold bold bold bold bold**
2. *Italic italic italic italic italic*
3. Mathematical formula
$$
\int^2_0 (x+1)dx=\left[\frac{1}{2}x^2+x\right]^2_0=4
$$ 
4. Code
```c
#include <stdio.h>
int main() {
   printf("Hello, World!");
   return 0;
}
```
---
<!-- _header: 3分割サンプル-->

![bg blur:0px height:500](./img/me.jpg) 
![bg blur:0px height:500](./img/me.jpg) 
![bg blur:0px height:500](./img/me.jpg) 
