# メソッド
_Methods_

「何かしらの型」に属している関数を メソッド といいます。 メソッドは、タスクや機能をカプセル化します。 クラス、構造体、列挙型には、作成したインスタンスを操作する「インスタンス・メソッド」を定義できます。 さらに、型自体に属する「タイプ・メソッド」も定義できます。 なお、タイプ・メソッドは、Objective-Cにおけるクラス・メソッドと似ています。 

Swiftが「構造体と列挙型にメソッドを定義できる」ことは、C言語およびObjective-Cとの大きな違いです。 Objective-Cでメソッドを定義できるのは、クラスだけです。 Swiftならクラス、構造体、列挙型のどれにでも柔軟にメソッドを定義できます。

# インスタンスメソッド
_Instance Methods_

クラス、構造体、列挙型の「インスタンスに属する関数」を インスタンス・メソッド といいます。 インスタンスを扱うために、「プロパティ値を変更する方法」や「インスタンスの役割を果たす機能」を提供します。 関数で説明されているように、インスタンス・メソッドの構文は「関数とまったく同じ」です。 

インスタンス・メソッドは、属している型のボディ{}に記述します。 また、属している型にある「すべてのメソッドとプロパティ」を暗黙的に参照できます。 インスタンス・メソッドを呼び出せるのは、属している型から作成したインスタンスだけです。 インスタンスを作成せずに、インスタンス・メソッドを呼び出すことはできません。 

次の例は、インスタンス・メソッドを呼び出して「数をカウントする」クラスを定義します。 まず、カウントした数を追跡する変数として、countプロパティを宣言します。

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

このクラスには、3つのインスタンス・メソッドがあります。

最初のincrement()メソッドは、1つだけカウントします。
次のincrement(by:)メソッドは、指定された数だけカウントします。
最後のreset()メソッドは、それまでのカウントを0にリセットします。


インスタンス・メソッドは、プロパティと同じようにドット・シンタックスで呼び出します。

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

インスタンスを作成した後、最初にincrement()メソッドを呼び出すと、countプロパティは1になります。 次に、increment(by:)メソッドに5を指定して呼び出します。 この時点で、countプロパティは6になります。 最後に、カウントした数をゼロにリセットします。 

関数の定義において、パラメータには「呼び出すときに使用する引数ラベル」と「ボディで使用する名前」を指定できます。 詳しくは、関数の引数ラベルとパラメータ名で説明されています。 メソッドは単に「型に属している関数」のことなので、パラメータについても「関数と同じ」です。

## The self Property

型のインスタンスには常に、selfプロパティが暗黙的に存在しています。 selfプロパティとは、「インスタンスそのもの」です。 型に定義するインスタンス・メソッド内でselfプロパティを呼び出すと、「自身のインスタンス」を参照できます。 

以前のincrement()メソッドは、実際にはselfプロパティを参照しています。

```Swift
func increment() {
    self.count += 1
}
```

実際には、selfを何度も記述する必要はありません。 self.を明示せずにプロパティやメソッドを使用すると、「自身のインスタンス」のプロパティやメソッドが参照されます。 したがって、Counterクラスのインスタンス・メソッドはselfを省略できます。 

ただし、「インスタンス・メソッドのパラメータ名」がその「インスタンスのプロパティ名」と同じ場合は、注意してください。 その状況では、パラメータ名が優先されます。 プロパティを参照するには、selfプロパティを使用して限定する必要があります。 参照先を限定することで、「インスタンスのプロパティ名」と「メソッドのパラメータ名」を区別します。 

次の例は、「メンバーのプロパティ名」と「メソッドのパラメータ名」が重複する構造体を定義します。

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

平面座標における点をモデル化するこの構造体には、変数プロパティとしてxとyがあります。 メソッドでは、「自身のインスタンスが示す点のx座標」が「引数として受け取ったx座標」よりも大きいか判断します。 ここで、プロパティもパラメータも名前がxなので、selftプロパティを使って曖昧さを解消します。 selfを付けなかった場合、どちらのxも「引数として受け取ったx」を参照してしまいます。

座標点(4.0, 5.0)のインスタンスを作成して、「x座標が1.0より右側にあるか」を調べます。

## Modifying Value Types from Within Instance Methods

構造体と列挙型は、値型データです。 原則として、値型データのプロパティは、インスタンス・メソッドからその値を変更できません。 

ただし、「値型データのプロパティ値」をメソッドから変更したい場合は、「自身の変更」を許可する必要があります。 「自身の変更」を許可したメソッドが更新した「プロパティの値」は、メソッド終了後にインスタンスに書き込まれます。 また、「自身の変更」を許可したメソッドは、「新たに作成したインスタンス」でselfプロパティを更新することもできます。 この「新しいインスタンス」は、メソッド終了後に「既存のインスタンス」と置き換えられます。 

メソッドに「自身の変更」を許可するには、メソッドの先頭をmutatingキーワードでマークします。

次の例は、平面座標における点をモデル化した構造体を定義します。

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

インスタンスが示す座標点を移動するため、メソッドに「自身の変更」を許可します。 このメソッドは、「新しい座標点」を返すのではなく、「インスタンス自身の座標点」を変更します。 mutatingキーワードがマークされているので、メソッドからプロパティを変更できます。 

ただし、構造体インスタンスが定数に割り当てられている場合、mutationgメソッドは呼び出せません。 定数の構造体インスタンスは、そのプロパティが変数でも変更できないからです。 詳しくは、定数の構造体インスタンスの格納プロパティで説明されています。

次の例は、定数の座標点インスタンスからmutationgメソッドを呼び出します。 これは無効なコードなので、コンパイルエラーを引き起こします。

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