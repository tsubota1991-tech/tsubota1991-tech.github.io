---
layout: default
title: 坪田拓也ポートフォリオ
---

<style>
/* スクショ用の枠（角丸＋薄い影） */
img.screenshot{
  border: 3px solid #e2e8f0;      /* slate-200 */
  border-radius: 12px;
  padding: 2px;                   /* 画像との余白 */
  box-shadow: 0 4px 18px rgba(0,0,0,.08);
  max-width: 100%;
  height: auto;
}
/* 表の可読性を少しだけ上げる（テーマを壊さない範囲） */
table { border-collapse: collapse; width: 100%; }
table th, table td { border: 1px solid #e5e7eb; padding: .5rem .6rem; }
table thead th { background: #f8fafc; }
</style>

<nav style="text-align:center; margin: 1rem 0;">
  <a href="#profile">PROFILE</a> ・
  <a href="#skill">SKILL</a> ・
  <a href="#works">WORKS</a> ・
  <a href="#projects">PROJECTS（個人開発）</a> ・
  <a href="#contact">CONTACT</a>
</nav>

# PROFILE {#profile}

**自己紹介**  
坪田拓也と申します。
これまでにEXCELVBAでのアプリ開発からC++でのパッケージ改修、PHPを用いたキャンペーンサイトの構築等
９年間エンジニアとして業務を行ってきました。
現場着任してから初めて関わる言語ばかりでしたので未経験の開発環境でも学習等抵抗はありません。
様々なシステムに関わることができると幸いです。

---

# SKILL {#skill}

### レベル表記（目安）
- ★★★★★: 製品品質レベル／即戦力
- ★★★★☆: 一般公開レベル
- ★★★☆☆: 業務改善レベル
- ★★☆☆☆: 個人利用レベル
- ★☆☆☆☆: 触れた程度

#### Programming / Framework

| 技術 | レベル | メモ |
|---|---:|---|
| C++ / MFC | ★★★★★ | パッケージ製品の改修業務で使用 |
| ExcelVBA | ★★★★☆ | シミュレーションソフト、入力チェックツール作成 |
| PHP / Laravel | ★★★★★ | Webキャンペーンサイトの新規作成等 |
| JavaScript(ES) | ★★★☆☆ | フロント改善、軽いUI実装 |
| C＃ / ASP.Net | ★★☆☆☆ | 既存基幹の保守・機能追加 |
| COBOL | ★★☆☆☆ | 既存資産の解析・改修経験 |

#### Database / Ops

| 領域 | レベル | メモ |
|---|---:|---|
| SQLServer / SQL | ★★★★☆ | C++/MFC と合わせパッケージ改修で使用 |
| Oracle / SQL | ★★☆☆☆ | SQLチューニング、バッチ、運用 |
| MySQL / SQL | ★★★★☆ | Laravel と合わせた運用 |
| Docker / Compose | ★★★☆☆ | ローカル・検証環境の再現性担保 |
| GitHub| ★★★★☆ | ソースの差分管理で使用 |
| Linux| ★★★☆☆ | Docker環境、AWS環境で使用 |
| AWS / EC2 | ★★★☆☆ | Laravelを用いたキャンペーンサイトの構築に使用 |
| AWS / RDS | ★★★☆☆ | Laravelを用いたキャンペーンサイトの構築に使用 |
| AWS / S3 | ★★★☆☆ | Laravelを用いたキャンペーンサイトの構築に使用 |
| AWS / ロードバランサー | ★★☆☆☆ | Laravelを用いたキャンペーンサイトの構築に使用 |
| AWS / Auto Scaling | ★★☆☆☆ | Laravelを用いたキャンペーンサイトの構築に使用 |

---

# WORKS {#works}

> ※ 対応してきた案件の一例を記載いたします

## 医療系パッケージの保守・改修（C++/MFC + SQL Server）
**期間**：2017/07–2021/10  
**概要**：CDデュプリケータ出力や改ざん検知（タイムスタンプ）システム、設定ツール新規作成（約半年）などを担当。  
**体制**：約5名、1人あたり2製品を担当。


## キャンペーンシステム作成（PHP/Laravel）
**期間**：2022/11–2024/9  
**内容**：製菓メーカー様や医療品販売店様の販売促進用キャンペーンサイトの開発等に着手。  
**体制**：1人開発、1人レビュアーの計２名体制（どちらも担当しております）。

---

# PROJECTS（個人開発） {#projects}

## （自作・PR用）アンケートフォーム基盤（Laravel 10 + Docker）
> **業務案件ではなく、スキルPRのための個人開発**です。  
> 興味がある方は **GitHubのソース**をご覧ください 👉  
> **[tsubota1991-tech/questionnaire2025](https://github.com/tsubota1991-tech/questionnaire2025)**

![PHP](https://img.shields.io/badge/PHP-8.x-777bb3?logo=php)
![Laravel](https://img.shields.io/badge/Laravel-10.x-FF2D20?logo=laravel)
![Docker](https://img.shields.io/badge/Docker-Dev-2496ED?logo=docker)

- **概要**：管理画面で内容を設定できるアンケートフォームシステムを作成してます。
- **構成**：フォーム → 画面 → 設問 → 選択肢 を**データ駆動**で管理（表示順・型・バリデーション）  
- **運用**：Laravel実行環境構築、Seeder実行するとテスト用ユーザが設定されるので  
  　　   管理画面にログインしていただけると幸いです。  

**スクリーンショット**
- ![管理画面１](assets/img/画面1.png){: .screenshot }
- ![管理画面２](assets/img/画面2.png){: .screenshot }
- ![エンドユーザ画面](assets/img/画面3.png){: .screenshot }
---

# CONTACT {#contact}

- GitHub: [@tsubota1991-tech](https://github.com/tsubota1991-tech)
