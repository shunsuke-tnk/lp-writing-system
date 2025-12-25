# LP原稿作成システム

このシステムは、Cursorを使用して高品質なLP（ランディングページ）原稿を効率的に作成するためのものです。

## 目的

- 常に顧客心理に基づいた最高のLP設計書（テンプレート）を維持し、ブレのないLP原稿を作成する。
- 商品・サービスに関する情報を体系的に管理し、AIが正確に読み込めるようにする。
- 参考となるLP事例を常にコンテキストに含め、AIの出力を高品質に保つ。
- 品質チェックリストに基づいたセルフレビュープロセスを導入し、原稿の品質を向上させる。
- **複数のLPプロジェクトを同時に管理し、ファイルが混合しないようにする。**
- **商品情報を蓄積し、過去の情報を参照しながら継続的に品質を向上させる。**

## ディレクトリ構成

```
.cursor/rules/lp_creation_rule/
  ├── RULE.md
product_info/             # 複数の商品情報が蓄積されます
  ├── product_a.md
  ├── product_b.md
  ├── company_a/
  │   └── service_x.md
  └── ...
knowledge/
  ├── lp_template.md
  └── quality_checklist.md
references/
  ├── lp_example_1.md
  ├── lp_example_2.md
  └── lp_example_3.md
output/                   # プロジェクトごとにフォルダが作成されます
  ├── project_name_1/
  │   ├── draft.md
  │   └── article.md
  ├── project_name_2/
  │   ├── draft.md
  │   └── article.md
  └── ...
README.md
manual.md
prompts.md
.cursorignore
```

## 各ディレクトリ・ファイルの役割

- **.cursor/rules/lp_creation_rule/RULE.md**: AIへの指示を定義するルールファイル
- **product_info/**: LPを作成する対象の商品・サービス・会社に関する情報を格納（複数の商品情報が蓄積されます）
- **knowledge/lp_template.md**: 顧客心理に基づいた最強のLPテンプレート
- **knowledge/quality_checklist.md**: 品質チェックリスト
- **references/**: 参考となるLPの成功事例
- **output/**: 生成されたLP原稿（プロジェクトごとにフォルダが作成され、`draft.md`と`article.md`が保存されます）
- **README.md**: このファイル。プロジェクトの全体像と使い方を記述
- **manual.md**: 詳細な使用マニュアル
- **prompts.md**: プロンプト集
- **.cursorignore**: AIが読み込む必要のないファイルを除外

## 使用方法

1. **product_info/** に商品情報を格納する（複数の商品情報を蓄積できます）。
2. Cursorのチャットで、商品情報ファイルとプロジェクト名を指定してLP原稿の作成を指示する。
   ```
   @product_info/[商品情報ファイル名].md @knowledge @references
   
   プロジェクト名: [プロジェクト名]
   上記をすべて参照し、ルールに従ってLP原稿を作成してください。
   ```
3. 生成された `output/[プロジェクト名]/draft.md` を `quality_checklist.md` に基づいてレビューし、修正指示を出す。
4. 最終的な成果物として `output/[プロジェクト名]/article.md` を得る。

## プロジェクト管理について

このシステムは、**複数のLPプロジェクトを同時に管理**することを想定しています。

- **プロジェクト名の命名規則**:
  - 商品名ベース：`[商品名]_v[バージョン]`（例：`ai_lp_maker_v1`）
  - 日付ベース：`[YYYYMMDD]_[商品名]`（例：`20241225_ai_lp_maker`）
  - 会社名ベース：`[会社名]_[商品名]`（例：`company_a_product_b`）

- **プロジェクトフォルダの構造**:
  ```
  output/
    └── [プロジェクト名]/
        ├── draft.md
        └── article.md
  ```

- **商品情報の管理**:
  - `product_info` フォルダには、複数の商品情報が蓄積されます
  - 各商品情報は、独立したMarkdownファイルとして管理されます
  - サブフォルダを使用して、会社やカテゴリごとに整理することも可能です

詳細な使い方は、`manual.md` を参照してください。
