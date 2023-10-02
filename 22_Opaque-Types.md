# Opaque and Boxed Types
_不明瞭型と囲み型_

値の型について、その実装を隠蔽する方法。

値の型情報を隠すために、Swiftは2つの方法を提供する。
不明瞭型（Opaque Type）と囲み型（Boxed Type）。 
型情報を隠蔽することで、「返り値がどんな型であるか」を知らなくてもモジュールを利用できるようになる。

返り値が不明瞭型の関数またはメソッドは、その返り値の型情報を隠蔽する。
関数の返り値の型として具体的な型を提供する代わりに、準拠しているプロトコルの観点から返り値を記述する。 
不明瞭型は「その型が何か」を認識している（コンパイラは型情報にアクセスできるが、モジュールのクライアントはアクセスできない）。

囲みプロトコル型は指定のプロトコルに準拠していれば、どんな型のインスタンスでも格納できる。
囲み型プロトコル型は「それがどんな型なのか」を認識しない。
つまり、「値がどんな型なのか」は実行時までわからないし、また、保持する値の型は実行中に変わるかもしれない。

# The Problem That Opaque Types Solve
_不明瞭型が解決できること_

ここでは例として、「ASCIIアートを描画するモジュール」の作成する。
`draw()`関数は、文字列で表現された「ASCIIアートの基本的な図形」を返す。
この`draw()`関数は`Shape`プロトコルの要件になっている。

```swift:
// Shapeプロトコルに適合するには、draw()メソッドを実装する必要がある
protocol Shape {
    func draw() -> String
}

// 三角形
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

// 小さな三角形のASCIIアート
let smallTriangle = Triangle(size: 3)
print(smallTriangle.draw())
// *
// **
// ***
```

以下のコードが示すように、実装にジェネリクスを利用すれば、図形を垂直に反転させることもできる。
しかし、この手法には重大な制限がある。
反転した結果は、それを作成するために使用されたジェネリック型が丸見えになっている。

```swift:
// ジェネリクスで実装された、図形の反転
// Shapeプロトコルに準拠していれば、どんな図形でも反転できる
struct FlippedShape<T: Shape>: Shape {
    var shape: T
    func draw() -> String {
        let lines = shape.draw().split(separator: "\n")
        return lines.reversed().joined(separator: "\n")
    }
}

let flippedTriangle = FlippedShape(shape: smallTriangle)
print(flippedTriangle.draw())
// ***
// **
// *
```

例えは、以下のコードで定義している`JoinedShape<T：Shape、U：Shape>`型は、2つの図形を垂直に結合する。
この実装で「反転した三角形」を「別の三角形」と結合すると、返り値の型は`JoinedShape<FlippedShape<Triangle>, Triangle>`になる。

```swift:
// 図形と図形を結合する
// ただし、それぞれの図形はShapeプロトコルに適合していること
struct JoinedShape<T: Shape, U: Shape>: Shape {
    var top: T
    var bottom: U
    func draw() -> String {
       return top.draw() + "\n" + bottom.draw()
    }
}

// 定数joinedTrianglesは、JoinedShape<FlippedShape<Triangle>, Triangle>型だと分かる
let joinedTriangles = JoinedShape(top: smallTriangle, bottom: flippedTriangle)
print(joinedTriangles.draw())
// *
// **
// ***
// ***
// **
// *
```

図形の作成に関する詳細情報を公開すると、返り値の型を正確に指定する必要があるため、ASCIIアートモジュールのインターフェイスの公開すべきではない型がリークされてしまうかもしれない。
モジュール内のコードは、さまざまな方法で同じ図形を構築する可能性があり、図形を使用するモジュール外のコードは、変換に関する実装の詳細を説明する必要はない。
`JoinedShape`型や`FlippedShape`型はラッパーに過ぎず、モジュールのユーザーにとって重要ではないので、表示されるべきではない。
モジュールの公開インターフェイスは「図形の結合や反転などの操作」で構成され、それらの操作をした結果は新しい`Shape`値を返す。

# Returning an Opaque Type
_不明瞭型を返す_

