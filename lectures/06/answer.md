# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：search_materials, glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
                        aws_aws___search_documentation({'topics': ['general'], 'search_phrase': '"Using versioning" Amazon S3 S3 バージョニング'})
- 気づき・疑問：awsにおいて、検索結果に応じて日本語の検索クエリに英語のキーワードを追加し、自律的に再検索している点が興味深かった。最初から英語で検索すれば、Tool Callの回数を削減できるのではないかと感じた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル： 発展
- やったこと：CodexのMCPサーバーの設定方法を公式ドキュメントで調べ、演習で使用した app/mcp_servers.json と比較した。
- 結果：演習ではJSON形式、CodexではTOML形式の設定ファイルを使用していたが、command、args、url などの設定項目は共通していた。
- 気づき・疑問：ソフトウェアによって設定ファイルの形式は異なるが、基本的な設定項目は共通しておりMCPの汎用性の高さを感じた。
