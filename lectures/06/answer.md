# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：`glossary_search_glossary`
- STEP 2 の [tool call]：  [tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]： aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
 
  [tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'What is S3 Versioning? Amazon Simple Storage Service'})
- 気づき・疑問：接続設定を足すだけでツール一覧が1個から2個、さらに7個に増えた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 
- やったこと：`app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` を追加した。
- 結果：ツール一覧が7個から8個に増えた。「第2回では何を学びますか？」と質問すると、`glossary_get_lecture_summary({'lecture': 2})` が呼ばれ、第2回の概要が返った。テストは21件合格した。
- 気づき・疑問：サーバー側で既存の関数を1行登録すると、エージェントが起動時に更新されたツール一覧を取得し、質問に応じて新しいツールを使えた。
