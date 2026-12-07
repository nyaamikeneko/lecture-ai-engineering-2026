# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：`glossary_search_glossary`
- STEP 2 の [tool call]：`glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：`fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
- STEP 4 の [tool call]：`aws_search_documentation({'search_phrase': 'Amazon S3 versioning'})`
- 気づき・疑問：MCP経由でもモデルに見えるツールは名前・説明・引数から成り、通常の関数ツールと同様に選択される。STEP 2ではツールの戻り値に用語集の定義が含まれ、その後の応答で回答に使われた。サーバー名を名前に含めることで、異なるサーバーの同名ツールを区別できる。外部サーバーに渡した質問は接続先にも送られるため、提供元と扱うデータを確認してから使う必要がある。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py` に `get_lecture_summary` を公開する登録を追加した。ツールの実装は既存の `app/tools.py` を利用し、エージェント側の設定は変更しなかった。
- 結果：`--list-tools` に `glossary_search_glossary` と `glossary_get_lecture_summary` が表示された。「第2回では何を学びますか？」では `glossary_get_lecture_summary({'lecture': 2})` が呼ばれ、講義要点を使った回答が返った。`uv run pytest -q` も通過した。
- 気づき・疑問：MCPはツールの実装と利用側を分離できるため、サーバー側で公開範囲を追加するとクライアントの接続設定を変えずに機能を増やせる。便利さと同時に、公開するツールの権限・説明・入力データの範囲を設計する責任もある。
