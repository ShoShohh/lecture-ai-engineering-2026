# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：[tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
  - [tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
  - [tool call]   aws_aws___search_documentation({'topics': ['general', 'reference_documentation'], 'search_phrase': 'What is S3 Versioning'})
- 気づき・疑問：サーバーを設定に追加すると、そのサーバーのツール名・説明・引数が一覧に加わった。STEP 3のツール説明にはモデルの振る舞いを誘導する文も含まれていたため、外部サーバーは提供元だけでなく説明内容も確認して使う必要があると感じた。STEP 4ではURL接続したAWSサーバーの検索ツールが2回呼ばれ、回答に使われた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py` のTODOの下に `server.tool()(tools.get_lecture_summary)` を追加し、ツール一覧・質問時のtrace・テストで確認した。
- 結果：ツール一覧は7個から8個になり、`glossary_get_lecture_summary` が表示された。「第2回では何を学びますか？」では `{'lecture': 2}` で呼ばれ、第2回の内容が返った。モデル応答は2回。`uv run pytest -q` は21件すべて通過した（4.37秒）。
- 気づき・疑問：エージェント側のコードや設定を変えなくても、MCPサーバーでツールを公開すると、エージェント起動時の一覧に追加されて利用できた。