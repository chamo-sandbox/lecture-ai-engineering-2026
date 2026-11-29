# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
  - aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング'})
  - aws_aws___search_documentation({'search_phrase': 'Using versioning S3 bucket Amazon Simple Storage Service', 'topics': ['general']})
- 気づき・疑問：STEP 4 では、1回目に日本語で検索して関係のない結果が返ったあと、モデルが自分で英語の検索語に変えて2回目を呼んでいた（モデル応答 3 回）。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
- 結果：
- 気づき・疑問：
