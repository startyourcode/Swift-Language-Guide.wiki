# Opaque and Boxed Types
_不明瞭型と囲み型_

値の型について、その実装を隠蔽する方法。

値の型情報を隠すために、Swiftは2つの方法を提供する。
不明瞭型（Opaque Type）と囲み型（Boxed Type）。 
型情報を隠蔽することで、「返り値のデータ型」を気にすることなくモジュールを利用できる。

返り値が不明瞭型の関数またはメソッドは、その返り値の型情報を隠蔽する。
不明瞭型を返す関数では「返り値に具体的な型を指定する」のではなく、その型が「どのプロトコルに適合しているか」を記述する。 
不明瞭型自体は「値の具体的な型」を認識している（コンパイラは型情報にアクセスできるが、モジュールのクライアントはアクセスできない）。

囲みプロトコル型は指定のプロトコルに準拠していれば、どんな型のインスタンスでも格納できる。
囲み型プロトコル型は「それがどんな型なのか」を認識しない。
つまり、「値がどんな型なのか」は実行時までわからないし、また、保持する値の型は実行中に変わるかもしれない。

# The Problem That Opaque Types Solve
_不明瞭型が解決できること_

ここでは例として、「ASCIIアートを描画するモジュール」の作成する。
モジュールの基本用途は、文字列で表現された「ASCIIアートの基本的な図形」を返す`draw()`関数。
この`draw()`関数は`Shape`プロトコルの要件になっている。

```swift:ASCIIアートのモジュール
// +++ モジュール側 +++
// Shapeプロトコルに適合する型は、図形であることを保証する
protocol Shape {
    func draw() -> String
}

// 三角形をモデル化した構造体
// draw()メソッドを実装しているので、型はShapeプロトコルに適合している
struct Triangle: Shape {
    var size: Int
    func draw() -> String {
       var result: [String] = []
       for length in 1...size {
           result.append(String(repeating: "*", count: length))
       }
       return result.joined(separator: "\n")
    }
}

// +++ モジュールを利用するコード +++
// smallTriangle is type of `Triangle`
let smallTriangle = Triangle(size: 3)
print(smallTriangle.draw())
// *
// **
// ***
```

以下のコードが示すように、実装にジェネリクスを利用すれば、どんな図形でも垂直に反転させることができる。
しかし、この手法には重大な制限がある。
反転した結果、それを作成するために使用した図形のジェネリック型が丸見えになっている。

```swift:
// +++ モジュール側 +++
// ジェネリクスで実装された、図形の反転
// Shapeプロトコルに準拠していれば、どんな図形でも反転できるジェネリック型
struct FlippedShape<T: Shape>: Shape {
    var shape: T
    func draw() -> String {
        let lines = shape.draw().split(separator: "\n")
        return lines.reversed().joined(separator: "\n")
    }
}

// +++ ジュールを利用するコード +++
// flippedTriangle is type of FrippedShape<Triangle>
// 型パラメータを見ると、モジュールの呼び出し側から「元の図形が`Triangle`だった」ことがわかる
let flippedTriangle = FlippedShape(shape: smallTriangle)
print(flippedTriangle.draw())
// ***
// **
// *
```

例えは、以下のコードで定義している`JoinedShape<T：Shape、U：Shape>`型は、2つの図形を垂直に合体する。
この実装で「反転した三角形」を「別の三角形」と結合すると、返り値の型は`JoinedShape<Triangle, FlippedShape<Triangle>>`になる。

```swift:
// 図形の合体をモデル化した構造体
// Shapeプロトコルに適合した図形なら、どんな図形でも合体できるジェネリック型
struct JoinedShape<T: Shape, U: Shape>: Shape {
    var top: T
    var bottom: U
    func draw() -> String {
       return top.draw() + "\n" + bottom.draw()
    }
}

// +++++ モジュールを利用するコード +++++
// 定数joinedTrianglesはJoinedShape<Triangle, FlippedShape<Triangle>>型
// 型パラメータを見ると、モジュールの呼び出し側から「三角形と反転三角形を合体した」ことがわかる
let joinedTriangles = JoinedShape(top: smallTriangle, bottom: flippedTriangle)
print(joinedTriangles.draw())
// *
// **
// ***
// ***
// **
// *
```

