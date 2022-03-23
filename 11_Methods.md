# メソッド
_Methods_

[Swift Language Guide | Methods](https://docs.swift.org/swift-book/LanguageGuide/Methods.html)

ある特定のの型に定義された関数を**メソッド**といいます。 
メソッドは、タスクや機能をカプセル化します。 
クラス、構造体、列挙型には「自身のインスタンス」を操作するインスタンスメソッドを定義できます。
さらに、型自体に属するタイプメソッドも定義できます。 
なお、タイプメソッドは、Objective-Cにおけるクラスメソッドと似ています。 
\
\
Swiftが「構造体と列挙型にメソッドを定義できる」ことは、C言語およびObjective-Cとの大きな違いです。 
Objective-Cでメソッドを定義できるのはクラスだけです。 
Swiftではクラスと構造体、および列挙型のどれにでも柔軟にメソッドを定義できます。

# インスタンスメソッド
_Instance Methods_

クラスや構造体、および列挙型の「インスタンスに備わる関数」を**インスタンスメソッド**といいます。 
インスタンスを扱うために必要な「プロパティ値を変更する方法」や「インスタンスの役割を果たす機能」を提供します。 
[関数]()で説明されているように、インスタンスメソッドの構文は「関数とまったく同じ」です。
\
\
インスタンスメソッドは、属する型のボディに記述します。 
また、その型に定義されている「すべてのメソッドとプロパティ」を暗黙的に参照できます。 
インスタンスメソッドを呼び出せるのは、そのメソッドが属する型から作成したインスタンスだけです。 
つまり、インスタンスを作成せずに、インスタンスメソッドを呼び出すことはできません。 
\
\
次の例は、インスタンスメソッドを呼び出して「数をカウントする」クラスを定義します。 

```Swift
class Counter {
    var count = 0
    func increment() {
        count += 1
    }
    func increment(by amount: Int) {
        count += amount
    }
    func reset() {
        count = 0
    }
}
```

このクラスには、3つのインスタンスメソッドがあります。

* 最初の`increment()`メソッドは`1`回だけカウントします。
* 次の`increment(by:)`メソッドは「指定された数」だけカウントします。
* 最後の`reset()`メソッドは、それまでにカウントした数を`0`にリセットします。
\
\
このクラスでは、カウントした数を追跡する変数として、`count`プロパティを宣言しています。

インスタンスメソッドは、プロパティと同じようにドットシンタックスで呼び出します。
次の例は、クラスのインスタンスを作成して、数をカウントします。

```Swift
let counter = Counter()
// the initial counter value is 0
counter.increment()
// the counter's value is now 1
counter.increment(by: 5)
// the counter's value is now 6
counter.reset()
// the counter's value is now 0
```

インスタンスを作成した後、最初に`increment()`メソッドを呼び出すと、`count`プロパティは`1`になります。 
次に、`increment(by:)`メソッドに`5`を指定して呼び出しています。 
この時点で、countプロパティは`6`になります。 
最後に、カウントした数をゼロにリセットしました。 

関数の定義において、パラメータには「呼び出すときに使用する引数ラベル」と「ボディで使用する名前」を指定できます。 
詳しくは、[関数の引数ラベルとパラメータ名]()で説明されています。 
メソッドは単に「型に定義された関数」のことであり、パラメータについても「関数と同じ」です。

## selfプロパティ
_The self Property_

型から作成されたインスタンスには常に、`self`プロパティが暗黙的に存在しています。 
`self`プロパティとは、「作成されたインスタンスそのもの」です。 
型に定義するインスタンスメソッド内で`self`プロパティを呼び出すと、「自身のインスタンス」を参照できます。 

以前の`increment()`メソッドは、実際には`self`プロパティを参照しています。

```Swift
func increment() {
    self.count += 1
}
```

実際には、`self`を何度も記述する必要はありません。 
`self.`を明示せずにプロパティやメソッドを使用すると、「自身のインスタンス」のプロパティやメソッドが参照されます。 
したがって、`Counter`クラスのインスタンスメソッドは`self`を省略できます。 
\
\
ただし、「インスタンスメソッドのパラメータ名」が、「定義されているプロパティ名」と同じ場合は注意してください。
その状況では、パラメータ名が優先されます。 
プロパティを参照するには、`self`プロパティを使用して特定する必要があります。 
参照先を特定することで、「プロパティ名」と「メソッドのパラメータ名」を区別します。 
\
\
以下の例は、「メンバーのプロパティ名」と「メソッドのパラメータ名」が重複する構造体の定義です。
そして、座標点(`4.0`, `5.0`)のインスタンスを作成して、「そのx座標が`1.0`より右側にあるか」を調べています。

```Swift
struct Point {
    var x = 0.0, y = 0.0
    func isToTheRightOf(x: Double) -> Bool {
        return self.x > x
    }
}
let somePoint = Point(x: 4.0, y: 5.0)
if somePoint.isToTheRightOf(x: 1.0) {
    print("This point is to the right of the line where x == 1.0")
}
// Prints "This point is to the right of the line where x == 1.0"
```

「平面座標における点」をモデル化する構造体`Point`には、変数プロパティ`x`と`y`があります。 
`isToTheRightOf(:)`メソッドは、自身のインスタンスが示す点のx座標が「引数として受け取ったx座標」よりも大きいか判断します。 
つまり、プロパティもパラメータも名前が`x`なので、`self`プロパティを使って曖昧さを解消する必要があります。 
`self`を付けなかった場合、どちらの`x`も「引数として受け取った`x`」を参照してしまいます。

## 自身のインスタンスを操作するインスタンスメソッド
_Modifying Value Types from Within Instance Methods_

構造体と列挙型は**値型データ**です。 
原則として、値型データのインスタンスメソッドは「自身のインスタンスに備わるプロパティ値」を変更できません。 
\
\
「値型データのインスタンスメソッド」から「自身のインスタンスに備わるプロパティ値」を変更したい場合は、「自身の変更」を許可する必要があります。 
「自身の変更」を許可したメソッドが更新した「プロパティ値」は、メソッド終了後にインスタンスに書き込まれます。 
また、「自身の変更」を許可したメソッドは、「新たに作成したインスタンス」で`self`プロパティを更新することもできます。 
この「新しいインスタンス」は、メソッド終了後に「既存のインスタンス」と置き換えられます。 
\
\
メソッドに「自身の変更」を許可するには、メソッドの先頭に`mutating`キーワードをマークします。

次の例は、「平面座標における点」をモデル化した`Point`構造体の定義です。

```Swift
struct Point {
    var x = 0.0, y = 0.0
    mutating func moveBy(x deltaX: Double, y deltaY: Double) {
        x += deltaX
        y += deltaY
    }
}
var somePoint = Point(x: 1.0, y: 1.0)
somePoint.moveBy(x: 2.0, y: 3.0)
print("The point is now at (\(somePoint.x), \(somePoint.y))")
// Prints "The point is now at (3.0, 4.0)"
```

インスタンス自身が示す座標点を移動するため、`moveBy(x:y:)`メソッドに「自身の変更」を許可します。 
この`moveBy(x:y:)`メソッドは「新しい座標点」を返すのではなく、「インスタンス自身の座標点」を変更します。 
`mutating`キーワードがマークされているので、インスタンスメソッドからプロパティ値を変更できます。 
\
\
ただし、作成した構造体のインスタンスが定数に割り当てられている場合、`mutationg`メソッドは呼び出せません。 
定数の構造体インスタンスは、そのプロパティが変数でも変更できないからです。 
詳しくは、[定数の構造体インスタンスの格納プロパティ]()で説明されています。

次の例は、定数の座標点インスタンスから`mutationg`メソッドを呼び出します。 
これは無効なコードなので、コンパイルエラーを引き起こします。

```Swift
let fixedPoint = Point(x: 3.0, y: 3.0)
fixedPoint.moveBy(x: 2.0, y: 3.0)
// this will report an error
```

## Assigning to self Within a Mutating Method

mutatingなメソッドでは、新たに作成したインスタンスをselfのプロパティに割り当てることができます。

次の例は、以前のPoint構造体のmoveBy(x:y:)メソッドを書き換えます。

```Swift
struct Point {
    var x = 0.0, y = 0.0
    mutating func moveBy(x deltaX: Double, y deltaY: Double) {
        self = Point(x: x + deltaX, y: y + deltaY)
    }
}
```

このバージョンでは、selfプロパティに新しい「移動先の座標点を示すインスタンス」を作成して割り当てます。 実行した結果は、以前のバージョンとまったく同じです。 

「自身の変更」を許可するメソッドは、列挙型でも定義することが出来ます。 列挙型のmutatingなメソッドは、「自身のインスタンス」が示す列挙ケースを「他のケース値」に変更できます。

次の例は、3つの状態（オフ、低、高）がある電力スイッチをモデル化する列挙型を定義します。

```Swift
enum TriStateSwitch {
    case off, low, high
    mutating func next() {
        switch self {
        case .off:
            self = .low
        case .low:
            self = .high
        case .high:
            self = .off
        }
    }
}
var ovenLight = TriStateSwitch.low
ovenLight.next()
// ovenLight is now equal to .high
ovenLight.next()
// ovenLight is now equal to .off
```

この列挙型において、selfプロパティが示す「自身のインスタンス」は、「現在の電力状態」です。 mutatingなメソッドでは、「現在の電力状態」に基づいて、selfプロパティに「現在の電力状態」とは異なる状態を設定します。 その結果、next()メソッドは呼び出されるたびに、電力の状態を「オフ → 低 → 高 → オフ → ...」と切り替えます。

# Type Methods

インスタンス・メソッドは、インスタンスから呼び出されるメソッドです。 一方で、型自体から呼び出される タイプ・メソッド もあります。 タイプ・メソッドを定義するには、funcキーワードをstaticキーワードで装飾します。 クラスの場合、staticの代わりにclassキーワードで装飾すると、実装をサブクラスでオーバーライドできます。

> NOTE\
> Objective-Cではクラスにのみ、型に属するメソッドを定義できます。 Swiftでは、クラス、構造体、列挙型に、タイプ・メソッドを定義できます。 タイプ・メソッドのスコープは、型を定義するボディ{}です。

タイプ・メソッドは、インスタンス・メソッドと同じようにドットシンタックスで呼び出します。 ただし、その型のインスタンスではなく、型自体に対してタイプ・メソッドを呼び出します。

次の例は、クラスを定義してから、タイプ・メソッドを呼び出します。 このクラスでは、メソッドの定義をclassキーワードで装飾します。

```Swift
class SomeClass {
    class func someTypeMethod() {
        // type method implementation goes here
    }
}
SomeClass.someTypeMethod()
```

タイプ・メソッドにおけるselfプロパティは、その型のインスタンスではなく、型自体を参照します。 つまり、selfを使用すると、「タイプ・プロパティ」と「タイプ・メソッドのパラメータ」を明確に区別できます。 これは、「インスタンス・プロパティ」と「インスタンス・メソッドのパラメータ」の曖昧さを解消することと同様です。 

より一般的には、タイプ・メソッドにおいて使用されるメソッド名とプロパティ名は、別のタイプ・メソッドとタイプ・プロパティを参照します。 タイプ・メソッドは、型名のプレフィックスなしで、メソッド名だけで呼び出すことができます。 同様に、構造体と列挙型のタイプ・メソッドは、型名のプレフィックスなしでタイプ・プロパティ名でアクセスできます。 

次の例では、ゲームのステージやレベルなどの「プレイヤーの進捗」を追跡する構造体を定義します。 一人で遊ぶゲームですが、ひとつのデバイスに「複数のプレイヤー情報」を保存できるようにします。 

ゲームの初プレイ時には、「レベル1以外のゲームの全レベル」はロックされています。 あるプレイヤーがレベルを完了すると、デバイス上の全プレイヤーに対して、同じレベルがロック解除されます。 LevelTracker構造体は「どのレベルがロック解除されたか」を追跡するために、タイプ・プロパティとタイプ・メソッドを使用します。 また、それぞれのプレーヤーの「現在レベル」も追跡します。

```Swift
struct LevelTracker {
    static var highestUnlockedLevel = 1
    var currentLevel = 1

    static func unlock(_ level: Int) {
        if level > highestUnlockedLevel { highestUnlockedLevel = level }
    }

    static func isUnlocked(_ level: Int) -> Bool {
        return level <= highestUnlockedLevel
    }

    @discardableResult
    mutating func advance(to level: Int) -> Bool {
        if LevelTracker.isUnlocked(level) {
            currentLevel = level
            return true
        } else {
            return false
        }
    }
}
```

この構造体は、プレイヤーによって「解除された最高レベル」をタイプ・プロパティの変数highestUnlockedLevelに保持します。 

さらに、「解除された最高レベル」を操作する2つのタイプ・メソッドを定義します。 ひとつめは、unlock(_:)メソッドです。 このタイプ・メソッドは、新しいレベルが解除されるたびに、「解除された最高レベル」を更新します。 ふたつめはisUnlocked(_:)メソッドで、あるレベルが「既に解除済み」だった場合にtrueを返します。 これらのタイプ・メソッドでは、LevelTracker.highestUnlockedLevelのように「属する型」を明記していません。 highestUnlockedLevelと記述するだけで、参照できていることに注目してください。 

また、この構造体は、タイプ・プロパティとタイプ・メソッドに加えて、「個々のプレイヤーがどれくらいゲームを進めたか」を追跡します。 インスタンス・プロパティの変数currentLevelに、個々のプレイヤーが「進行しているレベル」を保持します。 

最後に、currentLevelプロパティを便利に扱うためのadvance(to:)メソッドを定義します。 「進行中のレベル」を更新する前に、このメソッドが「新たなレベルが解除済みかどうか」を確認します。 そして、「進行中のレベル」に「新たなレベルを設定したかどうか」を示す真偽値を返します。 なお、advance(to:)メソッドを呼び出した結果、不要であれば「返り値を無視」しても構いません。 したがって、このメソッドは@discardableResult属性で装飾します。 この属性の詳細については、属性を参照してください。 

次の例は、ゲームを遊ぶプレイヤーをモデル化したクラスを定義します。 このクラスでは、「プレイヤーごとの進行」を追跡および更新するためにLevelTracker構造体を使用します。

```Swift
class Player {
    var tracker = LevelTracker()
    let playerName: String
    func complete(level: Int) {
        LevelTracker.unlock(level + 1)
        tracker.advance(to: level + 1)
    }
    init(name: String) {
        playerName = name
    }
}
```

最初に、「プレイヤーごとの進行状況」を追跡するために、LevelTracker型インスタンスを新たに作成します。 次に、レベルを完了した際に呼び出すcomplete(level:)メソッドを定義します。 これは、全プレイヤーに対する「新たなレベルの解除」とプレイヤーごとの「進行状況の更新」を行います。 ここで、advance(to:)メソッドは直前のunlock(_:)メソッドによって、そのレベルが解除済みであることが自明です。 したがって、advance(to:)メソッドの返り値は無視します。 

次の例は、プレイヤーのインスタンスを新たに作成し、レベル1を完了します。

```Swift
var player = Player(name: "Argyrios")
player.complete(level: 1)
print("highest unlocked level is now \(LevelTracker.highestUnlockedLevel)")
// Prints "highest unlocked level is now 2"
```

レベル1を完了したところで、「解除された最高レベル」をコンソール出力して「レベル2が解除された」ことを確認します。

次に、二人目のプレーヤーを作成して、「まだロックが解除されていないレベル6」に進行させます。

```Swift
player = Player(name: "Beto")
if player.tracker.advance(to: 6) {
    print("player is now on level 6")
} else {
    print("level 6 hasn't yet been unlocked")
}
// Prints "level 6 hasn't yet been unlocked"
```

advance(to:)メソッドの返り値に基づいて、状況を判断します。 「レベル6はロックが解除されていない」ので、このプレイヤーは進行できません。