# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：search_glossary
- STEP 2 の [tool call]：[tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
    [tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
    [tool call]   aws_aws___search_documentation({'search_phrase': 'What is S3 Versioning'})
- 気づき・疑問：MCPサーバーを経由することで、モデルと各種ツールの連携がシンプルになることを学べた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.pyを変更し、スライド通りget_lecture_summaryの呼び出しを追加した。
- 結果：
Tool callに成功した。

 uv run python -m app.mcp_agent --trace \
  "第2回では何を学びますか？"
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
第2回では、**「ファインチューニングとLoRA」**をテーマに、事前学習とファインチューニングの違いや、効率よくモデルを適応させるためのLoRAの仕組みを学びます。

具体的な要点は以下の通りです：

1. **事前学習とファインチューニング**
   - 事前学習で汎用的な言語能力を身につけたモデルに対し、目的に合うデータで追加学習（ファインチューニング）を行う仕組みや、向く場面・向かない場面を理解します。
2. **SFT（教師あり微調整）**
   - 入力と望ましい出力のペアで学習させる仕組みと、データの質・形式の重要性を学びます。
3. **PEFTとLoRA**
   - 全パラメータを更新せず、小さな低ランク行列だけを学習させることで、メモリや容量を大幅に削減できるLoRAの考え方を学びます。
4. **QLoRAや過学習への注意**
   - モデルを4bitに量子化してベースモデルの重みを抑えるQLoRAの仕組みや、学習における過学習への注意点を扱います。
5. **演習**
   - Google Colab上で小さなモデル（Qwen3.5-0.8Bなど）を架空のFAQデータでLoRA学習させ、出力形式の遵守率などの変化を実際に確認します。

関連する回：第2回

--- trace ---
[tool call]   glossary_get_lecture_summary({'lecture': 2})
[tool return] glossary_get_lecture_summary -> # 第2回 ファインチューニングとLoRA

## この回のねらい

- 事前学習とファインチューニングの違い、ファインチューニングが向く場面と向かない場面を理解する
- LoRAの考え方を理解し、Google Colab上で小さなモデルを…
[usage] 入力 5,942 tokens / 出力 326 tokens / モデル応答 2 回

- 気づき・疑問：
MCPサーバ経由にするかどうかで、どれくらいトークン使用数や、応答時間が変わるか気になった。