作成された図形の型が公開されていると、モジュールの利用者はその図形を扱う際に「それがどんな型だったか」を正確に意識する必要がある。
返り値型が丸見えだと、ASCIIアートのモジュールの公開すべきではない型が外部に漏洩する。
モジュール内のコードは、さまざまな方法で同じ図形を構築できる方が良い。
一方で、モジュール外のコードが図形を扱うにあたっては、図形の詳細な型情報を意識させたくない。
`JoinedShape`型や`FlippedShape`型は「元になった図形」をラップしているに過ぎない。
このようなラッパー型はモジュールのユーザーにとって重要ではないので、公開されるべきではない。
モジュールが公開するインターフェイスは「図形の結合や反転などの操作」で構成することにして、操作結果は「新しい`Shape`値を返す」のが良い。

# Returning an Opaque Type
_不明瞭型を返す_

不明瞭型は「逆のジェネリック型」と考えることができる。
ジェネリック関数の呼び出す際は、そのパラメータが「どんな型であるか」を意識せずに値を指定でき、実装から抽象化した方法で値を返すことができる。
例えば、次の`max(_:_:)`関数はジェネリクスを利用しているので、「パラメータと返り値がどんな型になるか」は呼び出し側のコード次第ということ。

```swift:max(_:_:)関数の宣言
func max<T>(_ x: T, _ y: T) -> T where T: Comparable { ... }
```

`max(_:_:)`関数を呼び出す時に指定する`x`と`y`の値によって、`T`の具体的な型が決まる。
`x`と`y`を指定する際は、「`Comparable`プロトコルに適合した型」ならどんな値でも使用できる。
`max(_:_:)`関数の実装はジェネリクスを利用しているので、呼び出し側がどんな型を指定しても問題ない。
ただし、`max(_:_:)`の実装で使用できる機能は、`Comparable`型が共用するものに限られる。

不明瞭型の値を返す関数では、これらの役割は反対になる。
不明瞭型を使用すると、関数の実装は「呼び出し側から抽象化された方法」で返り値の型を宣言できる。
たとえば、次の例の`makeTrapezoid()`関数は「3つの図形を合体した台形」を返すが、その図形の基となった型を公開しない。

```swift:
// モジュールのコード
// 正方形をモデル化
struct Square: Shape {
    var size: Int
    func draw() -> String {
        let line = String(repeating: "*", count: size)
        let result = Array<String>(repeating: line, count: size)
        return result.joined(separator: "\n")
    }
}

// 台形を作成するための、不明瞭型を返す関数
// 三角形、正方形、反転の三角形を垂直に合体する操作
// いくつかのShapeな図形をラップしている
func makeTrapezoid() -> some Shape {
    let top = Triangle(size: 2)
    let middle = Square(size: 2)
    let bottom = FlippedShape(shape: top)
    let trapezoid = JoinedShape(
        top: top,
        bottom: JoinedShape(top: middle, bottom: bottom)
    )
    return trapezoid
}

// +++++ モジュールを利用するコード +++++
// trapezoid is type of some Shape
// モジュールの利用者は、この台形が「3つの図形が合体した結果」だとわからない。
let trapezoid = makeTrapezoid()
print(trapezoid.draw())
// *
// **
// **
// **
// **
// *
```

`makeTrapezoid()`関数は返り値の型を`some Shape`として宣言している。
こうすることで、関数に具体的な返り値型を宣言することなく、「`Shape`プロトコルに適合した型の値」を返す。
このような方法で`makeTrapezoid()`を書くと、作られた図形の「具体的な型情報」を隠蔽しつつ、モジュールの基本用途である「図形を返す」ことが可能になる。
`makeTrapezoid()`関数は台形を作成するために、2つの三角形と正方形を使用した。
この関数は、返り値型の宣言を変更することなく、他のさまざまな方法で台形を描画するように書き換えできる。

