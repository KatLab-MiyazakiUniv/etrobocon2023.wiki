# ドキュメントコメント
- Pythonのクラスや関数のコメントはドキュメントコメント(Googleスタイル)を採用する
- 関数の引数には型アノテーションを使用する

[Google スタイルの docstring をドキュメントに取り込む](https://www.sphinx-doc.org/ja/master/usage/extensions/napoleon.html)

## Googleスタイル
※これはGoogleスタイルの説明であるため、型アノテーションを使っていません。

### クラスの場合
```
class sampleClass() :
    """クラスの説明タイトル

    クラスについての説明文

    Attributes:
        属性の名前 (属性の型): 属性の説明
    """
```

### 関数の場合
```
def func(arg1, arg2) :
    """関数の説明タイトル.

    関数についての説明文

    Args:
        引数の名前 (引数の型): 引数の説明

    Returns:
        戻り値の型: 戻り値の説明

    Note:
        注意事項などを記載
    """
    return True
```

docstring が1行で終わる場合は、同じ行を """ で閉じるようにしてください
```
def func():
    """関数の説明タイトル."""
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