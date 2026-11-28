# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：[tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：[tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})、　[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning in S3 buckets'})
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：実装
- やったこと： make_quizに範囲外を指定した場合に、returnとraiseで結果の違いを比較した。
- 結果： make_quizのreturnでエラーメッセージを返すようにした場合は、そのメッセージを基に回答が作成されたが、raiseの場合はget_lecture_summaryのメッセージが返却されるため、これを基に回答が作成されていた。
- 気づき・疑問： raiseでは状況に応じた回答を引き出すことが難しいため、returnでエラーメッセージを返す方が望ましいように見えた。