この例は、不明瞭な返り値型が「逆ジェネリクスといえる」ことを強調している。
`makeTrapezoid()`関数が「`Shape`プロトコルに適合していれば、どんな型の値でも返すことができる」のは、ジェネリック関数の呼び出しコードでパラメータを指定するのと似ている（例えば、`max(_:_:)`関数を呼び出す際は、`Comparable`ならどんな型の値でも指定できる）。
`makeTrapezoid()`関数が返す「何かしらの`Shape`値」を呼び出し側で処理するには、関数を呼び出す際に「ジェネリック関数の実装のようにジェネリクスを利用した方法」で記述する必要がある。

以下の例では、不明瞭な返り値型とジェネリクスを組み合わせるて利用する。
`flip(_:)`関数と`join(_:_:)`関数は、いずれも「`Shape`プロトコルに適合した何らかの型」の値を返す。

```swift:
// ある図形の反転操作を行う、不明瞭な値（some Shape型）を返す関数
// FlippedShape(_:)型を不明瞭型でラップしただけ
func flip<T: Shape>(_ shape: T) -> some Shape {
    // FlippedShape<T>値を返すが、呼び出し側にはsome Shapeに見える
    return FlippedShape(shape: shape)
}

// 2つの図形の合体操作を行う、不明瞭な値（some Shape型）を返す関数
// JoinShape(_:_:)型を不明瞭型でラップしただけ
func join<T: Shape, U: Shape>(_ top: T, _ bottom: U) -> some Shape {
    // JoinedShape<T, U>値を返すが、呼び出し側にはsome Shapeに見える
    return JoinedShape(top: top, bottom: bottom)
}

// 定数opaqueJoinedTrianglesはsome Shape型
// 本当は、JoinedShape<Triangle, FlippedShape<Triangle>>型
let opaqueJoinedTriangles = join(smallTriangle, flip(smallTriangle))
print(opaqueJoinedTriangles.draw())
// *
// **
// ***
// ***
// **
// *
```

