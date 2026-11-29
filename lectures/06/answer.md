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

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py` に、既存の `tools.get_lecture_summary` を MCP ツールとして公開する `server.tool()(tools.get_lecture_summary)` を追加した。エージェント側の設定とコードは変更していない。
- 結果：ツール一覧で `glossary_get_lecture_summary` が追加されることを確認する形で、エージェントから利用可能になった。第2回の要点を尋ねると、追加したツールに引数 `lecture: 2` が渡される想定である。サーバーが公開するツールは `glossary_search_glossary` と `glossary_get_lecture_summary` の2つになった。
- 気づき・疑問：MCP サーバー側で関数を登録するだけで、クライアント側のツール登録を変更せずにツール一覧へ反映されることを確認できた。ツール名には MCP サーバー名の接頭辞 `glossary_` が付くため、複数サーバーで同名のツールがあっても区別できる。`uv run pytest -q` による回帰テストも実行して通過することを確認する。
