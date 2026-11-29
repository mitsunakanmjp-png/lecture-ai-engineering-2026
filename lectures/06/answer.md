# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
  - aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
  - aws_aws___search_documentation({'search_phrase': 'Using versioning S3 developer guide overview', 'topics': ['general']})
- 気づき・疑問：MCP サーバーを設定すると、サーバーのツールがエージェントから使えるようになり、ツール名にはサーバー名が付くと分かった。STEP 4 では1つの質問に対して AWS の検索ツールが2回呼ばれていたが、検索語を変えてもう一度検索するのは、よりよい回答にするためなのか気になった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
- 結果：
- 気づき・疑問：
