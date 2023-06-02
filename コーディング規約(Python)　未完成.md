# ドキュメントコメント
- Pythonのクラスや関数のコメントはドキュメントコメント(Googleスタイル)を採用する
- 関数の引数には型アノテーションを使用する

[Google スタイルの docstring をドキュメントに取り込む](https://www.sphinx-doc.org/ja/master/usage/extensions/napoleon.html)

## Googleスタイル
※これはGoogleスタイルの説明であるため、型アノテーションを使っていません。
```
def func(arg1, arg2):
    """Summary line.

    Extended description of function.

    Args:
        arg1 (int): Description of arg1
        arg2 (str): Description of arg2

    Returns:
        bool: Description of return value

    """
    return True
```

docstring が1行で終わる場合は、同じ行を """ で閉じるようにしてください
```
def func():
    """Summary line."""
```


## ルールに沿った使用例
```
def add(int: a, int b) -> int:
    """足し算する関数.

    値を2つ受け取り、足した結果を返す.

    Args:
        a (int): 変数
        b (int): 変数
    Reruens:
        int: aとbを足した結果
    """

    return a + b
```