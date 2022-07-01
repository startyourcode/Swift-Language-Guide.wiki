# プロトコル 
**Protocols**

 「何かしらの機能や役割」を果たすメソッド、プロパティ、その他の宣言を __`要件`__ としてまとめたものを __`プロトコル`__ といいます。
 プロトコルは「宣言をまとめたもの」に過ぎないので、そこに実装はありません。
 具体的な実装は、そのプロトコルを __`採用`__ したクラス、構造体、列挙型において提供します。
 また、データ型が「採用したプロトコルの要件」を満たすとき、 __`型はプロトコルに準拠している`__ といいます。
 
 プロトコルは、要件を宣言するだけではありません。
 プロトコルを拡張すれば「要件の実装」を提供したり、「準拠した型」が利用できる機能を追加することもできます。

# プロトコルの記法
**Protocol Syntax**

 プロトコルを定義する記述は「クラス、構造体、列挙型」と非常によく似ています。
 プロトコルの定義は、`protocol`キーワードで開始します。 
 次の例は、ひとつも宣言がない「とあるプロトコル」を定義します。

```swift
protocol SomeProtocol {
    // protocol definition goes here
}
```

型にプロトコルを採用するには、型を定義する際に型名の直後にコロン`:`で区切ってから、プロトコルを指名します。
複数のプロトコルを採用したい場合は、カンマ`,`で区切って列挙します。
次の例は、「とある構造体」を定義する際に、2つのプロトコルを採用します。

```swift
struct SomeStructure: FirstProtocol, AnotherProtocol {
    // structure definition goes here
}
```

プロトコルを採用するクラスにスーパークラスがある場合は、スーパークラスの後にカンマ`,`で区切って、プロトコルを指名します。
次の例は、「とあるクラス」にスーパークラスを継承した後、2つのプロトコルを採用します。

```swift
class SomeClass: SomeSuperclass, FirstProtocol, AnotherProtocol {
    // class definition goes here
}
```

# プロパティに関する要件 
*Property Requirements*

「プロトコルの要件」として、インスタンス・プロパティおよびタイプ・プロパティを宣言するには、「プロパティの名前と型」を指定します。
プロトコルでは、そのプロパティが「格納プロパティか、計算プロパティか」は指定しません。 ただし、プロパティを「読み取り専用にするか、読み書き可能にするか」の指定は必須です。

プロトコルに「読み書き可能なプロパティ」を宣言した場合、「定数プロパティ」や「読み取り専用の計算プロパティ」ではその要件を満たすことはできません。
一方、プロトコルで「読み取り専用のプロパティ」を宣言した場合は、どんな種類のプロパティとして実装しても、その要件に準拠できます。
それだけでなく、「読み取り専用プロパティ」として宣言しておけば、実装の際に必要に応じて「読み書き可能」にもできます。

プロトコルにおける「プロパティの要件」は常に、varキーワードの変数プロパティです。
変数プロパティを読み書き可能に場合は、型宣言の後に{get set}と記述します。
読み取り専用にしたい場合は、{get}のみを記述します。
次の例は、プロパティ要件として、2つの「Int型の変数」を宣言する「とあるプロトコル」を定義します。
要件とするプロパティのうち、ひとつは読み書き可能ですが、もうひとつは読み取り専用です。

```swift
protocol SomeProtocol {
    var mustBeSettable: Int { get set }
    var doesNotNeedToBeSettable: Int { get }
}
```

「プロトコルの要件」として、タイプ・プロパティを宣言する場合は常に、staticキーワードを付けます。
これにより、プロトコルを採用したクラスで「要件のタイプ・プロパティ」が実装されるとき、classまたはstaticキーワードをつけることが要求されます。
次の例は、要件としてInt型のタイプ・プロパティを宣言する「別のプロトコル」を定義します。
このタイプ・プロパティは読み書き可能にします。

```swift
protocol AnotherProtocol {
    static var someTypeProperty: Int { get set }
}
```

次の例は、要件として「読み取り専用のインスタンス・プロパティ」を宣言して、「フルネームをつけさせる」プロトコルを定義します。

```swift
protocol FullyNamed {
    var fullName: String { get }
}
```

このプロトコルは、採用する型に「フルネーム」を示す文字列プロパティを宣言することを要求します。
ただし、プロトコル自体は「どんなデータ型が準拠できるか」を関知しません。
ここでは、採用した型の定義において、「フルネームの提供が必須である」こと要求しているだけです。
つまり、「フルネームをつけさせる」プロトコルに型を準拠させるには、読み取り専用インスタンス・プロパティとして「フルネームという名前の文字列プロパティが必須である」とだけ記載されています。
次の例では、「個人」をモデル化する構造体を定義して、「フルネームをつけさせる」プロトコルに準拠します。

```swift
struct Person: FullyNamed {
    var fullName: String
}
let john = Person(fullName: "John Appleseed")
// john.fullName is "John Appleseed"
```

構造体を宣言する行で、プロトコルを採用しています。
これは、「フルネーム」がある「個人」をモデル化した構造体であることを示しています。

「個人」のインスタンスには、「フルネーム」を示す文字列の変数プロパティがあります。
例えば、「ジョン」の「フルネーム」は"John Appleseed"です。
したがって、「フルネームをつけさせる」プロトコルの要件を満たしているので、「個人」型はプロトコルに準拠しています。
型が「採用したプロトコル」の要件を満たしていない場合、Swiftはコードをコンパイルできずにエラーを引き起こします。

以下は、より複雑なクラスの場合です。
次の例は、「宇宙船」をモデル化するクラスに、「フルネームをつけさせる」プロトコルを採用します。
この「宇宙船」クラスには、「名称」示す文字列プロパティと「接頭名」を示すオプショナルな文字列プロパティがあります。

```swift
class Starship: FullyNamed {
    var prefix: String?
    var name: String
    init(name: String, prefix: String? = nil) {
        self.name = name
        self.prefix = prefix
    }
    var fullName: String {
        return (prefix != nil ? prefix! + " " : "") + name
    }
}
var ncc1701 = Starship(name: "Enterprise", prefix: "USS")
// ncc1701.fullName is "USS Enterprise"
```

ここではプロトコルに準拠するために、読み取り専用の計算プロパティとして「フルネーム」を実装します。
この計算プロパティでは、「接頭名」がnilでなければ、アンラップした「接頭名」を「名前」と連結して「フルネーム」を作成します。
「接頭名」がnilだった場合は、空文字""と連結した「名称」をそのまま返します。
かの有名な宇宙船「ncc1701」は「名称」が"Enterprise"で、「接頭名」は"USS"です。
したがって、その「フルネーム」は"USS Enterprise"となります。

# メソッドに関する要件
*Method Requirements*

プロトコル要件として宣言したインスタンス・メソッドとタイプ・メソッドを、準拠する型で実装させることができます。 これらをプロトコルに記述する方法は、通常のメソッドとまったく同じです。 ただし、プロトコル宣言では「メソッドの実装」を提供しないので、ボディ{}はありません。
メソッドが可変長パラメータを受け取る場合に関しても、通常のメソッドと同じルールに従います。 ただし、プロトコル定義においては、メソッドのパラメータに既定値を設定することはできません。
プロトコル要件としてタイプ・メソッドを宣言する際は必ず、staticキーワードで修飾します。 これはクラスに実装されるとき、タイプ・メソッドの前にclassキーワードを要求する場合も同じです。
次の例は、要件としてタイプ・メソッドを宣言する「とあるプロトコル」を定義します。 プロトコルでは、「メソッドの実装」を提供しません。

```swift
protocol SomeProtocol {
    static func someTypeMethod()
}
```

次の例は、要件としてインスタンス・メソッドを宣言した乱数生成器」プロトコルを定義します。

```swift
protocol RandomNumberGenerator {
    func random() -> Double
}
```

このプロトコルに採用した型は、小数点数を返すrandom()メソッドの実装が要求されます。
プロトコルでは指定されていませんが、この返り値は「0.0以上かつ1.0未満の乱数」を想定しています。

