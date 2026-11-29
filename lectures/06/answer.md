# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
  - aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
  - aws_aws___search_documentation({'topics': ['general', 'reference_documentation'], 'search_phrase': 'What is S3 Versioning Amazon S3 Developer Guide'})
- 気づき・疑問：入力トークンが STEP 2 は 715、STEP 3 は 2,230、STEP 4 は 11,193 と増えた。ツールを足すとその説明文が毎回モデルに渡り、取得したページや検索結果も入力に入るためと考えられる。ただし STEP ごとに質問が違い、STEP 4 はモデル応答が3回あったので、ツールの数だけの影響とは言い切れない。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
  - `app/mcp_server.py` の TODO の下に `server.tool()(tools.get_lecture_summary)` を1行書き足した
  - エージェント側（`app/mcp_agent.py`・`app/mcp_servers.json`）は変えていない。`git status` で、変更が `app/mcp_server.py` だけであることを確認した
- 結果：
  - `--list-tools`：モデルに見えているツールが 7 個 → 8 個になり、`glossary_get_lecture_summary` が増えた（説明文は `app/tools.py` の docstring、引数は `{"lecture": {"title": "Lecture", "type": "integer"}}`）
  - `--trace "第2回では何を学びますか？"`：`[tool call] glossary_get_lecture_summary({'lecture': 2})` が呼ばれ、第2回の要点（ファインチューニングと LoRA）をもとに回答した。`[usage] 入力 5,942 tokens / 出力 246 tokens / モデル応答 2 回`
  - `uv run pytest -q`：21 passed
- 気づき・疑問：「第2回では何を学びますか？」に対して、モデルは search_glossary ではなく get_lecture_summary を選んだ。手がかりは2か所あり、docstring の例文（「第3回では何を学ぶ？」のように〜）と、INSTRUCTIONS の「回の内容を聞かれたら get_lecture_summary を使う」である。1回の実行では、どちらが効いたのかは分からない。また、INSTRUCTIONS には「必ず search_glossary で用語集を確認する」ともあるのに、今回は呼ばれなかった。指示に「必ず」と書いても守られるとは限らないのか、という疑問が残った。
