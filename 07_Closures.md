# クロージャー
*Closures*

**クロージャー**は、それ自体が「何かしらの機能」を果たすコードブロックです。
コードにおいて、クロージャーは「何かしらの機能」を受け渡すために使用されます。
Swiftのクロージャーは、C言語およびObjective-Cでのブロック、他のプログラミング言語でのラムダに似ています。

クロージャーは、それが定義された状況（コンテキスト）から「定数や変数への参照」をキャプチャーして保持できます。
これは、定数と変数への**閉じ込み(Closing-over)**として知られています。
Swiftは、キャプチャーに関わるメモリの管理をすべて処理します。

> **NOTE**\
> キャプチャーについて熟知している必要はありません。
> 詳しくは、[値をキャプチャーする](https://docs.swift.org/swift-book/LanguageGuide/Closures.html#ID103)で説明します。

[関数](https://docs.swift.org/swift-book/LanguageGuide/Functions.html)で説明したグローバル関数とネスト関数は、実際にはクロージャーの一種です。
クロージャーには、以下に挙げる3つの形式があります。

- 名前があり、値をキャプチャーしないクロージャー（グローバル関数）
- 名前があり、それを囲む関数から値をキャプチャーできるクロージャー（ネスト関数）
- 名前はなく、周囲のコンテキストから値をキャプチャーでき、軽量の構文で記述されるクロージャー（クロージャー式）

Swiftのクロージャーは簡潔な記述を実現するために、構文は常にシンプルでわかりやすい形式に最適化できます。
クロージャーの記述は、次の方法で最適化されます。

- コンテキスト（周辺のコード内容）からパラメータと返り値の型を推論する
- 単式クロージャーの値を暗黙的に返す
- パラメータ名の省略する
- 末尾クロージャー構文

# クロージャー式
*Closure Expressions*

「何かしらの機能」を果たすコードブロックに名前をつけて、より大きな関数に属する一部として定義するには[ネスト関数](https://docs.swift.org/swift-book/LanguageGuide/Functions.html#ID178)がありました。
それはさておき、簡単な方法で、関数名を宣言せずに関数を作成できると便利な場合があります。
特に、「関数型パラメータを受け取る関数」を使用する場合です。

**クロージャー式**は、クロージャーを1行で簡潔に記述できるようにする方法です。
また、手短に記述しても明快さや意図を見失うことがないように最適化することもできます。
以降、`sorted(by:)`メソッドを例に挙げて、クロージャー式が「どのように最適化されるか」を説明します。

## 並び替えのメソッド
*The Sorted Method*

Swift標準ライブラリには、配列の要素を並び替える`sorted(by:)`メソッドがあります。
このメソッドは、指定された「並べ替えクロージャー」に基づいて、配列をソート（並び替え）します。
`sorted(by:)`メソッドは「並べ替えの手続き」を完了すると、型とサイズが「元の配列」と同じ配列をコピーして返します。
コピーされた配列は、要素の順番が適切に並び替えられています。
つまり、`sorted(by:)`メソッドによって「元の配列」が変更されることはありません。

以降の例では、「名簿」を示す`names`配列をアルファベットの降順に並べ替えるために、`sorted(by:)`メソッドを使用します。
次のように、並べ替える前の`names`配列を定義します。

```swift
let names = ["Chris", "Alex", "Ewa", "Barry", "Daniella"]
```

`sorted(by:)`メソッドはパラメータとしてクロージャーを受け取ります。
このクロージャーは「配列の要素と同じ型の値」を2つ受け取ります。
そして、受け取った2つの値を並べ替えるために「最初の値を次の値よりも前に置くかどうか」を示す`Bool`値を返します。
つまり、この並べ替えクロージャーは「2つの引数」を並べ替えた結果、最初の値を次の値より「前に置く」なら、`true`を返します。
反対に、最初の値が次の値の「後に表示」される場合は、`false`を返します。

ここで並べ替える`names`配列に含まれる要素は、文字列です。
したがって、並べ替えクロージャーは`(String, String) -> Bool`型が適切です。
`sorted(by:)`メソッドのパラメータとなる「並べ替えクロージャー」は、適切な型に一致する必要があります。

`sorted(by:)`メソッドに並べ替えクロージャーを提供する方法のひとつは、引数として「適切な型の普通の関数」を渡すことです。
次の例は、`names`配列をアルファベットの降順に並べ替えます。

```swift
func backward(_ s1: String, _ s2: String) -> Bool {
    return s1 > s2
}
var reversedNames = names.sorted(by: backward)
// reversedNames is equal to ["Ewa", "Daniella", "Chris", "Barry", "Alex"]
```

ここでは、`sorted(by:)`メソッドに渡すための並べ替えクロージャーとして、`backward(_:_:)`関数を定義します。
最初の文字列`s1`が次の文字列`s2`よりも大きい場合、`backward(_:_:)`関数は`true`を返します。
その結果、並べ替えた後の配列では、`[s1, s2]`の順に並びます。
アルファベットにおいて、「より大きい」とは「アルファベットの後方」を意味します。
したがって、`"Barry"`は`"Alex"`よりも前に配置されることになり、アルファベットの逆順に並べ替えることができます。

配列の`sorted(by:)`メソッドの呼び出しでは、並べ替えクロージャーとして`backward(_:_:)`関数を指定します。
この並べ替えクロージャーは「次の値より大きいかどうか」を比較しているだけです（`a > b`）。
本来は、関数として定義するほどのコードではありません。
クロージャー式を使用すれば、並べ替えクロージャーをたったの1行（インライン）で記述できます。

## クロージャー式の構文
*Closure Expression Syntax*

一般的に、クロージャー式の構文は次の形式で記述されます。

`{ (parameters) -> ReturnType in
    statements
}`

クロージャー式のパラメータは`in-out`属性にできます。
また、可変長パラメータに名前を付けて使用することもできます。
パラメータと返り値の型として、タプルも使用できます。
ただし、クロージャー式のパラメータには既定値を設定できません 

次の例は、以前と同じく`names`配列をアルファベット降順に並べ替えますが、今度はクロージャー式で記述します。

```swift
reversedNames = names.sorted(by: { (s1: String, s2: String) -> Bool in
    return s1 > s2
})
```

このクロージャーが示す「パラメータと返り値の宣言」は、`(s1: String, s2: String) -> Bool`型です。
これは、`backward(_:_:)`関数の宣言（`func backward(_ s1: String, _ s2: String) -> Bool { ... }`）と完全に一致します。
ただし、インラインなクロージャー式の場合、「パラメータと返り値」の型は波括弧`{}`の内側に記述されます。

そして、クロージャーのボディが`in`キーワードの後に続きます。
つまり、クロージャー定義における`in`キーワードは「パラメータと返り値の型宣言の終わり」と「ボディの始まり」を示します。

なお、このクロージャーのボディは極めて短いので、ほんの1行で記述できます。
次の例は、並べ替えクロージャーをより簡潔に記述します。
クロージャーのボディが1行だけなので、`in`キーワード直後の改行を省略します。

```swift
reversedNames = names.sorted(by: { (s1: String, s2: String) -> Bool in return s1 > s2 } )
```

最適化されましたが、`sorted(by:)`メソッドの呼び出し方自体はそのままです。
`sorted(by:)`メソッドはその引数全体を括弧`()`でラップしていますが、その中身は「インライン化されたクロージャー」です。

## 状況から型を推論する
*Inferring Type From Context*

`names`配列をアルファベット降順に並べ替えるために、`sorted(by:)`メソッドの引数に「並べ替えクロージャーの関数」を渡しました。
この`sorted(by:)`メソッドは「文字列の配列」から呼び出されています。
したがって、メソッドの引数は必然的に`(String, String) -> Bool`型の関数でなければなりません。
Swiftは、こうしたコンテキストから「クロージャーのパラメータと返り値」の型を推論できます。
これは、クロージャーを定義する際に`(String, String)`および`Bool`の記述が不要であることを意味します。
さらに、「パラメータと返り値の型」の記述がなければ、パラメータ名を囲む括弧`()`と矢印`->`も省略できます。

```swift
reversedNames = names.sorted(by: { s1, s2 in return s1 > s2 } )
```

関数やメソッドに「インラインなクロージャー」を渡すときは常に、「パラメータと返り値」の型を推論できます。
つまり、関数やメソッドの引数になるクロージャーは、省略形式で簡潔に記述できます。

必要に応じて型を明示すると「コードの意図」を明確にできます。
しかしながら、`sorted(by:)`メソッドの目的は「並べ替える」ことなので、クロージャーの意図はハッキリしています。
実際に、クロージャーは文字列の並び替えるので、読み手も「文字列を操作するだろう」とすぐに推測できます。

## 暗黙的に値を返す単式クロージャー
*Implicit Returns from Single-Expression Closures*

クロージャーのボディにあるコードが1行だけなら、`return`キーワードも省略できます。
並べ替えクロージャーのボディは、`in`キーワード以降の部分です。
`return`がないクロージャーは、暗黙的に「コードの結果」を返します。

```swift
reversedNames = names.sorted(by: { s1, s2 in s1 > s2 } )
```

文字列の配列から呼び出す`sorted(by:)`メソッドの引数は、`(String, String) -> Bool`型の関数です。
したがって、クロージャーが「`Bool`型の値を返す」ことは明白です。
さらに、クロージャー式のボディで比較演算子`>`が使われていることからも、「`Bool`値を返す」ことは明白です。
これらの理由により、`return`キーワードを省略しても「意図の明確さ」に影響はありません。

## 引数名の省略記法
*Shorthand Argument Names*

Swiftはインラインなクロージャーの引数に対して、自動的に「短縮した名前」を付けてくれます。
この「ドル記号`$`と番号からなる短縮名（`$0`, `$1`, `$2`など）」を使って、クロージャーの引数を参照できます。

クロージャーのボディで「引数の短縮名」を使用する場合、クロージャーの定義から引数リストを省略できます。
短縮名の個数と型は、「クロージャーが渡される関数」に期待される型に基づいて推論されます。
クロージャーの定義にボディしかない場合は、`in`キーワードも省略できます。

```swift
reversedNames = names.sorted(by: { $0 > $1 } )
```

並び替えクロージャーに「短縮した引数名」を使用して、`in`キーワードを省略しました。
`$0`は、クロージャーの「最初の引数`s1`」を指しています。
`$1`は、クロージャーの「次の引数`s2`」を指しています。
自動的な「引数の短縮名」に使用される番号は常に、`0`から開始されます。
`sorted(by:)`関数が文字列を引数とするクロージャを期待するので、`$0`と`$1`は両方とも`String`型として推論されます。

## 演算子メソッド 
*Operator Methods*

クロージャーは、さらに短く記述できます。
Swiftの`String`型は大なり演算子`>`を「文字列を2つ受け取って、真偽値を返す」メソッドとして実装しています。
つまり、この大なり演算子の`>`メソッドは`(String, String) -> Bool`型です。
これは、`sorted(by:)`メソッドの引数要件である関数型と完全に一致します。
したがって、大なり演算子`>`を渡すだけで、Swiftは「文字列を2つ受け取って、真偽値を返す」ことを推論してくれます。
ここでは「引数の短縮名」だけでなく、波括弧`{}`も省略しています。

```swift
reversedNames = names.sorted(by: >)
```

詳細については、[演算子メソッド](https://docs.swift.org/swift-book/LanguageGuide/AdvancedOperators.html#ID42)を参照してください。

# 末尾クロージャー 
*Trailing Closures*

関数に渡すいくつかの引数のうち、最後が「長いクロージャー式」だった場合は、それを**末尾クロージャー**として記述できます。
末尾クロージャーは、関数呼び出しの括弧`()`の後に記述するものですが、その関数の引数として渡されます。
末尾クロージャー構文では、関数呼び出しの際に「クロージャーの引数ラベル」を記述しません。
なお、末尾クロージャーはいくつも含めることができます。
次の例では、クロージャーを受け取る関数を定義して、末尾クロージャー構文で呼び出します。
`someFunctionThatTakesAClosure(closure:)`関数は、唯一の引数としてクロージャーを受け取ります。
この関数を通常の方法で呼び出す場合、引数ラベルの直後にある波括弧`{}`の内側にコードを記述します。
末尾クロージャー構文で呼び出すと、引数ラベルは省略されて波括弧`{}`が関数から分離したように見えます。

```swift
func someFunctionThatTakesAClosure(closure: () -> Void) {
    // function body goes here
}

// Here's how you call this function without using a trailing closure:

someFunctionThatTakesAClosure(closure: {
    // closure's body goes here
})

// Here's how you call this function with a trailing closure instead:

someFunctionThatTakesAClosure() {
    // trailing closure's body goes here
}
```

[以前の`sorted(by:)`メソッド](https://docs.swift.org/swift-book/LanguageGuide/Closures.html#ID97)は、引数として「文字列をどのように並べ替えるか」をクロージャーとして受け取りました（`reversedNames = names.sorted(by: { $0 > $1 } )`）。
これを括弧`()`の外側に移動して、末尾クロージャーとして書くことができます。

```swift
reversedNames = names.sorted() { $0 > $1 }
```

関数またはメソッドにおける「唯一の引数」として提供されるクロージャー式を末尾クロージャー構文にした場合は、関数呼び出し後の括弧`()`も省略できます。

```swift
reversedNames = names.sorted { $0 > $1 }
```

末尾クロージャーは、クロージャーの記述が複数行に及ぶ場合に最も役立ちます。
例えば、`Array`型の`map(_:)`メソッドは唯一の引数として、クロージャー式を受け取ります。
`map(_:)`メソッドに渡したクロージャーは、配列の各アイテムに適用されます。
クロージャーは配列の各アイテムを反復するたびに呼び出され、そのアイテムに対してマップされた（同じ型とは限らない）代替値を返します。
マッピング内容や「返り値の型」は、`map(_:)`メソッドに渡すクロージャーとして指定します。

指定したクロージャーを配列の各アイテムに適用（マッピング）した後、`map(_:)`メソッドは、代替値を「元の配列の対応する値」と同じ順番で並べた新しい配列を返します。

以降の例では、「整数の配列」を「文字列の配列」に変換するために、`map(_:)`メソッドを末尾クロージャー構文で呼び出します。
まず、整数の「数値と文字」を対応づけた定数の`digitNames`辞書を定義します。
元になる整数の配列は`[16, 58, 510]`です。
この場合のマッピング後は、新しい文字列の配列`["OneSix", "FiveEight", "FiveOneZero"]`が作成されることを期待します。

```swift
let digitNames = [
    0: "Zero", 1: "One", 2: "Two",   3: "Three", 4: "Four",
    5: "Five", 6: "Six", 7: "Seven", 8: "Eight", 9: "Nine"
]
let numbers = [16, 58, 510]
```

`digitNames`辞書の要素は、`0`から`9`までの数値がそれぞれ、英語表記とペアになっています。
次に、`numbers`配列の`map(_:)`メソッドを呼び出して、「マッピングするコード」を末尾クロージャー構文で渡します。

```swift
let strings = numbers.map { (number) -> String in
    var number = number
    var output = ""
    repeat {
        output = digitNames[number % 10]! + output
        number /= 10
    } while number > 0
    return output
}
// strings is inferred to be of type [String]
// its value is ["OneSix", "FiveEight", "FiveOneZero"]
```

`map(_:)`メソッドは、配列の各アイテムを示す引数`number`に対して、一度ずつクロージャー式を実行します。
マッピングされる配列から`Int`型であると推論できるため、この`number`の型を明示する必要はありません。

通常、関数とクロージャーが受け取るパラメータは定数です。
そのため、このクロージャー・ボディでは、同じ名前の変数`number`を新たに定義し、引数`number`で初期化しています。
したがって、クロージャーが受け取った値を変数`number`として扱うことができます。
さらに、クロージャーは「`String`型の値を返す」と宣言しています。
これはマッピング結果として返される配列アイテムの型です。
空文字列の変数`output`として定義しておきます。

変数`output`は、クロージャーが呼び出されるたびに作成されます。
そして、`repeat-while`ループを使って、整数を右から一桁ずつ、文字に変換して変数`output`に割り当てます。
モジュロ演算子`％`を使用して、変数`number`に割り当てられた整数は「右側の桁が`0`から`9`のどれか」を割り出します。
こうして算出した値をキーにして、`digitNames`辞書から対応する文字列を見つけて、変数`output`に保持します。
その後、整数を`10`で割ることによって、変換対象となる桁を左に移動します。

この「桁を移動した後の整数」を示す`number`がゼロより大きい間、ループを繰り返します。
このクロージャーを「配列の各アイテム」にマッピングすることにより、ゼロ以上の整数を文字列で表現した配列を作成できます。

> **NOTE**\
> `digitNames`辞書に添字アクセスする際、感嘆符`!`を使用しています。
> これは、辞書に指定したキーが存在しない場合は、アクセスが失敗して「オプショナルな値」を返すことを示しています。
> 上記の例にある`number % 10`（正の整数を`10`で割った余り）は常に「`0`から`9`のいずれかになる」ので、`digitNames`辞書の有効な添え字であることが保証されます。
> したがって、オプショナルな返り値に感嘆符`!`を使用して、強制的にアンラップできます。

クロージャーで実行したタスクは、以下のとおりです。
まず、`number ％ 10`で計算したキーを基に、`digitNames`辞書から取得した文字列を変数`output`に保持します。
`number ％ 10`は「整数を10で割った余り」です。
つまり、整数が`16`なら余りは`6`になり、`58`なら`8`になり、`510`なら`0`になります。

次に、変数`number`を「`10`で除算した値」で更新します。
整数を割り算して「余った数」は切り捨てられるので、`16`は`1`になり、`58`は`5`、`510`は`51`になります。
これは変換対象の桁を「左に移動する」ことを意味します。

このプロセスは、変数`number`が`0`になるまで繰り返されます。
繰り返しが終わると、クロージャーは変数`output`を返して「`map(_:)`メソッドが返す配列」に追加します。

上記の例では末尾クロージャー構文によって、`map(_:)`メソッドの直後に「クロージャーの機能」が完全にカプセル化されています。
そのため、クロージャーは`map(_:)`メソッド呼び出しの括弧`()`で囲まれていません。

関数がクロージャーをいくつも受け取る場合、最初の末尾クロージャーは引数ラベルを省略しますが、残りの末尾クロージャーにはラベルを付けます。
次の`loadPicture(from:completion:onFailure)`関数は、サーバーから写真ギャラリーの画像を読み込みます。

```swift
func loadPicture(from server: Server, completion: (Picture) -> Void, onFailure: () -> Void) {
    if let picture = download("photo.jpg", from: server) {
        completion(picture)
    } else {
        onFailure()
    }
}
```

この`loadPicture(from:completion:onFailure)`関数が受け取る3つの引数のうち、最後の2つのはクロージャーです。
1つ目の`completion`クロージャーは、サーバーからの画像ダウンロードが成功した場合に実行される完了ハンドラです。
2つ目の`onFailure`クロージャーは、ダウンロードが失敗した場合に実行されるエラーハンドラです。
画像をロードするために`loadPicture(from:completion:onFailure)`関数を呼び出す際には、最初のクロージャーでは「ダウンロードした画像」をビューに設定します。
最後のクロージャーでは「ダウンロードが失敗した」ことをユーザに報告します。

```swift
loadPicture(from: someServer) { picture in
    someView.currentPicture = picture
} onFailure: {
    print("Couldn't download the next picture.")
}
```

この`loadPicture(from:completion:onFailure:)`関数は、ダウンロード処理がバックグラウンドに割り当てられると、それが終了したときに2つのハンドラのいずれかを実行します。
このように記述することによって、「ネットワーク障害が発生した場合のコード」を「ダウンロードに成功した後にユーザー・インターフェースを更新するコード」からすっきりと分離できます。
それぞれの状況に対処するコードが、1つのクロージャに混在してしまうことを回避できます。

> **NOTE**\
> 特に、複数のハンドラをネストする必要がある場合、完了ハンドラは読みにくくなる可能性があります。
> 別の手法としては、[並行性](https://docs.swift.org/swift-book/LanguageGuide/Concurrency.html)で説明されているような非同期コードを用いることです。

# 値をキャプチャーする 
*Capturing Values*

クロージャーは、周囲のコンテキストで定義されている定数および変数を**キャプチャー（捕獲）**できます。
キャプチャーされた定数および変数は、それを定義した元のスコープが存在しなくなった後でも、クロージャーのボディで値を参照したり変更したりできます。

「値をキャプチャーできるクロージャー」の最も単純な形式は、ネスト関数です。
ネスト関数とは、「別の関数」の内側に記述された関数です。
ネスト関数は、その「外部関数が受け取る引数」や「外部関数に定義された定数および変数」をキャプチャーできます。

以降の例は、大きな関数の内側にネスト関数を定義します。
makeIncrementer(forIncrement:)関数はそのボディに、ネスト関数としてincrementer()関数を含みます。
incrementer()関数は、周囲のコンテキストから変数runningTotalと引数amountをキャプチャーしています。
なお、incrementer()関数は、runningTotalをamountの値だけ増分して返すクロージャーです。
つまり、makeIncrementer(forIncrement:)関数が呼び出されると、incrementer()クロージャーの実行結果を返すことになります。

```swift
func makeIncrementer(forIncrement amount: Int) -> () -> Int {
    var runningTotal = 0
    func incrementer() -> Int {
        runningTotal += amount
        return runningTotal
    }
    return incrementer
}
```

外側のmakeIncrementer(forIncrementer)関数の返り値は、() -> Int型です。
つまり、「パラメータはないが整数を返す関数」を示しています。
関数が「別の関数」を返す方法については、[返り値型としての関数](https://docs.swift.org/swift-book/LanguageGuide/Functions.html#ID177)で説明しています。

外側のmakeIncrementer(forIncrement:)関数では、Int型の変数runningTotalを既定値0として定義しています。
この変数runningTotalには、ネストしたincrementer()関数でamountの値が加算されます。

makeIncrementer(forIncrement:)関数が受け取る引数は、ラベルがforIncrementでパラメータ名はamountです。
関数が呼び出される際に渡されるamountの値によって、返り値のincrementer()関数が「runningTotalをいくつ増分するか」が決定します。
増分を実行するincrementer()関数の定義は、makeIncrementer(forIncrement:)関数にネストされています。
このネスト関数は、変数runningTotalにamountを加算して返すだけです。

ネストしたincrementer()関数だけをみると、どこか異様に見えます。

```swift
func incrementer() -> Int {
    runningTotal += amount
    return runningTotal
}
```

このincrementer()関数は、そのボディでどこにも定義されていないrunningTotalとamountを参照しています。
これは、外部にある変数runningTotalと引数amountへの参照をキャプチャーすることによって、ボディ内で使用可能にしています。
値をキャプチャーしているので、外側の関数呼び出しが終了しても、runningTotalとamountへの参照は消えません。
そのおかげで、返り値のincrementer()関数が再び呼び出されても、runningTotalを使い続けることができます。

> **NOTE**\
> 以下に該当する場合、Swiftは「値のコピー」をキャプチャーして、動作を最適化します。

値がクロージャーによって変更されない場合
クロージャーが作成された後に、値が変更されない場合

また、Swiftは、不要になった変数の破棄に関連するメモリ管理を完全に処理します。

次の例は、makeIncrementer(forIncrement:)関数を呼び出して、10を増分するクロージャーを定数に割り当てます。

```swift
let incrementByTen = makeIncrementer(forIncrement: 10)
```

makeIncrementer(forIncrement:)関数を呼び出して10を渡すと、ネスト関数はrunningTotalを10だけ増分するように設定されます。
そして、定数incrementByTenに「10だけ増分するincrementer()関数」が割り当てられます。

次の例は、incrementByTen()関数を呼び出して、runningTotalを10ずつ増分します。

```swift
incrementByTen()
// returns a value of 10
incrementByTen()
// returns a value of 20
incrementByTen()
// returns a value of 30
```

incrementer()関数を新たに作成すると、変数runningTotalへの異なる参照が新たにキャプチャーされます。

次の例は、7ずつ増分するincrementer()関数を新たに作成します。

```swift
let incrementBySeven = makeIncrementer(forIncrement: 7)
incrementBySeven()
// returns a value of 7
```

定数incrementBySevenに括弧()をつけて呼び出すと、7ずつ増分されます。

次の例は、以前の定数incrementByTenに割り当てられた「10だけ増分するincrementer()関数」を再度、呼び出します。

```swift
incrementByTen()
// returns a value of 40
```

変数runningTotalは30から引き続き、10を増分します。
incrementBySevenがキャプチャーした変数runningTotalの影響はありません。

> **NOTE**\
> 「プロパティにクロージャーが割り当てられたクラス」のインスタンスをクロージャーがキャプチャーした場合、クロージャーとインスタンスの間に強い参照サイクル（循環）が発生します。
> Swiftはキャプチャーリストを使用して、これらの強い参照サイクルを中断します。
> 詳細は、[クロージャーの強い参照サイクル](https://docs.swift.org/swift-book/LanguageGuide/AutomaticReferenceCounting.html#ID56)を参照してください。

# クロージャーは参照型データである 
*Closures Are Reference Types*

以前のincrementBySevenとincrementByTenは定数であるにもかかわらず、呼び出すたびに値が増分して変化しました。
これは定数に割り当てたクロージャーは、参照型データだからです。

関数やクロージャーが割り当てられた定数および変数は常に、参照型データになります。
つまり、以前の例では、定数incrementByTenに「どのクロージャーを参照するか」を割り当てたことを意味します。
参照型データは、「クロージャー」のコピーを割り当てません。

したがって、別々の定数に「同じクロージャー」を割り当てた場合、それらの定数は「同じクロージャーを参照する」ことを意味します。

次の例は、「10ずつ増分するクロージャーへの参照」を示す以前のincrementByTenを「別の定数」にも割り当てます。

```swift
let alsoIncrementByTen = incrementByTen
alsoIncrementByTen()
// returns a value of 50

incrementByTen()
// returns a value of 60
```

定数alsoIncrementByTenが呼び出されると、incrementByTenと「同じ参照先」のクロージャーが実行されます。
そのため、どちらの定数を呼び出しても、クロージャーがキャプチャーした「同じ変数runningTotal」を10ずつ増分して返します。

# クロージャー式のエスケープ
Escaping Closures

引数として関数に渡したクロージャーを、その関数の呼び出しが終わった後も使用できるようにすることを「クロージャーをエスケープする」といいます。
エスケープしたクロージャーは、関数の呼び出しから戻った後で使用できます。
関数からクロージャーをエスケープするには、クロージャーを受け取る関数を宣言する際、引数の型に@escapingを記述します。

「関数の外側で定義された変数」にクロージャーを割り当てると、エスケープできます。
例えば、非同期的な処理を行うための完了ハンドラとしてクロージャーを受け取る関数があるとします。
操作を開始した時点で関数呼び出しは終わりますが、クロージャーは「操作が完了した後」に呼び出されます。
したがって、完了ハンドラを後から呼び出すには、クロージャーをエスケープしておく必要があります。

次の例は、「引数として受け取ったクロージャー」を外部の変数にエスケープする関数を定義します。

```swift
var completionHandlers: [() -> Void] = []
func someFunctionWithEscapingClosure(completionHandler: @escaping () -> Void) {
    completionHandlers.append(completionHandler)
}
```

最初に、「完了ハンドラのリスト」を示す変数として、completionHandlers配列を作成します。

次に、クロージャーを引数として受け取るsomeFunctionWithEscapingClosure(_:)関数を定義します。
そして、この関数が受け取ったクロージャーを外部の「完了ハンドラのリスト」に追加します。受け取ったクロージャーは実行されません。
この関数の宣言において、パラメータを@escapingでマークしなかった場合、コンパイル時にエラーが発生します。

エスケープしたクロージャーのボディにおいて、selfがクラスのインスタンスを参照する場合、注意すべきことがあります。
エスケープしたクロージャーでキャプチャーしたselfがクラスだった場合、強い参照サイクルが作成されてしまうことです。
参照サイクルについての情報は、[参照の自動カウント](https://docs.swift.org/swift-book/LanguageGuide/AutomaticReferenceCounting.html)で解説されています。

通常、クロージャーの本体では、変数を暗黙的にキャプチャーして使用できます。
ただし、selfがクラスのインスタンスを参照する場合は、明示的にキャプチャーする必要があります。
明示的にselfをキャプチャーするには、selfを記述するか、あるいは、クロージャーのキャプチャー・リストにselfを含めます。
selfを明示的に記述することで、意図が明確になり、参照サイクルがないことを確認できます。

次の例は、エスケープしたクロージャーのボディで、selfを記述して明示的に変数をキャプチャーします。

```swift
func someFunctionWithNonescapingClosure(closure: () -> Void) {
    closure()
}

class SomeClass {
    var x = 10
    func doSomething() {
        someFunctionWithEscapingClosure { self.x = 100 }
        someFunctionWithNonescapingClosure { x = 200 }
    }
}

let instance = SomeClass()
instance.doSomething()
print(instance.x)
// Prints "200"

completionHandlers.first?()
print(instance.x)
// Prints "100"
```

まず、受け取ったクロージャーをエスケープしないsomeFunctionWithNonescapingClosure(_:)関数を定義します。
このクロージャーはエスケープされないので、暗黙的にselfを参照できます。
なお、この関数は受け取ったクロージャーを実行するだけです。

次に、クラスを定義します。このクラスには既定値が10の変数xがあります。
さらに、doSomething()関数で、2つの「クロージャーを受け取る関数」を呼び出します。
一方は以前の「受け取ったクロージャーをエスケープする関数」ですが、もう一方は、先ほどの「受け取ったクロージャーをエスケープしない関数」です。

doSomething()関数で呼ばれる2つの関数に渡されるクロージャーでは、いずれもselfはクラスのインスタンスを参照します。
したがって、エスケープしたクロージャーから変数xを参照するときは、selfを明示する必要があります。
ここでは、インスタンス変数xに100を割り当てます。
対照的に、「受け取ったクロージャーをエスケープいない関数」に渡されたクロージャーはエスケープされないので、暗黙的にselfを参照できます。
ここではインスタンス変数xに200を割り当てます。

doSomething()関数を呼び出すと、インスタンスの変数xに200が割り当てられます。
同時に、「完了ハンドラのリスト」にself.x = 100（インスタンス変数xに100を代入する）というクロージャーが追加されます。
この時点で、doSomething()関数の実行は終了です。

「完了ハンドラのリスト」に追加されたクロージャーを呼び出すと、変数xの値は100に更新されます。
「完了ハンドラのリスト」に追加されたクロージャーは、クラスのインスタンスからエスケープされています。
そのため、doSomething()関数の実行が終了した後であっても、いつでもリストに追加されたクロージャーを使用できます。

クロージャーのキャプチャーリストにselfを含めることでも、キャプチャーを明示できます。

次の例は、selfをクロージャーのキャプチャーリストに追加します。

```swift
class SomeOtherClass {
    var x = 10
    func doSomething() {
        someFunctionWithEscapingClosure { [self] in x = 100 }
        someFunctionWithNonescapingClosure { x = 200 }
    }
}
```

このクラスは、以前に定義したクラスとほとんど同じです。
ただし、doSomething()関数の「クロージャーをエスケープする関数」で、キャプチャーリストにselfを含めています。
そのため、変数xを暗黙的に参照できます。

selfが構造体や列挙型のインスタンスを参照する場合は常に、selfを暗黙的に参照できます。
しかしながら、selfが構造体や列挙型のインスタンスであっても、エスケープしたクロージャーは「自己改変できる参照」をキャプチャーできません。
[構造体および列挙型は値型データである](https://docs.swift.org/swift-book/LanguageGuide/ClassesAndStructures.html#ID88)で説明されているように、「自己改変できる構造体および列挙型」の参照を共有することは認められていません。

次の例は、自己可変なメソッドを持つ構造体を定義します。

以前のクラスと同様に、変数xと「クロージャーを受け取る関数」を呼び出すdoSomething()メソッドがあります。

```swift
struct SomeStruct {
    var x = 10
    mutating func doSomething() {
        someFunctionWithNonescapingClosure { x = 200 }  // Ok
        someFunctionWithEscapingClosure { x = 100 }     // Error
    }
}
```

この例において、doSomething()関数はmutatingで修飾されており、自身のインスタンス内容を改変できることを示しています。

「受け取ったクロージャーをエスケープしない関数」では、暗黙的にselfを参照して変数xの値を更新できます。
対照的に、エスケープしたクロージャーからは「自己改変できる構造体への参照」をキャプチャーできないので、変数xを参照するとエラーを引き起こします。
そのため、この「受け取ったクロージャーをエスケープする関数」の呼び出しは無効です。

# 自動クロージャー 
*Autoclosures*

自動クロージャーは「引数として関数に渡される式」をラップして、自動的に作成されるクロージャーです。
自動クロージャーに引数はなく、呼び出されると「ラップされた式」を実行した結果を返します。
これにより、クロージャーであること明示せずに、通常の式として記述できます。
さらに、関数のパラメータを囲む括弧()も省略できます。

自動クロージャーを使用した関数を呼び出すことは一般的ですが、実装することはほとんどありません。

例えば、assert(condition:message:file:line:)関数は、自動クロージャーとしてconditionとmessageを受け取ります。
このうち、conditionはデバッグ向けビルドでのみ、評価されます。
一方のmessageは、conditionがfalseだった場合のみ、評価されます。

`func assert(_ condition: @autoclosure () -> Bool, _ message: @autoclosure () -> String)`

自動クロージャーは、呼び出されるまでクロージャーが実行されないため、評価を遅延できます。
評価を遅延することは、コードに「副作用がある場合」や「計算コストが掛かる場合」に有用です。

以降の例では、「列に並んでいるお客」を一人ずつもてなす様子をモデル化します。

```swift
var customersInLine = ["Chris", "Alex", "Ewa", "Barry", "Daniella"]
print(customersInLine.count)
// Prints "5"

let customerProvider = { customersInLine.remove(at: 0) }
print(customersInLine.count)
// Prints "5"

print("Now serving \(customerProvider())!")
// Prints "Now serving Chris!"
print(customersInLine.count)
// Prints "4"
```

「5人のお客が並んでいる列」をcustomersInLine配列として定義します。

次に、定数customerProviderに「お客を1人ずつ、列から削除するクロージャー」を割り当てます。
一人ずつもてなすには「先頭のお客」から順に列から抜けてもらうので、クロージャーでは「配列の先頭要素を削除」します。
ただし、クロージャーが実際に呼び出されるまで、配列要素は削除されません。
つまり、定数にクロージャーが割り当てられても、クロージャー内のコードが評価されることはありません。
したがって、配列要素は削除されず、「列の人数」に変化はありません。

なお、定数customerProviderに割り当てられるのは、「配列から削除された顧客名」の文字列ではありません。
() -> String型（何も受け取らずに文字列を返す）関数が割り当てられます。
この定数名に括弧()をつけて呼び出したときに初めて、「列に並んでいるお客」が一人ずつ減ります。

`customerProvider()`

この時点で、列に並んでいるのは"Alex", "Ewa", "Barry", "Daniella"の4人です。

クロージャーを引数として関数に渡しても、同じようにコードの評価を遅延できます。

次の例は、クロージャーを受け取る関数を定義します。

```swift
// customersInLine is ["Alex", "Ewa", "Barry", "Daniella"]
func serve(customer customerProvider: () -> String) {
    print("Now serving \(customerProvider())!")
}
serve(customer: { customersInLine.remove(at: 0) } )
// Prints "Now serving Alex!"
```

このserve(customer:)関数は、呼び出される際にクロージャーを明示的に受け取って、列から削除したお客を出力します。
serve(customer:)関数が暗黙的にクロージャーを受け取るには、パラメータ型の宣言に@autoclosure属性をマークします。

```swift
// customersInLine is ["Ewa", "Barry", "Daniella"]
func serve(customer customerProvider: @autoclosure () -> String) {
    print("Now serving \(customerProvider())!")
}
serve(customer: customersInLine.remove(at: 0))
// Prints "Now serving Ewa!"
```

自動クロージャーを引数にした関数を呼び出す際、引数として渡す「配列のremove(at:)メソッド」は、「削除したお客」の文字列を返します。
自動クロージャーは、クロージャーを囲む波括弧{}を省略できるので、「String型の引数」を受け取る関数のように呼び出せます。
@autoclosure属性でマークされている引数customerProviderは、serve(customer:)関数が実行される際に自動でクロージャーに変換されます。

> **NOTE**\
> 自動クロージャーを使いすぎると、コードが理解しにくくなります。コンテキストと関数名から「評価が延期される」ことを明確にすべきです。

自動クロージャーをエスケープしたい場合は、@autoclosure属性と@escaping属性を同時にマークします。
@escaping属性については、[クロージャーのエスケープ](https://docs.swift.org/swift-book/LanguageGuide/Closures.html#ID546)で説明しています。

次の例は、関数が受け取った自動クロージャーをエスケープして、コードの評価を遅延します。

なお、この時点で列に並んでいるお客は"Barry", "Daniella"の2人です。

```swift
// customersInLine is ["Barry", "Daniella"]
var customerProviders: [() -> String] = []
func collectCustomerProviders(_ customerProvider: @autoclosure @escaping () -> String) {
    customerProviders.append(customerProvider)
}
collectCustomerProviders(customersInLine.remove(at: 0))
collectCustomerProviders(customersInLine.remove(at: 0))

print("Collected \(customerProviders.count) closures.")
// Prints "Collected 2 closures."
for customerProvider in customerProviders {
    print("Now serving \(customerProvider())!")
}
// Prints "Now serving Barry!"
// Prints "Now serving Daniella!"
```

まず、クロージャーのリストを割り当てる配列を定義しておきます。

`var customerProviders: [() -> String] = []`

次に、クロージャーを受け取るcollectCustomerProviders(_:)関数を定義します。
この関数は受け取ったクロージャーを外部の定義した配列に追加するだけです。
したがって、collectCustomerProviders(_:)関数を呼び出しても、受け取ったクロージャーは実行されません。
「スコープ外に定義された配列」にクロージャーが追加されるだけです。
ここで、関数の実行が終わった後でも「配列に追加されたクロージャー」を実行できるようにするため、クロージャーをエスケープします。
さらに、自動クロージャーにしておけば、関数呼び出しの際に引数の波括弧{}を省略できます。

`func collectCustomerProviders(_ customerProvider: @autoclosure @escaping () -> String) { ... }`

そして、collectCustomerProviders(_:)関数を2回呼び出します。
どちらの呼び出しでも、「お客を1人ずつ、列から削除するクロージャー」をリストに追加するので、「エスケープしたクロージャー」がリストに2つあることが確認できます。
なお、この関数は自動クロージャーを受け取るので、呼び出しの際に引数を囲む波括弧{}を省略しています。

`collectCustomerProviders(customersInLine.remove(at: 0))`
`collectCustomerProviders(customersInLine.remove(at: 0))`
`print("Collected \(customerProviders.count) closures.")`

最後に、「クロージャーのリスト」を反復して、追加しておいた「お客を1人ずつ、列から削除するクロージャー」を実行します。
これで、列に並んでいるお客はいなくなりました。