不明瞭型は「ジェネリック型の反対」と考えることができる。
ジェネリック型を使った関数の呼び出しコードでは「それがどんな型であるか」を意識せずに、関数のパラメータを選択して値を返すことができる。
例えば、次の`max(_:_:)`関数はジェネリクスを利用しているので、「パラメータと返り値がどんな型になるか」は呼び出し側のコード次第ということ。

```swift:
func max<T>(_ x: T, _ y: T) -> T where T: Comparable { ... }
```

`max(_:_:)`関数を呼び出す時に指定する`x`と`y`の値によって、`T`の具体的な型が決まる。
`x`と`y`を指定する際は、「`Comparable`プロトコルに適合した型」ならどんな値でも使用できる。
`max(_:_:)`関数の実装はジェネリクスを利用しているので、呼び出し側がどんな型を指定しても問題ない。
ただし、`max(_:_:)`の実装で使用できるのは、すべての`Comparable`型が共有する機能のみ。

不明瞭型の値を返す関数では、これらの役割は反対になる。
不明瞭型を使用すると、関数の実装は「呼び出し側から抽象化された方法」で返り値の型を宣言できる。
たとえば、次の例の`makeTrapezoid()`関数は台形の図形を返すが、その図形の基となった型を公開しない。

```swift:
// 正方形をモデル化
struct Square: Shape {
    var size: Int
    func draw() -> String {
        let line = String(repeating: "*", count: size)
        let result = Array<String>(repeating: line, count: size)
        return result.joined(separator: "\n")
    }
}

// 台形を返すが、返り値は不明瞭型
func makeTrapezoid() -> some Shape {
    // 三角形、正方形、反転の三角形を垂直に結合
    let top = Triangle(size: 2)
    let middle = Square(size: 2)
    let bottom = FlippedShape(shape: top)
    let trapezoid = JoinedShape(
        top: top,
        bottom: JoinedShape(top: middle, bottom: bottom)
    )
    return trapezoid
}
let trapezoid = makeTrapezoid()
print(trapezoid.draw())
// *
// **
// **
// **
// **
// *
```

The `makeTrapezoid()` function in this example declares its return type as some `Shape`; as a result, the function returns a value of some given type that conforms to the `Shape` protocol, without specifying any particular concrete type. 
Writing `makeTrapezoid()` this way lets it express the fundamental aspect of its public interface — the value it returns is a shape — without making the specific types that the shape is made from a part of its public interface. 
This implementation uses two triangles and a square, but the function could be rewritten to draw a trapezoid in a variety of other ways without changing its return type.

This example highlights the way that an opaque return type is like the reverse of a generic type. The code inside `makeTrapezoid()` can return any type it needs to, as long as that type conforms to the `Shape` protocol, like the calling code does for a generic function. The code that calls the function needs to be written in a general way, like the implementation of a generic function, so that it can work with any `Shape` value that’s returned by `makeTrapezoid()`.

You can also combine opaque return types with generics. The functions in the following code both return a value of some type that conforms to the `Shape` protocol.

この例の`makeTrapezoid()`関数は、その返り値の型を`some Shape`として宣言している。
その結果、関数は具体的な型を指定することなく、「`Shape`プロトコルに適合した型の値」を返す。
このような方法で`makeTrapezoid()`を書くと、公開インターフェイスから作られた特定の図形の型を隠蔽したまま、「図形を返す」という公開インターフェイスの基本的な側面を表現できる。
この実装では2つの三角形と正方形を使用するが、関数は返り値の型を変更することなく、他のさまざまな方法で台形を描画するように書き換えることができる。

上の例は、不明瞭な返り値型が「ジェネリクスの反対のようなものである」ことを強調している。
ジェネリック関数を呼び出すコードのように、`makeTrapezoid()`関数のボディでは、その型が`Shape`プロトコルに適合している限り、どんな型の値でも返すことができる。
`makeTrapezoid()`関数が返す任意の`Shape`値を処理するには、この関数の呼び出しコードを「ジェネリック関数の実装のようにジェネリクスを利用した方法」で記述する必要がある。

