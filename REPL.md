現在のプログラムでは、`eval`関数に渡しているプログラムを変更するたびにコンパイルし直す必要があり非常に不便です。

そこで、REPLと呼ばれるものを導入します。REPLはRead-Eval-Print Loopの略で、対話的にプログラムを実行することができるものです。

## 標準入力

REPLを実装する前に、Go言語でユーザからの入力をどのように受け取るかを説明します。

Go言語では、`bufio`パッケージの`Scanner`を使用することで入力を一行ずつ取得することができます。以下にその使用例を示します。

```go
package main

import (
	"bufio"
	"fmt"
	"os"
)

func main() {
	s := bufio.NewScanner(os.Stdin)
	for s.Scan() {
		line := s.Text()
		fmt.Println(">", line)
	}
}
```

実行結果:
```
hoge
> hoge
piyo
> piyo
```

## REPLの実装

ここまでに説明した技術を用いてREPLを実装します。入力を一行受け取り、それを`eval`関数に渡すだけで実装は完了です。
実装後のプログラムは以下のようになります。

https://github.com/arata-nvm/minnite/commit/7eb87e1429c4ab5b40061eb2cbcf8227135e3d98

## REPLをもっと使いやすくする

REPLを実装したことで少し便利になりましたが、実行のたびに変数の値がリセットされるので複数の処理をしたいときは一行にして書く必要があります。これでは不便なので、改善しましょう。

今現在、変数の情報は`eval`関数内にある`vars`という配列が保持しています。この配列を`repl`関数へ移動させることで変数の値を保持するようにします。

実装後のプログラムは以下のようになります。

https://github.com/arata-nvm/minnite/commit/3b8a052b82187c233cadc6261377fd1c0d3850f5

> プログラム内に出てくる`vars[:]`が気になるならば、https://qiita.com/seihmd/items/d9bc98a4f4f606ecaef7 を参照するとよいです。（読み飛ばしても全く問題はありません）

<br>

以上の変更によって、次のようなプログラムが実行できるようになりました。

```
> a=1;
> b=a+9;
> ?b;
10
```
