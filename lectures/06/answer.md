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

- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
- 結果：
- 気づき・疑問：