不明瞭な返り値型とジェネリクスを組み合わせることもできる。
次の`join(_:_:)`関数は「`Shape`プロトコルに適合した何らかの型」の値を返す。

```swift:
// FlippedShape(_:)型を不明瞭型でラップしただけ
func flip<T: Shape>(_ shape: T) -> some Shape {
    return FlippedShape(shape: shape)
}

// JoinShape(_:_:)型を不明瞭型でラップしただけ
func join<T: Shape, U: Shape>(_ top: T, _ bottom: U) -> some Shape {
    return　JoinedShape(top: top, bottom: bottom)
}

// 定数opaqueJoinedTrianglesの型は不明瞭
let opaqueJoinedTriangles = join(smallTriangle, flip(smallTriangle))
print(opaqueJoinedTriangles.draw())
// *
// **
// ***
// ***
// **
// *
```

The value of `opaqueJoinedTriangles` in this example is the same as joinedTriangles in the generics example in the [The Problem That Opaque Types Solve]() section earlier in this chapter. 
However, unlike the value in that example, `flip(_:)` and `join(_:_:)` wrap the underlying types that the generic shape operations return in an opaque return type, which prevents those types from being visible. 
Both functions are generic because the types they rely on are generic, and the type parameters to the function pass along the type information needed by `FlippedShape` and `JoinedShape`.

If a function with an opaque return type returns from multiple places, all of the possible return values must have the same type. For a generic function, that return type can use the function’s generic type parameters, but it must still be a single type. For example, here’s an invalid version of the shape-flipping function that includes a special case for squares:

この例の`opaqueJoinedTriangles`の値は、この章の前半の[不明瞭型が解決できること]()セクションのジェネリック例の`joinedTriangles`と同じ。
ただし、その例の値とは異なり、`flip(_:)`と`join(_:_:)`は、ジェネリックな図形操作が返す基礎となる型を不明瞭な返り値型でラップし、それらの型が表示されないようにする。
`flip(_:)`と`join(_:_:)`はジェネリック関数。
依存する型はジェネリックであり、関数への型パラメータは`FlipperdShape`と`JoinedShape`に必要な型情報を渡すため、両方の関数はジェネリック。

返り値が不明瞭な型の関数が複数の場所から戻る場合、可能な返り値はすべて同じ型であること。
ジェネリック関数の場合、その返り値型は関数のジェネリック型パラメータを使用できるが、それでも単一の型でなければならない。
次に示す例は、正方形の特別なケースを含む図形を反転する関数の無効なバージョン。

```swift:
func invalidFlip<T: Shape>(_ shape: T) -> some Shape {
    if shape is Square {
        return shape // Error: 返り値型が一致しない
    }
    return FlippedShape(shape: shape) // Error: 返り値型が一致しない
}
```

If you call this function with a `Square`, it returns a `Square`; otherwise, it returns a `FlippedShape`. This violates the requirement to return values of only one type and makes `invalidFlip(_:)` invalid code. One way to fix `invalidFlip(_:)` is to move the special case for squares into the implementation of `FlippedShape`, which lets this function always return a `FlippedShape` value:

```swift:
struct FlippedShape<T: Shape>: Shape {
    var shape: T
    func draw() -> String {
        if shape is Square {
           return shape.draw()
        }
        let lines = shape.draw().split(separator: "\n")
        return lines.reversed().joined(separator: "\n")
    }
}
```

The requirement to always return a single type doesn’t prevent you from using generics in an opaque return type. Here’s an example of a function that incorporates its type parameter into the underlying type of the value it returns:

```swift:
func `repeat`<T: Shape>(shape: T, count: Int) -> some Collection {
    return Array<T>(repeating: shape, count: count)
}
```

In this case, the underlying type of the return value varies depending on T: Whatever shape is passed it, `repeat(shape:count:)` creates and returns an array of that shape. Nevertheless, the return value always has the same underlying type of `[T]`, so it follows the requirement that functions with opaque return types must return values of only a single type.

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