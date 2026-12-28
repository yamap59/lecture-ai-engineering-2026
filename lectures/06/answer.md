# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
- STEP 2 の [tool call]：
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
  - mcp_server.pyに `server.tool()(tools.get_lecture_summary)` を追加
  - `uv run python -m app.mcp_agent --list-tools` コマンドで、glossary_get_lecture_summary が増えたことを確認
  - `uv run python -m app.mcp_agent --trace "第2回では何を学びますか？"` コマンドで glossary_get_lecture_summary を呼ばれることを確認
- 結果：
  - `uv run python -m app.mcp_agent --list-tools`
    ```
    [server] glossary: コマンドで起動（uv run python -m app.mcp_server）
    [server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
    [server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
    モデルに見えているツール: 8 個

    [glossary_search_glossary]
    講座の用語集から用語を検索し、定義と、どの回で扱うかを返す。
    
    AIエンジニアリングの用語や、この講座（AIE2026）に固有の言葉について
    答える前に使うこと。query には調べたい用語を1つだけ入れる（例: "LoRA"）。
    引数: {"query": {"title": "Query", "type": "string"}}

    [glossary_get_lecture_summary]
    指定した回（1始まりの整数）の講義の要点を返す。
    
    「第3回では何を学ぶ？」のように、回の内容や関係を聞かれたときに使う。
    引数: {"lecture": {"title": "Lecture", "type": "integer"}}

    ... 以下略
    ```
  - `uv run python -m app.mcp_agent --trace "第2回では何を学びますか？"`
    ```
    [server] glossary: コマンドで起動（uv run python -m app.mcp_server）
    [server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
    [server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
    [model] gemini-3.5-flash-lite
    [tools] MCP サーバー（app/mcp_servers.json）
    第2回では**「ファインチューニングとLoRA」**を学びます。

    具体的なねらいや要点は以下の通りです。

    ### 1. この回のねらい
    - 事前学習とファインチューニングの違い、およびファインチューニングが向く場面・向かない場面を理解する。
    - LoRAの考え方を理解し、Google Colab上で小さなモデルをLoRAで学習させる。

    ### 2. 主な要点
    * **事前学習とファインチューニング**：汎用的な言語能力を持つモデルを、目的に合うデータで追加学習させる仕組み。
    * **向く場面・向かない場面**：出力形式や口調の調整には向くが、新しい知識や頻繁に変わる情報はRAGや外部データ参照が向く。
    * **SFT（教師あり微調整）**：入出力のペアを用いた学習データの重要性。
    * **PEFTとLoRA**：全パラメータを更新せず、低ランク行列を追加して効率的に学習・省メモリ化する仕組み。
    * **QLoRA**：4bit量子化とLoRAを組み合わせた手法。
    * **過学習への注意**：検証データの活用や過学習の回避。

    関連する回：第2回

    --- trace ---
    [tool call]   glossary_get_lecture_summary({'lecture': 2})
    [tool return] glossary_get_lecture_summary -> # 第2回 ファインチューニングとLoRA

    ## この回のねらい

    - 事前学習とファインチューニングの違い、ファインチューニングが向く場面と向かない場面を理解する
    - LoRAの考え方を理解し、Google Colab上で小さなモデルを…
    [usage] 入力 6,046 tokens / 出力 293 tokens / モデル応答 2 回
    ```
- 気づき・疑問： MCPサーバを挟むことでエージェントがtoolに関する詳細な仕様に立ち入らずに良くなり、実装が楽になる。MCPサーバの先のtoolの仕様変更について、MCPサーバ側のみ改修し、公開する仕様のドキュメントの修正をするだけでエージェント側はそれを使うことができるようになることがわかった。
