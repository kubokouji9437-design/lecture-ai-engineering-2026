# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：[glossary_search_glossary]  
- STEP 2 の [tool call]：   glossary_search_glossary({'query': '3レベル'})  
- STEP 3 の [tool call]：   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})  
- STEP 4 の [tool call]：   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})  
[tool call]：   aws_aws___search_documentation({'search_phrase': 'Using versioning in S3 buckets', 'topics': ['general']})  

- 気づき・疑問：
疑問ではありませんが、MCPがどういうものかをこの演習で理解しました。
エージェントが作業をするための便利なツールが公開されていることを認識しました。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：mcp_agent.py に get_lecture_summary を追加して、mcp_agent に質問した。
- 結果：ツール呼び出しで glossary_get_lecture_summary が呼び出されて質問に答えた。
- 気づき・疑問：
使用できるツールに get_lecture_summary を追加したので、INSTRUCTIONSに従ってget_lecture_summaryを使うようになったと理解しました。
逆説的には、ツールが使用できるように許可されていないと、INSTRUCTIONSに書かれていても使わないことを理解しました。