「乱数生成器」プロトコルは、「乱数をどのように生成するか」について一切関知していません。
ただ、インスタンスのメソッドに「小数点数を返す」ことを要求しているだけです。

次の例は、「乱数生成器」プロトコルを採用し、それに準拠するクラスを定義します。
このクラスは、「線形合同法」と呼ばれるアルゴリズムを用いて擬似的に乱数生成器をモデル化します。
「乱数生成器」のインスタンスを作成して、random()メソッドを呼び出すと、擬似的な乱数を得ることができます。
なお、truncatingRemainder(dividingBy:)メソッドは、小数点数を「指定した値で切り捨て除算」したときの余りを返します。
「切り捨て除算」は、小数点部分を省いて整数部分だけ返すことです。
例えば、8.625に対する0.75の「切り捨て剰余」は0.375です。
通常、8.625を0.75で割り算すると、商は11.5です。
このとき、切り捨てて除算を行うと、小数点部分が切り捨てられた整数の「商11」と「余り0.375」が得られます。

`8.625.truncatingRemainder(dividingBy: 0.75) // return 0.375`

```swift
class LinearCongruentialGenerator: RandomNumberGenerator {
    var lastRandom = 42.0
    let m = 139968.0
    let a = 3877.0
    let c = 29573.0
    func random() -> Double {
        lastRandom = ((lastRandom * a + c)
            .truncatingRemainder(dividingBy:m))
        return lastRandom / m
    }
}
let generator = LinearCongruentialGenerator()
print("Here's a random number: \(generator.random())")
// Prints "Here's a random number: 0.3746499199817101"
print("And another one: \(generator.random())")
// Prints "And another one: 0.729023776863283"
```

# 自己可変メソッドに関する要件
*Mutating Method Requirements*