定数`opaqueJoinedTriangles`は、この章の[不明瞭型が解決できること](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/opaquetypes#The-Problem-That-Opaque-Types-Solve)セクションでジェネリクスの例に挙げた定数`joinedTriangles`と同じ図形。
ただし、`flip(_:)`関数と`join(_:_:)`関数が「図形操作のジェネリック関数が返す値」を不明瞭型でラップし、それらの型情報を隠蔽している点が異なる。
`flip(_:)`と`join(_:_:)`はジェネリック関数。
どちらの関数もジェネリック型をラップしているので、関数の型パラメータは`FlipperdShape`型と`JoinedShape`型に必要な型情報を渡すことができる。

なお、「不明瞭型の値を返す関数」に複数の`return`ステートメントがある場合、それらが返す値は「型をすべて同じにする」必要がある。
ジェネリック関数の場合、その返り値型はジェネリクスの型パラメータを使用できるが、それでも共通の型でなければならない。
次の例では、正方形の特殊条件を含んだ、図形を反転する関数の無効なバージョンを示す。

```swift:不明瞭型を返す関数の無効なバージョン
// 関数の返り値型が一致していないので無効
func invalidFlip<T: Shape>(_ shape: T) -> some Shape {
    // 正方形は反転しても無意味なので、そのまま返す
    if shape is Square {        
        return shape // Error: 返り値型（Square型）が他のreturnと一致しない
    }
    return FlippedShape(shape: shape) // Error: 返り値型（FlippedShape型）が他のreturnと一致しない
}
```

仮に、この関数を呼び出して`Square`値を渡すと、関数は`Square`型の値をそのまま返すことになる。
それ以外の場合、`FlippedShape`型の値を返すことになる。
これは「関数は共通の型の値を返す」という要件に違反しているため、`invalidFlip(_:)`関数は不正なコードとみなされる。
`invalidFlip(_:)`関数を修正する方法のひとつは、正方形の特殊条件を`FlippedShape`型の実装に移動すること。
そうすれば、`invalidFlip(_:)`関数は常に`FlippedShape`値を返すことができるようになる。

```swift:
// 作成するインスタンスは常にFlippedShape型
struct FlippedShape<T: Shape>: Shape {
    var shape: T
    func draw() -> String {
        if shape is Square { return shape.draw() }  // 移動してきた、正方形の特殊条件
        let lines = shape.draw().split(separator: "\n")
        return lines.reversed().joined(separator: "\n")
    }
}
```

「常に単一の型を返す」という要件は、不明瞭型の返り値におけるジェネリクスの使用を禁止するものではない。
次に示すのは、返り値の基礎となる型に型パラメータを組み込む関数の例。

```swift:
// 指定の回数だけ、図形を並べる
// 「Collectionに適合した何らかの型」の値を返す
func `repeat`<T: Shape>(shape: T, count: Int) -> some Collection {
    return Array<T>(repeating: shape, count: count)     // 返り値にジェネリクスのTを使用できる
}
```

`repeat(shape:count:)`関数が返す値は、基礎となる`T`によって異なる。
渡された図形の型`T`が何であれ、`repeat(shape:count:)`関数は「その図形の配列」を作成して返す。
そういうわけで返り値は常に`[T]`型になるので、不明瞭型の値を返す関数は「常に単一の型を返す」という要件を満たしている。

# Boxed Protocol Types
_Boxedプロトコル型_

A boxed protocol type is also sometimes called an existential type, which comes from the phrase “there exists a type T such that T conforms to the protocol”. To make a boxed protocol type, write any before the name of a protocol. Here’s an example:

```swift:
struct VerticalShapes: Shape {
    var shapes: [any Shape]
    func draw() -> String {
        return shapes.map { $0.draw() }.joined(separator: "\n\n")
    }
}

let largeTriangle = Triangle(size: 5)
let largeSquare = Square(size: 5)
let vertical = VerticalShapes(shapes: [largeTriangle, largeSquare])
print(vertical.draw())
```

In the example above, `VerticalShapes` declares the type of shapes as `[any Shape]` — an array of boxed `Shape` elements. Each element in the array can be a different type, and each of those types must conform to the `Shape` protocol. To support this runtime flexibility, Swift adds a level of indirection when necessary — this indirection is called a box, and it has a performance cost.

Within the `VerticalShapes` type, the code can use methods, properties, and subscripts that are required by the `Shape` protocol. For example, the `draw()` method of `VerticalShapes` calls the `draw()` method on each element of the array. This method is available because Shape requires a `draw()` method. In contrast, trying to access the `size` property of the triangle, or any other properties or methods that aren’t required by `Shape`, produces an error.

Contrast the three types you could use for shapes:

- Using generics, by writing `struct VerticalShapes<S: Shape>` and `var shapes: [S]`, makes an array whose elements are some specific shape type, and where the identity of that specific type is visible to any code that interacts with the array.

- Using an opaque type, by writing `var shapes: [some Shape]`, makes an array whose elements are some specific shape type, and where that specific type’s identity is hidden.

- Using a boxed protocol type, by writing `var shapes: [any Shape]`, makes an array that can store elements of different types, and where those types’ identities are hidden.

In this case, a boxed protocol type is the only approach that lets callers of `VerticalShapes` mix different kinds of shapes together.

You can use an as cast when you know the underlying type of a boxed value. For example:

```swift:
if let downcastTriangle = vertical.shapes[0] as? Triangle {
    print(downcastTriangle.size)
}
// Prints "5"
```
For more information, see [Downcasting]().

# Differences Between Opaque Types and Boxed Protocol Types
_不明瞭型とBoxedプロトコル型の違い_

Returning an opaque type looks very similar to using a boxed protocol type as the return type of a function, but these two kinds of return type differ in whether they preserve type identity. An opaque type refers to one specific type, although the caller of the function isn’t able to see which type; a boxed protocol type can refer to any type that conforms to the protocol. Generally speaking, boxed protocol types give you more flexibility about the underlying types of the values they store, and opaque types let you make stronger guarantees about those underlying types.

For example, here’s a version of `flip(_:)` that uses a boxed protocol type as its return type instead of an opaque return type:

```swift:
func protoFlip<T: Shape>(_ shape: T) -> Shape {
    return FlippedShape(shape: shape)
}
```

This version of `protoFlip(_:)` has the same body as `flip(_:)`, and it always returns a value of the same type. Unlike `flip(_:)`, the value that `protoFlip(_:)` returns isn’t required to always have the same type — it just has to conform to the Shape protocol. Put another way, `protoFlip(_:)` makes a much looser API contract with its caller than `flip(_:)` makes. It reserves the flexibility to return values of multiple types:

```swift:
func protoFlip<T: Shape>(_ shape: T) -> Shape {
    if shape is Square {
        return shape
    }


    return FlippedShape(shape: shape)
}
```

The revised version of the code returns an instance of Square or an instance of `FlippedShape`, depending on what shape is passed in. Two flipped shapes returned by this function might have completely different types. Other valid versions of this function could return values of different types when flipping multiple instances of the same shape. The less specific return type information from `protoFlip(_:)` means that many operations that depend on type information aren’t available on the returned value. For example, it’s not possible to write an `==` operator comparing results returned by this function.

```swift:
let protoFlippedTriangle = protoFlip(smallTriangle)
let sameThing = protoFlip(smallTriangle)
protoFlippedTriangle == sameThing  // Error
```

The error on the last line of the example occurs for several reasons. The immediate issue is that the Shape doesn’t include an `==` operator as part of its protocol requirements. If you try adding one, the next issue you’ll encounter is that the `==` operator needs to know the types of its left-hand and right-hand arguments. This sort of operator usually takes arguments of type `Self`, matching whatever concrete type adopts the protocol, but adding a `Self` requirement to the protocol doesn’t allow for the type erasure that happens when you use the protocol as a type.

Using a boxed protocol type as the return type for a function gives you the flexibility to return any type that conforms to the protocol. However, the cost of that flexibility is that some operations aren’t possible on the returned values. The example shows how the `==` operator isn’t available — it depends on specific type information that isn’t preserved by using a boxed protocol type.

Another problem with this approach is that the shape transformations don’t nest. The result of flipping a triangle is a value of type `Shape`, and the `protoFlip(_:)` function takes an argument of some type that conforms to the `Shape` protocol. However, a value of a boxed protocol type doesn’t conform to that protocol; the value returned by `protoFlip(_:)` doesn’t conform to `Shape`. This means code like `protoFlip(protoFlip(smallTriangle))` that applies multiple transformations is invalid because the flipped shape isn’t a valid argument to `protoFlip(_:)`.

In contrast, opaque types preserve the identity of the underlying type. Swift can infer associated types, which lets you use an opaque return value in places where a boxed protocol type can’t be used as a return value. For example, here’s a version of the `Container` protocol from [Generics]():

```swift:
protocol Container {
    associatedtype Item
    var count: Int { get }
    subscript(i: Int) -> Item { get }
}
extension Array: Container { }
```

You can’t use `Container` as the return type of a function because that protocol has an associated type. You also can’t use it as constraint in a generic return type because there isn’t enough information outside the function body to infer what the generic type needs to be.

```swift:
// Error: Protocol with associated types can't be used as a return type.
func makeProtocolContainer<T>(item: T) -> Container {
    return [item]
}

// Error: Not enough information to infer C.
func makeProtocolContainer<T, C: Container>(item: T) -> C {
    return [item]
}
```

Using the opaque type some `Container` as a return type expresses the desired API contract — the function returns a container, but declines to specify the container’s type:

```swift:
func makeOpaqueContainer<T>(item: T) -> some Container {
    return [item]
}
let opaqueContainer = makeOpaqueContainer(item: 12)
let twelve = opaqueContainer[0]
print(type(of: twelve))
// Prints "Int"
```

The type of `twelve` is inferred to be `Int`, which illustrates the fact that type inference works with opaque types. In the implementation of `makeOpaqueContainer(item:)`, the underlying type of the opaque container is `[T]`. In this case, T is `Int`, so the return value is an array of integers and the `Item` associated type is inferred to be `Int`. The subscript on `Container` returns `Item`, which means that the type of `twelve` is also inferred to be `Int`.