メソッドから、その「呼び出し元となったインスタンス」を変更したい場合があります。
値型データのインスタンス・メソッドでこれを行うには、メソッドをmutatingキーワードで修飾します。
mutatingキーワードは、メソッドが属するインスタンスとそのプロパティを変更できることを意味します。
詳細は、[インスタンス・メソッドから値型データを扱う](https://docs.swift.org/swift-book/LanguageGuide/Methods.html#ID239)で説明しています。

プロトコルのメソッド要件から、そのプロトコルを採用した型のインスタンスを変更したい場合、プロトコルのメソッド宣言をmutatingキーワードで修飾します。
これにより、そのプロトコルを準拠した構造体および列挙型は、そのメソッド要件を満たすことができます。

> **NOTE**\
>　要件メソッドがmutatingで修飾されているプロトコルをクラスで採用した場合、そのメソッドの実装にmutatingキーワードは不要です。
> mutatingキーワードが使用されるのは、構造体と列挙型だけです。

次の例は、要件としてtoggle()メソッドを宣言した「トグル操作できる」プロトコルを定義します。
このメソッドは「準拠する型の状態を切り替えたり反転する」ために、型のプロパティを変更します。

「トグル操作できる」プロトコルに定義するtoggle()メソッドは、mutatingキーワードで修飾します。
したがって、メソッドを呼び出すと、準拠したインスタンスの状態を変更することができます。

```swift
protocol Togglable {
    mutating func toggle()
}
```

構造体または列挙体に「トグル操作できる」プロトコルを採用した場合、mutatingで修飾したtoggle()メソッドを実装するとプロトコルに準拠できます。
次の例は、「スイッチ操作」をモデル化する列挙型を定義して、これに「トグル操作できる」プロトコルを採用します。
「スイッチ操作」型は、スイッチの状態を示す「オン」と「オフ」を列挙ケースに定義します。

「トグル操作できる」プロトコルに準拠するには、mutatingで修飾したtoggle()メソッドを実装します。
このメソッドを呼び出すことで、「自身のインスタンス」が示すonとoffを切り替えることができます。

```swift
enum OnOffSwitch: Togglable {
    case off, on
    mutating func toggle() {
        switch self {
        case .off:
            self = .on
        case .on:
            self = .off
        }
    }
}
var lightSwitch = OnOffSwitch.off
lightSwitch.toggle()
// lightSwitch is now equal to .on
```

# イニシャライザに関する要件 
*Initializer Requirements*

プロトコル要件としてイニシャライザを宣言すると、採用した型にその「初期化手段を実装すること」を要求できます。
要件としてイニシャライザを宣言する方法は、通常のイニシャライザとまったく同じです。
ただし、プロトコル要件では実装を提供しないので、イニシャライザにボディ{}はありません。
次の例は、「整数を受け取るイニシャライザ」の実装を要件とする「とあるプロトコル」を定義します。

```swift
protocol SomeProtocol {
    init(someParameter: Int)
}
```

## クラスにおけるイニシャライザ要件の実装
*Class Implementations of Protocol Initializer Requirements*

「イニシャライザを要件とするプロトコル」にクラスを準拠させる場合、実装方法を「指定イニシャライザ」と「簡易イニシャライザ」のどちらかを選択できます。
どちらの場合も、イニシャライザを実装する際にrequiredキーワードで修飾する必要があります。
次の例は、以前の「とあるプロトコル」に準拠させるため、クラスに「要件のイニシャライザ」を実装します。

```swift
class SomeClass: SomeProtocol {
    required init(someParameter: Int) {
        // initializer implementation goes here
    }
}
```

requiredキーワードは、「プロトコルに準拠したクラス」を継承したクラスにも「要件のイニシャライザ」を提供させます。
そのため、すべてのサブクラスも確実に、プロトコルに準拠させることができます。

必須イニシャライザの詳細については、[必須のイニシャライザ](https://docs.swift.org/swift-book/LanguageGuide/Initialization.html#ID231)で説明しています。

> **NOTE**\
> 最終クラスを継承したサブクラスを定義することはできません。
> したがって、finalで修飾されたクラスでは、プロトコル要件のイニシャライザを実装する際にrequiredキーワードは不要です。
> finalキーワードの詳細については、[オーバーライドを禁止する](https://docs.swift.org/swift-book/LanguageGuide/Inheritance.html#ID202)で説明しています。

次の例は、スーパークラスからオーバーライドする指定イニシャライザが「プロトコル要件のイニシャライザ」と一致する場合に、requiredとoverrideの両方で修飾して実装します。
まず、要件としてデフォルトイニシャライザを宣言する「とあるプロトコル」を宣言します。
次に、「とあるスーパークラス」を定義して、デフォルト・イニシャライザを実装します。
そして、この「とあるスーパークラス」を継承する「とあるサブクラス」を定義します。
ここに続けて、「とあるプロトコル」を採用します。
この「とあるサブクラス」は採用したプロトコルに準拠するために実装するデフォルト・イニシャライザが、オーバーライドとみなされます。
したがって、requiredキーワードとoverrideキーワードの両方で修飾して実装します。

```swift
protocol SomeProtocol {
    init()
}

class SomeSuperClass {
    init() {
        // initializer implementation goes here
    }
}

class SomeSubClass: SomeSuperClass, SomeProtocol {
    // "required" from SomeProtocol conformance; "override" from SomeSuperClass
    required override init() {
        // initializer implementation goes here
    }
}
```

## 失敗できるイニシャライザに関する要件
*Failable Initializer Requirements*

[失敗があるイニシャライザ](https://docs.swift.org/swift-book/LanguageGuide/Initialization.html#ID224)で説明するように、プロトコルは「初期化の失敗があるイニシャライザ」を要件として宣言できます。
「失敗があるイニシャライザ」の要件は「採用した型で実装するイニシャライザ」に、失敗があろうとなかろうと満たすことができます。
一方、「失敗がないイニシャライザ」の要件は、「失敗があるイニシャライザ」を暗黙的にアンラップすることによっても満たすことができます。

# プロトコルを型として扱う
*Protocols as Types*

プロトコルは、具体的な実装を提供しません。
それにもかかわらず、プロトコルを「完全なデータ型」として扱うことができます。
「データ型として使用されるプロトコル」を**実在型**と呼ぶことがあります。
これは「実際に、そのプロトコルに準拠するデータ型が何処かに存在する」と理解できることを意味します。
プロトコルは、以下のような「一般的なデータ型」が利用できる多くの場面で使用できます。

まず、「関数、メソッド、イニシャライザ」の「パラメータ」あるいは「戻り値」の型として、プロトコルを指定できます。
また、「定数、変数、プロパティ」の型として、プロトコルを指定することもできます。
さらに、「配列、辞書、その他のコンテナ」に含まれるアイテムの型として、プロトコルを指定できます。

> **NOTE**\
> Swiftのプロトコルは、データ型として扱うことができます。
> したがって、Int、String、Double型などと同様に、プロトコル名はFullyNamedやRandomNumberGeneratorのように大文字で開始します。（a.k.a アッパーキャメルケース）

次の例は、「サイコロ」をモデル化するクラスに属する「プロパティの型」として、以前の「乱数生成器」プロトコルを指定します。
この「サイコロ」を構成する「面の数」は、整数の定数プロパティとして定義します。

```swift
class Dice {
    let sides: Int
    let generator: RandomNumberGenerator
    init(sides: Int, generator: RandomNumberGenerator) {
        self.sides = sides
        self.generator = generator
    }
    func roll() -> Int {
        return Int(generator.random() * Double(sides)) + 1
    }
}
```

「生成器」プロパティは、「サイコロ」を転がして出る目を作成する役割を果たします。
この「生成器」プロパティは、「乱数生成器」型と宣言しました。
したがって、「乱数生成器」プロトコルに準拠した型のインスタンスであれば、「生成器」プロパティに割り当てることができます。
要は、プロパティに割り当てるインスタンスは、「乱数生成器」プロトコルに準拠していれば、どんな型でも問題ありません。
この「生成器」プロパティが「乱数生成器」型だからです。

これは、「サイコロ」クラスに定義された「生成器」は、「乱数生成器」プロトコルに宣言されている方法でのみ操作できることを意味します。
つまり、「プロトコル要件」に宣言されていない、「サイコロ」型で定義するメソッドやプロパティを使用することはできません。
ただし、[ダウンキャスト](https://docs.swift.org/swift-book/LanguageGuide/TypeCasting.html#ID341)で説明するように、「継承関係にあるクラス」をダウンキャストするのと同じ方法で、プロトコル型から基の型にダウンキャストできます。

「サイコロ」には、イニシャライザも定義します。
このイニシャライザが受け取るパラメータにも「乱数生成器」型があります。
つまり、新しい「サイコロ」インスタンスを初期化するときに、「プロトコルに準拠する型」の値をパラメータとして渡します。

さらに、「サイコロ」には、roll()メソッドを定義します。
このメソッドは、1から「サイコロ」の「面の数」を含む範囲の整数を返します。
具体的には、「生成器」から呼び出したrandom()メソッドが作成する0.0〜1.0の乱数に基づいて、サイコロの「出目」を作成します。
「生成器」プロパティの値は「乱数生成器」プロトコルに準拠しているので、random()メソッドを呼び出せることが保証されています。

次の例は、6面の「サイコロ」を作成して、5回連続で転がします。
ここでは、「サイコロ」を初期化する際の「生成器」パラメータとして、以前の「線形合同法アルゴリズム」のインスタンスを渡します。

```swift
var d6 = Dice(sides: 6, generator: LinearCongruentialGenerator())
for _ in 1...5 {
    print("Random dice roll is \(d6.roll())")
}
// Random dice roll is 3
// Random dice roll is 5
// Random dice roll is 4
// Random dice roll is 5
// Random dice roll is 4
```

# 役割を委任する
*Delegation*

クラスまたは構造体が果たす役割に関して、その「責任の一部」を「別の型」のインスタンスに委任することを **デリゲート**といいます。
デリゲートは、典型的なプログラムのデザインパターンです。

デリゲートパターンを実装するには、「デリゲートする責任」をカプセル化したプロトコルを定義します。
これによって、「そのプロトコルに準拠する型」がデリゲートされた機能を提供し、責任を果たすことが保証されます。

特定の操作に応答したり、外部ソースからデータを取得したりする場合にデリゲートパターンが使用されます。
その際、「どのような型が基になるか」を知る必要はありません。
次の例は、「サイコロを使うボードゲーム」で必要となる機能を宣言した2つのプロトコルを定義します。
これらのプロトコルは、以降で扱う「蛇とはしご」ゲームに使用されます。

```swift
protocol DiceGame {
    var dice: Dice { get }
    func play()
}
protocol DiceGameDelegate: AnyObject {
    func gameDidStart(_ game: DiceGame)
    func game(_ game: DiceGame, didStartNewTurnWithDiceRoll diceRoll: Int)
    func gameDidEnd(_ game: DiceGame)
}
```

最初に、サイコロを利用するあらゆるゲームで採用できる「サイコロ系のゲーム」プロトコルを定義します。
このプロトコルでは、「サイコロ」の出目を示すプロパティとゲームを開始するためのメソッドを宣言します。

次に、ゲームの状況を追跡して通知する「サイコロ系ゲームのデリゲート」プロトコルを定義します。
採用したクラスで実装する際は 強い参照サイクル を防ぐために、このデリゲートは 弱い参照 として宣言されます。
弱い参照の詳細については、[クラスインスタンス間の強い参照サイクル](https://docs.swift.org/swift-book/LanguageGuide/AutomaticReferenceCounting.html#ID51)で説明しています。
プロトコルをクラス専用にしておくと、以降で扱う「蛇とはしご」クラスで「デリゲートを弱い参照にする必要がある」ことを宣言できます。
プロトコルがAnyObjectを継承すると、クラスのみがそのプロトコルを採用できるようになります。
これは、[クラス限定のプロトコル](https://docs.swift.org/swift-book/LanguageGuide/Protocols.html#ID281)で説明します。

次の例は、[制御フロー](https://docs.swift.org/swift-book/LanguageGuide/ControlFlow.html)で扱った「蛇とはしご」ゲームをクラスとして定義し、「サイコロ系のゲーム」プロトコルを採用します。
ここでは「サイコロ系のゲーム」プロトコルに準拠するため、「サイコロの出目」を示すプロパティを「サイコロ」型として宣言するように改修します。
また、「サイコロ系ゲームのデリゲート」プロトコル型の「デリゲート」プロパティによって、ゲームの進捗を通知します。

```swift
class SnakesAndLadders: DiceGame {
    let finalSquare = 25
    let dice = Dice(sides: 6, generator: LinearCongruentialGenerator())
    var square = 0
    var board: [Int]
    init() {
        board = Array(repeating: 0, count: finalSquare + 1)
        board[03] = +08; board[06] = +11; board[09] = +09; board[10] = +02
        board[14] = -10; board[19] = -11; board[22] = -02; board[24] = -08
    }
    weak var delegate: DiceGameDelegate?
    func play() {
        square = 0
        delegate?.gameDidStart(self)
        gameLoop: while square != finalSquare {
            let diceRoll = dice.roll()
            delegate?.game(self, didStartNewTurnWithDiceRoll: diceRoll)
            switch square + diceRoll {
            case finalSquare:
                break gameLoop
            case let newSquare where newSquare > finalSquare:
                continue gameLoop
            default:
                square += diceRoll
                square += board[square]
            }
        }
        delegate?.gameDidEnd(self)
    }
}
```

「蛇とはしご」ゲームのルールについては、[breakキーワード](https://docs.swift.org/swift-book/LanguageGuide/ControlFlow.html#ID137)で説明しています。

この「蛇とはしご」クラスはプロトコルに準拠するために、読み取り専用の「サイコロ」プロパティとplay()メソッドを実装します。
「サイコロ」プロパティは初期化して以降、インスタンスが変更されることはありません。
そのため、プロトコル要件では「読み取り可能」として宣言されていますが、定数プロパティとして実装します。

さらに、この「蛇とはしご」クラスには、ゲームを準備する独自のイニシャライザを定義します。
ゲームロジックはすべて、プロトコル要件のplay()メソッドに移動します。
このメソッドでは、プロトコル要件の「サイコロ」プロパティを使用して、定数に「サイコロの出目」を設定します。

「デリゲート」プロパティは、オプショナルな「サイコロ系ゲームのデリゲート」型として定義されていることに注目してください。
これは、ゲームをプレイするにあたって、デリゲートは必須ではないためです。
「デリゲート」プロパティはオプショナル型なので、既定値は自動的にnilが設定されます。
「蛇とはしご」インスタンスの「デリゲート」プロパティには、後から適切な値を設定できます。
なお、「サイコロ系ゲームのデリゲート」プロトコルはクラス専用なので、参照サイクルを防ぐために「デリゲート」を弱い参照としておきます。

ここで、「サイコロ系ゲームのデリゲート」プロトコルに宣言した「ゲームの進行状況」を追跡する3つのメソッドに注目します。
これらはゲームロジックとしてplay()メソッドに組み込まれており、それぞれが「ゲームの開始、ターンの開始、ゲーム終了時」に呼び出されます。

「デリゲート」プロパティはオプショナルな「サイコロ系ゲームのデリゲート」型です。
そのため、play()メソッドにおいて、「デリゲート」からメソッドを呼び出す際はオプショナル・チェーンを介します。
「デリゲート」がnilの場合、メソッド呼び出しは失敗するので、エラーを引き起こすことはありません。
「デリゲート」がnilでない場合、メソッドを呼び出しは成功して、自身の「蛇とはしご」インスタンスをパラメータとして渡します。

次の例は、「サイコロ系ゲームのデリゲート」プロトコルに準拠した「ゲーム追跡」クラスを定義します。
この「ゲーム追跡」クラスは「デリゲート元のゲーム」が進行すると通知を受けて、進行状況をコンソールに出力します。

```swift
class DiceGameTracker: DiceGameDelegate {
    var numberOfTurns = 0
    func gameDidStart(_ game: DiceGame) {
        numberOfTurns = 0
        if game is SnakesAndLadders {
            print("Started a new game of Snakes and Ladders")
        }
        print("The game is using a \(game.dice.sides)-sided dice")
    }
    func game(_ game: DiceGame, didStartNewTurnWithDiceRoll diceRoll: Int) {
        numberOfTurns += 1
        print("Rolled a \(diceRoll)")
    }
    func gameDidEnd(_ game: DiceGame) {
        print("The game lasted for \(numberOfTurns) turns")
    }
}
```

「ゲーム追跡」クラスには、「サイコロ系ゲームのデリゲート」プロトコルの要件であるメソッドをすべて実装します。
これらのメソッドによって、「ゲーム追跡」クラスは「ゲームのターン数」を追跡します。
具体的には、「ターン数」プロパティはゲームの開始時にリセットされ、新しいターンが始まるたびに1だけ加算されます。
そして、ゲームが終了すると、それまでの「ターンの数」を出力します。

gameDidStart(_:)メソッドの実装では、「ゲーム」のパラメータを使用して、これからプレイするゲームの情報を出力します。
なお、このメソッドが受け取る「ゲーム」のパラメータは「サイコロ系のゲーム」型です。
そのため、gameDidStart(_:)メソッドがアクセスできるのは、「サイコロ系のゲーム」プロトコルで宣言されたメソッドとプロパティのみです。
ただし、型キャストを使用すれば、そのプロトコルを採用した型のインスタンスを照会できます。
この例では、「ゲーム」のパラメータが「蛇とはしご」型インスタンスであるかを確認してから、適切なメッセージを出力します。

さらに、gameDidStart(_:)メソッドは、受け取った「ゲーム」のパラメータから「サイコロ」プロパティを参照します。
「ゲーム」のパラメータは「サイコロ系のゲーム」プロトコルに準拠しているので、「サイコロ」プロパティの存在が保証されています。
したがって、gameDidStart(_:)メソッドは、どのゲームをプレイしていても、「サイコロ」の「面の数」を参照して出力できます。

次の例は、実際に「ゲーム追跡」型インスタンスを作成して、「蛇とはしご」ゲームを追跡する「デリゲート」に設定します。
「ゲーム」をプレイし始めると、状況がターン毎に出力されます。

```swift
let tracker = DiceGameTracker()
let game = SnakesAndLadders()
game.delegate = tracker
game.play()
// Started a new game of Snakes and Ladders
// The game is using a 6-sided dice
// Rolled a 3
// Rolled a 5
// Rolled a 4
// Rolled a 5
// The game lasted for 4 turns
```

# エクステンションを利用して、プロトコルに準拠する
*Adding Protocol Conformance with an Extension*

ソースコードにアクセスできない「既存の型」も、エクステンションで新しいプロトコルを採用し、準拠させることができます。
エクステンションは、型に新しいプロパティ、メソッド、添え字を追加します。
この仕組みを利用すれば、「既存の型」にプロトコルを採用して、要件になっている機能を実装できます。
エクステンションの詳細については、[エクステンション](https://docs.swift.org/swift-book/LanguageGuide/Extensions.html)で説明しています。

> **NOTE**\
>　型を拡張してプロトコルに準拠させると、既に作成されているインスタンスも自動的に準拠します。

次の例は、準拠した型のインスタンスに「テキスト表現できる」ことを保証するプロトコルを定義します。
テキストには「インスタンス自身の説明や現状」を表示することが考えられます。

```swift
protocol TextRepresentable {
    var textualDescription: String { get }
}
```

次の例は、以前の「サイコロ」クラスを拡張して、「テキスト表現できる」プロトコルに準拠させます。

```swift
extension Dice: TextRepresentable {
    var textualDescription: String {
        return "A \(sides)-sided dice"
    }
}
```

「サイコロ」型のエクステンションでプロトコルに準拠する方法は、元実装での場合とまったく同じです。
プロトコル名は型名の後にコロン:で区切って記述します。
また、プロトコル要件はエクステンションのボディ{}で実装します。

なお、「サイコロ」型インスタンスは「テキスト表現できる」型として扱うこともできます。
次の例は、12面からなる「サイコロ」のインスタンスを作成して、その旨をコンソールに出力します。

```swift
let d12 = Dice(sides: 12, generator: LinearCongruentialGenerator())
print(d12.textualDescription)
// Prints "A 12-sided dice"
```

次の例は、以前の「蛇とはしご」クラスを拡張して「テキスト表現できる」プロトコルに準拠させます。

```swift
extension SnakesAndLadders: TextRepresentable {
    var textualDescription: String {
        return "A game of Snakes and Ladders with \(finalSquare) squares"
    }
}
print(game.textualDescription)
// Prints "A game of Snakes and Ladders with 25 squares"
```

## 条件に基づいてプロトコルに準拠する
*Conditionally Conforming to a Protocol*

型に定義される「ジェネリックなパラメータ」がプロトコルに準拠している場合などの条件下で、「ジェネリックな型」がプロトコル要件を満たすことがあります。
「ジェネリックな型」を「何かしらの条件」に基づいてプロトコルに準拠させるには、型を拡張するときに「その制約」を列挙します。
制約は、「採用するプロトコル名」の後に記述したジェネリクスのwhere句で列挙できます。
ジェネリクスのwhere句の詳細については、[ジェネリクスのwhere句](https://docs.swift.org/swift-book/LanguageGuide/Generics.html#ID192)で説明します。

次の例は、条件に基づいて型を拡張し、プロトコルに準拠させます。
エクステンションを使って、Array型に「テキスト表現できる」プロトコルを採用します。
ただし、その条件に「配列の要素がテキスト表現できる」ことを制約として記述します。
つまり、配列に「テキスト表現できる」要素があるとき、配列自体から「テキスト説明文」プロパティを参照できます。
Elementは配列の付属型であり、「要素となっているインスタンスの型」を示します。
プロトコル要件としてArray型に追加される「テキスト説明文」プロパティは、要素となっているインスタンスの「テキスト説明文」を連結した文字列を構築して返します。
なお、joined(separator:)メソッドは「一連になっている要素」の間に、「指定した区切り文字」を挿入して返します。
6面と12面のサイコロを並べた「私のサイコロ」配列を作成します。
「私のサイコロ」配列は要素が「テキスト表現できる」ので、配列自体からも「テキスト説明文」を呼び出せることが保証されます。

```swift
extension Array: TextRepresentable where Element: TextRepresentable {
    var textualDescription: String {
        let itemsAsText = self.map { $0.textualDescription }
        return "[" + itemsAsText.joined(separator: ", ") + "]"
    }
}
let myDice = [d6, d12]
print(myDice.textualDescription)
// Prints "[A 6-sided dice, A 12-sided dice]"
```

## エクステンションを利用して、プロトコルを採用する
*Declaring Protocol Adoption with an Extension*
 
「採用していないプロトコル」の要件を型が既に満たしている場合、空のエクステンションで拡張して、後からそのプロトコルに準拠できます。
次の例は、「ハムスター」をモデル化する構造体を定義して、後からエクステンションでプロトコルに準拠します。
まず、「ハムスター」型を定義します。
変数プロパティとして、「名前」と「テキスト説明文」を宣言します。

```swift
struct Hamster {
    var name: String
    var textualDescription: String {
        return "A hamster named \(name)"
    }
}
extension Hamster: TextRepresentable {}
```

「ハムスター」型はプロトコルを採用していませんが、以前の「テキスト表現できる」プロトコルの要件を既に満たしてます。
したがって、空のエクステンションでプロトコルを採用するだけで、その要件に準拠できます。
「ハムスターのシモン」というインスタンスを作成すると、「ハムスター」型だけでなく「テキスト表現できる」型としても使用できます。

```swift
let simonTheHamster = Hamster(name: "Simon")
let somethingTextRepresentable: TextRepresentable = simonTheHamster
print(somethingTextRepresentable.textualDescription)
// Prints "A hamster named Simon"
```

> **NOTE**\
> 型が要件を満しているだけで、自動的にプロトコルが採用されることはありません。
> プロトコルを採用する場合は常に、明示的に宣言してください。

# 同期した実装を使って、プロトコルを採用する
*Adopting a Protocol Using a Synthesized Implementation*

Swift can automatically provide the protocol conformance for Equatable, Hashable, and Comparable in many simple cases. Using this synthesized implementation means you don’t have to write repetitive boilerplate code to implement the protocol requirements yourself.

Swift provides a synthesized implementation of Equatable for the following kinds of custom types:

- Structures that have only stored properties that conform to the Equatable protocol

- Enumerations that have only associated types that conform to the Equatable protocol

- Enumerations that have no associated types

To receive a synthesized implementation of ==, declare conformance to Equatable in the file that contains the original declaration, without implementing an == operator yourself. The Equatable protocol provides a default implementation of !=.

The example below defines a Vector3D structure for a three-dimensional position vector (x, y, z), similar to the Vector2D structure. Because the x, y, and z properties are all of an Equatable type, Vector3D receives synthesized implementations of the equivalence operators.

```swift
struct Vector3D: Equatable {
    var x = 0.0, y = 0.0, z = 0.0
}

let twoThreeFour = Vector3D(x: 2.0, y: 3.0, z: 4.0)
let anotherTwoThreeFour = Vector3D(x: 2.0, y: 3.0, z: 4.0)
if twoThreeFour == anotherTwoThreeFour {
    print("These two vectors are also equivalent.")
}
// Prints "These two vectors are also equivalent."
```

Swift provides a synthesized implementation of Hashable for the following kinds of custom types:

- Structures that have only stored properties that conform to the Hashable protocol

- Enumerations that have only associated types that conform to the Hashable protocol

- Enumerations that have no associated types

To receive a synthesized implementation of hash(into:), declare conformance to Hashable in the file that contains the original declaration, without implementing a hash(into:) method yourself.

Swift provides a synthesized implementation of Comparable for enumerations that don’t have a raw value. If the enumeration has associated types, they must all conform to the Comparable protocol. To receive a synthesized implementation of <, declare conformance to Comparable in the file that contains the original enumeration declaration, without implementing a < operator yourself. The Comparable protocol’s default implementation of <=, >, and >= provides the remaining comparison operators.

The example below defines a SkillLevel enumeration with cases for beginners, intermediates, and experts. Experts are additionally ranked by the number of stars they have.

```swift
enum SkillLevel: Comparable {
    case beginner
    case intermediate
    case expert(stars: Int)
}
var levels = [SkillLevel.intermediate, SkillLevel.beginner,
              SkillLevel.expert(stars: 5), SkillLevel.expert(stars: 3)]
for level in levels.sorted() {
    print(level)
}
// Prints "beginner"
// Prints "intermediate"
// Prints "expert(stars: 3)"
// Prints "expert(stars: 5)"
```

# プロトコル型のコレクション
*Collections of Protocol Types*

[データ型としてのプロトコル](https://docs.swift.org/swift-book/LanguageGuide/Protocols.html#ID275)で説明したように、配列や辞書などの「コレクションに格納する型」としてプロトコルを使用できます。
次の例は、以前の「テキスト表現できる」プロトコルに準拠する型の配列を作成します。
この「モノ」配列は、「ボードゲーム」、「サイコロ」、「ハムスター」などのインスタンスを要素とするコレクションです。

```swift
let things: [TextRepresentable] = [game, d12, simonTheHamster]
```

次の例は、「モノ」配列を反復して、各要素の「テキスト説明文」をコンソールに出力します。

```swift
for thing in things {
    print(thing.textualDescription)
}
// A game of Snakes and Ladders with 25 squares
// A 12-sided dice
// A hamster named Simon
```

ここで、「モノ」配列の要素が「テキスト表現できる」型であることに注目してください。
実際のインスタンスの型が「サイコロ」、「サイコロゲーム」、「ハムスター」のどれであっても、「テキスト表現できる」型として扱われています。
したがって、「テキスト表現できる」プロトコルの要件である「テキスト説明文」プロパティが存在することが保証されます（`thing.textualDescription`）。
そのため、ループが反復する度に、取り出した要素の「テキスト説明文」プロパティを確実に参照できます。

# プロトコルを継承する
*Protocol Inheritance*

プロトコルは「他のプロトコル」を継承して、「元の要件」に更なる要件を追加できます。
プロトコル継承の構文は、「クラスの継承」と似ています。
ただし、クラスと異なり、「継承したいプロトコル」はカンマ,で区切って、列挙することができます。
次の例は、「とあるプロトコル」と「もうひとつのプロトコル」を継承するプロトコルを定義します。

```swift
protocol InheritingProtocol: SomeProtocol, AnotherProtocol {
    // protocol definition goes here
}
```

次の例では、以前の「テキスト表現できる」プロトコルを継承して、新しい「すごくテキスト表現できる」プロトコルを定義します。

```swift
protocol PrettyTextRepresentable: TextRepresentable {
    var prettyTextualDescription: String { get }
}
```

このプロトコルを採用する型は、「テキスト表現できる」ための要件に加えて、「すごくテキスト表現できる」ための要件も満たす必要があります。
その要件は、「すごいテキスト説明文」という読み取り可能な文字列プロパティを実装することです。
次の例は、以前の「蛇とはしご」クラスを拡張して「すごくテキスト表現できる」プロトコルを採用し、準拠させます。

```swift
extension SnakesAndLadders: PrettyTextRepresentable {
    var prettyTextualDescription: String {
        var output = textualDescription + ":\n"
        for index in 1...finalSquare {
            switch board[index] {
            case let ladder where ladder > 0:
                output += "▲ "
            case let snake where snake < 0:
                output += "▼ "
            default:
                output += "○ "
            }
        }
        return output
    }
}
```

このエクステンションは、「蛇とはしご」型に「すごくテキスト表現できる」プロトコルを採用します。
そして、準拠するために「すごいテキスト説明文」プロパティを実装します。
ここで、「すごくテキスト表現できる」型は、常に「テキスト表現できる」型であることが前提です。
したがって、「すごいテキスト説明文」プロパティの実装では、「出力する文字列」を作成するために「テキスト表現できる」プロトコルの「テキスト説明文」プロパティを使用できます。
まず、コロン:と改行\nを追加して、「出力するテキスト」の体裁を整えます。
次に、ボード上にあるマスの数だけ「各マスを示すシンボルをテキストに追加する」処理を反復します。

- 値が0より大きいマスは、「はしごの下側」を示す記号"▲"を表示します。
- 値が0より小さいマスは、「蛇の頭」を示す記号"▼"を表示します。
- それ以外は「何もない」マスなので、値が0であることを示す"○"を表示します。

次の例は、「蛇とはしご」を示す「ゲーム」インスタンスの「すごいテキスト説明文」プロパティを呼び出します。
コンソールには「蛇とはしご」ゲームのマスを示すシンボルが出力されます。
これは、「テキスト表現できる」プロトコルの「テキスト説明文」と「すごくテキスト表現できる」プロトコルの「すごいテキスト説明文」を改行を挟んで連結した文字列です。

```swift
print(game.prettyTextualDescription)
// A game of Snakes and Ladders with 25 squares:
// ○ ○ ▲ ○ ○ ▲ ○ ○ ▲ ▲ ○ ○ ○ ▼ ○ ○ ○ ○ ▼ ○ ○ ▼ ○ ▼ ○
```

# クラス限定のプロトコル
*Class-Only Protocols*

プロトコルの継承リストにAnyObjectプロトコルを追加すると、そのプロトコルを採用できるのはクラス型だけになります。
構造体や列挙型は、AnyObjectを継承したプロトコルを採用できません。
次の例は、AnyObjectを継承して、「とあるクラス専用プロトコル」を定義します。

```swift
protocol SomeClassOnlyProtocol: AnyObject, SomeInheritedProtocol {
    // class-only protocol definition goes here
}
```

この「とあるクラス専用プロトコル」を採用できるのは、クラス型だけです。
構造体と列挙型で「とあるクラス専用プロトコル」を採用しようとすると、コンパイル時にエラーを引き起こします。

> **NOTE**\
> プロトコルが準拠する型に「参照型データとしての動作」を前提としたり、要求する場合は、プロトコルをクラス専用に限定します。
> 「参照型データ」および「値型データ」の意味については、[構造体と列挙型は値型](https://docs.swift.org/swift-book/LanguageGuide/ClassesAndStructures.html#ID88)と[クラスは参照型](https://docs.swift.org/swift-book/LanguageGuide/ClassesAndStructures.html#ID89)で説明しています。

# プロトコル合成
*Protocol Composition*

型が「複数のプロトコル」に同時に準拠すると、便利な場合があります。
「複数のプロトコル」を組み合わせて、「単一の要件」にすることを**プロトコル合成**といいます。
プロトコル合成は、構成内の「すべてのプロトコル要件」を組み合わせて、局所的に使用できるようにした「一時的なプロトコル」です。
つまり、プロトコル合成は「新しいプロトコルを定義する」ことではありません。

プロトコル合成は、プロトコルをアンパサンド＆で区切って、必要なだけ列挙できます（`SomeProtocol & AnotherProtocol`）。
また、プロトコル合成には、要件を満たすために必要なスーパークラスをひとつ指定することもできます。

次の例は、関数が受け取るパラメータにプロトコル合成を指定します。
まず、「名前をつける」プロトコルと「年齢を数える」プロトコルを定義して、構造体に採用します。

```swift
protocol Named {
    var name: String { get }
}
protocol Aged {
    var age: Int { get }
}
struct Person: Named, Aged {
    var name: String
    var age: Int
}
func wishHappyBirthday(to celebrator: Named & Aged) {
    print("Happy birthday, \(celebrator.name), you're \(celebrator.age)!")
}
let birthdayPerson = Person(name: "Malcolm", age: 21)
wishHappyBirthday(to: birthdayPerson)
// Prints "Happy birthday, Malcolm, you're 21!"
```

「名前をつける」プロトコルは要件として、「名前」を示す読み取り可能な文字列プロパティを宣言します。
一方、「年齢を数える」プロトコルには要件として、「年齢」を示す取得可能な整数プロパティを宣言します。
そして、これらのプロトコルを「個人」をモデル化する構造体に採用します。

次に、誕生日を祝う機能を果たすwishHappyBirthday(to:)関数を定義します。
この関数が受け取るパラメータはNamed＆Aged型です。
これは、「名前をつけるプロトコルにも、年齢を数えるプロトコルにも準拠する型である」ことを意味します。
両方のプロトコル要件を同時に満たす限り、どんな型でもパラメータにして関数に渡すことができます。

次に、「個人」型の「誕生日の人」インスタンスを新たに作成し、wishHappyBirthday(to:)関数に渡します。
「個人」型は、「名前をつける」プロトコルと「年齢を数える」プロトコルに準拠しています。
したがって、このメソッド呼び出しは正しく応答し、wishHappyBirthday(to:)関数はお祝いのメッセージを出力できます。

クラスとプロトコルを合成することもできます。
次の例は、クラスとプロトコルを合成して、関数のパラメータに指定します。
まず、「所在地」をモデル化するクラスと「都市」をモデル化するクラスを定義します。
「所在地」クラスには、「緯度」と「経度」を示す小数点数の変数プロパティを定義します。
一方、「都市」クラスは「所在地」クラスを継承して、「名前をつける」プロトコルを採用します。

```swift
class Location {
    var latitude: Double
    var longitude: Double
    init(latitude: Double, longitude: Double) {
        self.latitude = latitude
        self.longitude = longitude
    }
}
class City: Location, Named {
    var name: String
    init(name: String, latitude: Double, longitude: Double) {
        self.name = name
        super.init(latitude: latitude, longitude: longitude)
    }
}
func beginConcert(in location: Location & Named) {
    print("Hello, \(location.name)!")
}

let seattle = City(name: "Seattle", latitude: 47.6, longitude: -122.3)
beginConcert(in: seattle)
// Prints "Hello, Seattle!"
```

次に、各都市でコンサートを始めるときに挨拶をするbeginConcert(in:)関数を定義します。
この関数はパラメータとして、「所在地」と「名前をつける」を合成した型を受け取ります（`Location＆Named`）。

これは、パラメータが「所在地型を継承して、名前をつけるプロトコルにも準拠する型である」ことを意味します。
「都市」型のインスタンスは、両方の要件を満たしています。
したがって、アメリカの都市を示す「シアトル」をbeginConcert(in:)関数に渡すと、適切な挨拶でコンサートを開始できます。
ここで、「個人」型は「所在地」型を継承していません。
そのため、「誕生日の人」をbeginConcert(in:)関数に渡すことはできません。
同様に、「所在地」型を継承していても、「名前をつける」プロトコルに準拠していない型のインスタンスをbeginConcert(in:)関数に渡すこともできません。

# プロトコルへの適合性を検査する
*Checking for Protocol Conformance*

[型キャスト](https://docs.swift.org/swift-book/LanguageGuide/TypeCasting.html)で説明されている演算子isおよびasを使用すると、「プロトコルへの適合性」を確認したり、別のプロトコルにキャストできます。
プロトコルの適合性チェックとキャストは、型の場合とまったく同じ構文です。

- 適合性チェックを行うis演算子は、インスタンスがプロトコルに準拠している場合はtrueを返します。
そうでない場合はfalseを返します。
- 条件付きでダウンキャストする疑問符付きのas?演算子は、インスタンスが準拠している場合は「プロトコル型のオプショナル値」を返します。
そうでない場合はnilを返します。
- 強制ダウンキャストする感嘆符付きのas!演算子はダウンキャストに失敗すると、実行時にエラーを引き起こします。

以降の例では、インスタンスがプロトコルに「準拠しているか」と「キャストできるか」を確認します。
まず、「面積がある」プロトコルを定義します。
このプロトコルは要件として、「面積」を示す小数点数の読み取り専用プロパティを宣言します。

```swift
protocol HasArea {
    var area: Double { get }
}
```

次の例は、「円型」をモデル化するクラスと「国土」をモデル化するクラスを定義します。
どちらのクラスも「面積がある」プロトコルを採用して、準拠します。

```swift
class Circle: HasArea {
    let pi = 3.1415927
    var radius: Double
    var area: Double { return pi * radius * radius }
    init(radius: Double) { self.radius = radius }
}
class Country: HasArea {
    var area: Double
    init(area: Double) { self.area = area }
}
```

「円形」型における「面積」は、「円周率」と「半径」に基づく計算プロパティとして実装します。
一方、「国土」型における「面積」は、固定的な値の格納プロパティとして実装します。
どちらの「面積」プロパティでも、「面積がある」プロトコルに正しく準拠できます。

ここで、「動物」をモデル化するクラスを定義します。
このクラスが「面積がある」プロトコルを採用することも、準拠することもありません。

```swift
class Animal {
    var legs: Int
    init(legs: Int) { self.legs = legs }
}
```

いずれも「共通の基本クラス」はない独立したクラスですが、すべてのクラスはAnyObject型として扱うことができます。
したがって、これら3つの型のインスタンスを使用して、AnyObject型な「オブジェクトの配列」として初期化できます。

```swift
let objects: [AnyObject] = [
    Circle(radius: 2.0),
    Country(area: 243_610),
    Animal(legs: 4)
]
```

「オブジェクトの配列」は「先頭が半径2の円、英国を同じ面積の国土、4本足の動物」のインスタンスからなる配列リテラルで初期化されます。
次の例は、この「オブジェクトの配列」を反復して、各オブジェクトが「面積がある」プロトコルに準拠しているかを確認します。

```swift
for object in objects {
    if let objectWithArea = object as? HasArea {
        print("Area is \(objectWithArea.area)")
    } else {
        print("Something that doesn't have an area")
    }
}
// Area is 12.5663708
// Area is 243610.0
// Something that doesn't have an area
```

for-inループでは、反復で取り出したオブジェクトをas?演算子で条件付きダウンキャストします。
「面積がある」プロトコルに準拠していれば、ダウンキャストの結果がオプショナル・バインディングによってアンラップされ、定数の「面積があるオブジェクト」に割り当てられます。
「面積があるオブジェクト」には「面積がある」ことが分かっているので、型安全な方法で「面積」プロパティを参照して値を出力できます。

なお、オブジェクトをキャストしても、その型は変更されません。
つまり、インスタンスはそれぞれが、「円形」型、「国土」型、「動物」型のままです。
ただし、「面積があるオブジェクト」とみなされた時点で、参照できるのは「面積がある」プロトコルで宣言された要件だけになります。

# オプショナルなプロトコル要件 
*Optional Protocol Requirements*

プロトコルを定義する際、「オプショナルな要件」を宣言できます。
オプショナルな要件は、「プロトコルに準拠する型」での実装が必須ではありません。
プロトコルに「オプショナルな要件」を定義するには、@objcキーワードを利用します。
プロトコル名と「オプショナルな要件」を、どちらも@objcキーワードで修飾します。
「オプショナルな要件」は、Objective-Cと互換機能するようにFoundationフレームワークで設計されています。
次の例は、実行するプログラムにFouncationフレームワークを導入します（`import Foundation`）。
@objcで修飾されたプロトコルを採用できるのは「Objective-Cで定義されたクラス」、あるいは「他の@objcクラスを継承するクラス」だけです。
構造体や列挙型では、@objcプロトコルは採用できません。

「オプショナルな要件」としてメソッドまたはプロパティを宣言すると、自動的にオプショナル型になります。
例えば、整数を受けて文字列を返す関数型(Int)->Stringのメソッドは、「関数」全体がオプショナルな((Int)-> String)?メソッドになります。
「メソッドが返す値」の型ではなく、「関数自体」の型がオプショナルでラップされることに注目してください。

「オプショナルなプロトコル要件」をオプショナル・チェーンで呼び出すと、採用した型で「要件が実装されなかった可能性」を考慮できます（`someOptionalMethod?(someArgument)`）。
その場合は呼び出すメソッド名の直後に疑問符?を付けて、「オプショナルな要件メソッド」の実装を確認します。
オプショナル・チェーンについて詳しくは、[オプショナル・チェーン](https://docs.swift.org/swift-book/LanguageGuide/OptionalChaining.html)で説明しています。

以降の例では、「オプショナルな要件」を宣言したプロトコルを定義して、数をカウントする方法をモデル化します。
最初に、「数える方法」について、2つの「オプショナルな要件」を持つプロトコルを定義します。

```swift
@objc protocol CounterDataSource {
    @objc optional func increment(forCount count: Int) -> Int
    @objc optional var fixedIncrement: Int { get }
}
```

「数える方法」プロトコルは、オプショナルな要件としてincrement(forCount:)メソッドと「固定の増分」プロパティを宣言します。
これらの「オプショナルな要件」は「数を数える」インスタンスのカウントを適切な数だけ増分します。

> **NOTE**\
> 厳密に言えば、これらの要件を実装しなくても、クラスは採用するたけで「数える方法」プロトコルに準拠できます。
> どちらの要件もオプショナルだからです。
> したがって、このプロトコルは機能するものの「優れた設計」とは言えません。

次の例は、数を数える「カウンター」をモデル化するクラスを定義します。
「カウントした数」を示す変数プロパティはゼロで初期化します。
つまり、この「カウンター」が数えられるのは整数だけであることを意味します。
また、「データソース」プロパティは、オプショナルなプロトコルである「数える方法」型として宣言します。
この「データソース」が提供する「数える方法」を使用して、「カウンター」は適切な値で「カウントした数」を更新します。

```swift
class Counter {
    var count = 0
    var dataSource: CounterDataSource?
    func increment() {
        if let amount = dataSource?.increment?(forCount: count) {
            count += amount
        } else if let amount = dataSource?.fixedIncrement {
            count += amount
        }
    }
}
```

「カウントした数」を増分するincrement()メソッド定義します。
このメソッドは最初に、「データソース」からincrement(forCount:)メソッドの実装を探して、「カウントする数」を取得しようとします。
具体的には、オプショナル・チェーンを使用してincrement(forCount:)メソッドを呼び出し、引数として「カウントした数」を渡します。

ここでは、2つのオプショナル・チェーンが連鎖していることに注目してください。
まず、オプショナルな「データソース」はnilかもしれないので、疑問符?が付いています。
つまり、「データソース」がnilでない場合にのみ、increment(forCount:)メソッドを呼び出せます。
次に、「データソース」に値が存在する場合でも、increment(forCount:)メソッドの要件はオプショナルなので、実装されているとは限りません。
ここではオプショナル・チェーンによって、メソッドが実装されていない可能性に対処しています。
チェーンがnilでない場合、つまり、実装が存在する場合に限りメソッドが呼び出されます。

そのため、increment(forCount:)メソッドの呼び出しには、メソッド名と引数()の間に疑問符?が付いています。
これら2つの理由により、increment(forCount:)メソッドの呼び出しは失敗する可能性があります。
したがって、呼び出した結果はオプショナルになり、返り値は「オプショナルな整数Int?型」になります。
プロトコルの定義で、increment(forCount:)メソッドは「通常のInt値を返す」と宣言していても、チェーンはオプショナルを返します。
なお、このオプショナル・チェーンは2つ連鎖していますが、オプショナルのラップは1つだけです。
オプショナル・チェーンの連鎖に関する詳細は、[チェーンを連鎖する](https://docs.swift.org/swift-book/LanguageGuide/OptionalChaining.html#ID252)で説明しています。

メソッドの返り値である「オプショナルな整数Int?値」はオプショナル・バインディングでアンラップされ、定数の「増分量」に割り当てられます。
そして、「オプショナルな整数Int?値」がnilでない場合（つまり、デリゲートとメソッドが存在して、具体的な返り値があった場合）は、アンラップされた値の「増分量」を「カウントした数」に加算します。
これで、increment()メソッドは完了します。

一方、「データソース」がnilであったり、「データソース」にincrement(forCount:)メソッドの実装がない場合、代わりに「データソース」の「固定の増分」プロパティから値を取得しようとします。
ただし、「固定の増分」プロパティもオプショナルな要件です。
したがって、「数える方法」プロトコルの定義において「固定の増分」が通常の整数Int型として宣言されていても、実装ではオプショナルになります。

次の例は、「固定の増分」として3が設定されている単純なクラスを定義します。
この「3にする」クラスを「数える方法」プロトコルに準拠させて、「データソース」として使用できるようにします。
また、このクラスは「@objcで装飾したプロトコル」を採用するので、念のためにNSObjectを継承しておきます。
NSObjectは、objective-cの基本クラスです。

```swift
class ThreeSource: NSObject, CounterDataSource {
    let fixedIncrement = 3
}
```

次の例は、「カウンター」インスタンスを使って、数をカウントします。

```swift
var counter = Counter()
counter.dataSource = ThreeSource()
for _ in 1...4 {
    counter.increment()
    print(counter.count)
}
// 3
// 6
// 9
// 12
```

最初に、「カウンター」のインスタンスを作成します。
次に、「3にする」インスタンスを作成して、「カウンター」の「データソース」として設定します。
つまり、increment()が呼び出されるたびに「カウントした数」は3ずつ増加することになります。
「カウンター」のincrement()メソッドを4回呼び出すと、最終的に「カウントした数」は12になります。

次の例は、より複雑な「データソース」として「ゼロに近づける」クラスを定義します。
このクラスを「データソース」を使用すると、「カウンター」の「カウントした数」がゼロに向かってカウントアップ、もしくはカウントダウンします。

```swift
class TowardsZeroSource: NSObject, CounterDataSource {
    func increment(forCount count: Int) -> Int {
        if count == 0 {
            return 0
        } else if count < 0 {
            return 1
        } else {
            return -1
        }
    }
}
```

「ゼロに近づける」クラスは、「数える方法」プロトコルのオプショナルな要件であるincrement(forCount:)メソッドを実装します。
具体的には、引数として受け取った「カウントした数」に基づいて、数を「増やす」か「減らす」かを判断します。
受け取った「カウントした数」がゼロの場合、メソッドは0を返し、それ以上はカウントしません。

次の例は、「カウンター」の「データソース」に「ゼロに近づける」方法を設定します。
あらかじめ、「カウントした数」を-4に更新しておきます。
したがって、-3, -2, -1, ...とカウントされることが期待できます。
既存の「カウンター」の「データソース」に「ゼロに近づける」インスタンスを設定して、5回だけ繰り返しカウントします。
「カウントした数」がゼロになると、それ以上は更新されません。

```swift
counter.count = -4
counter.dataSource = TowardsZeroSource()
for _ in 1...5 {
    counter.increment()
    print(counter.count)
}
// -3
// -2
// -1
// 0
// 0
```

# プロトコル・エクステンション
*Protocol Extensions*

プロトコルを拡張すると、要件の「メソッド、初期化子、添え字、計算プロパティ」を満たす実装を「採用した型」に提供できます。
プロトコルの拡張には、「個々の型」や「概要的な機能」ではなく、プロトコル自体に具体的な動作を定義します。

次の例では、以前の「乱数生成器」プロトコルを拡張して、randomBool()メソッドを実装します。
このメソッドは、プロトコル本体の要件であるrandom()メソッドの結果に基づいて、ランダムにBool値を返します。

```swift
extension RandomNumberGenerator {
    func randomBool() -> Bool {
        return random() > 0.5
    }
}
```

プロトコルのエクステンションを定義すると、既に「準拠している型」もすべて自動的に、このメソッドの実装を取得します。
次の例は、以前の「線形合同法」アルゴリズムを使って、乱数を生成します。
「線形合同法」クラスは、既に「乱数生成器」プロトコルに準拠していた型なのでrandom()メソッドを呼び出すことができます。
さらに、「乱数生成器」を拡張して実装されたrandomBool()メソッドも呼び出すことができます。

```swift
let generator = LinearCongruentialGenerator()
print("Here's a random number: \(generator.random())")
// Prints "Here's a random number: 0.3746499199817101"
print("And here's a random Boolean: \(generator.randomBool())")
// Prints "And here's a random Boolean: true"
```

プロトコル・エクステンションを使用すると、そのプロトコルを「採用する型」に実装を提供できます。
ただし、プロトコル・エクステンションに宣言を追加したり、「別のプロトコル」を継承することはできません。
「プロトコルの継承」は常に、本体のプロトコル宣言で指定します。

## 規定の実装を提供する
*Providing Default Implementations*

プロトコル・エクステンションを使用すると、本体の要件となっている「メソッドおよび計算プロパティ」に「既定の動作」を実装できます。
ただし、プロトコルに準拠する型では、エクステンションが提供する既定実装の代わりに「独自の実装」を提供することもできます。

> **NOTE**\
> エクステンションから「既定の実装」が提供されたプロトコル要件は、オプショナルなプロトコル要件とは別の宣言になります。
> 「準拠する型」では、どちらの要件に対しても「実装」を提供する必要はありません。
> ただし、「既定の実装」がある要件は、オプショナル・チェーンなしで呼び出すことができます。

次の例は、以前の「すごくテキスト表現できる」プロトコルを拡張して、実装を提供します。
このプロトコルは、「テキスト表現できる」プロトコルを継承しています。
エクステンションでは、プロパティ要件の「すごいテキスト説明文」に「既定の動作」を実装して、「テキスト説明文」をそのまま返します。

```swift
extension PrettyTextRepresentable  {
    var prettyTextualDescription: String {
        return textualDescription
    }
}
```

## プロトコル・エクステンションに対する制約 
*Adding Constraints to Protocol Extensions*

プロトコル・エクステンションには、「拡張したメソッドとプロパティ」を有効にするために「準拠する型」が満たすべき制約を指定できます。
これらの制約を指定するには、拡張するプロトコル名の後にジェネリクスのwhere句を記述します。
ジェネリクスのwhere句の詳細については、[ジェネリクスのwhere句](https://docs.swift.org/swift-book/LanguageGuide/Generics.html#ID192)で説明します。

次の例は、「並べる方法」を決めるCollectionプロトコルのエクステンションに、制約を指定します。
ここで指定する制約によって、「等しさ」を決めるEquatableプロトコルに準拠する型を要素とするコレクションだけが、拡張されます。
Equatableプロトコルは標準ライブラリで定義されており、これに準拠する型のインスタンスは互いに「等しいかどうか」を比較できます。
拡張するコレクションにこのような制約を指定することによって、「追加するメソッド」の実装で「要素同士が等しいか、等しくないか」を確認するために比較演算子==と！=を使用できることが保証されます。

```swift
extension Collection where Element: Equatable {
    func allEqual() -> Bool {
        for element in self {
            if element != self.first {
                return false
            }
        }
        return true
    }
}
```

追加するallEqual()メソッドは、「コレクションにある要素」がすべて等しい場合だけ、trueを返します。
次の例は、整数を要素とする2つの配列について、すべての要素が等しいかを確認します。

一方は、すべて同じ整数が並んだ「等しい数列」です。
もう一方は、一部に異なる整数がある「等しくない数列」です。

```swift
let equalNumbers = [100, 100, 100, 100, 100]
let differentNumbers = [100, 100, 200, 100, 200]
```

SwiftのArray型はCollectionプロトコルに準拠しています。
片や、Int型はEquatableプロトコルに準拠しています。
したがって、「等しい数列」と「等しくない数列」はいずれも、allEqual()メソッドを呼び出すことができます。
次の例は、Collectionプロトコルを拡張して追加したallEqual()メソッドを呼び出して、2つの配列の「要素がすべて等しいか」を確認します。

```swift
print(equalNumbers.allEqual())
// Prints "true"
print(differentNumbers.allEqual())
// Prints "false"
```

> **NOTE**\
> 「指定された制約」は異なるが、同じメソッドやプロパティを実装したエクステンションがいくつもあり、「ひとつの型」がどの要件にも準拠できるとします。
> その場合、Swiftは「より厳しい制約」に対応した実装を使用します。

