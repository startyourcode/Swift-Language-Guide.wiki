[Swift Language Guide | Initialization](https://docs.swift.org/swift-book/LanguageGuide/Initialization.html)

クラス、構造体、列挙型のインスタンスを使用するために行う「準備のプロセス」を**初期化**といいます。 
このプロセスでは、そのインスタンスにある「すべての格納プロパティ」に既定値を設定します。 また、新しいインスタンスを使用するために必要な設定なども行います。 

初期化プロセスの実装は、イニシャライザに定義します。 イニシャライザは「型のインスタンス」を作成する特別なメソッドです。
Objective-Cとは異なり、Swiftのイニシャライザに返り値はありません。
イニシャライザの主な役割は「新たに作成したインスタンス」が初めて使用される前に、正しく初期化することです。 

クラスのインスタンスには、デイニシャライザ を実装することもできます。
デイニシャライザでは、そのクラスのインスタンスが「メモリから解放」される直前に行う「後片付けの手続き」をカスタムできます。
デイニシャライザの詳細については、メモリ解放手続きで説明します。

# 格納プロパティに既定値を設定する
_Setting Initial Values for Stored Properties_

クラスと構造体は、そのインスタンスが作成されるまでに、すべての格納プロパティに適切な既定値を設定しておく必要があります。 格納プロパティの値が不確定な状態のままでは、インスタンスの作成を完了できません。 プロパティに既定値を設定するには次の方法があります。

イニシャライザによって、格納プロパティの既定値を設定する
プロパティ定義の一部として、既定値を割り当てておく

以降で、これらの手続きを説明します。

***
NOTE\
イニシャライザや「定義の一部」として格納プロパティに既定値を割り当てても、プロパティ・オブザーバは作動しません。
***

## Initializers

イニシャライザ

型に定義されたイニシャライザを呼び出すと、そのインスタンスを新たに作成できます。
最もシンプルなイニシャライザの形式は、initキーワードによって開始される デフォルト・イニシャライザ です。
```Swift
init() {
    // perform some initialization here
}
```

デフォルト・イニシャライザの構文は、「パラメータがないインスタンス・メソッド」に似ています。 

次の例は、「華氏スケールの温度」をモデル化するFahrenheit構造体を定義します。
```Swift
struct Fahrenheit {
   var temperature: Double

   init() {
       temperature = 32.0
   }
}
var f = Fahrenheit()
print("The default temperature is \(f.temperature)° Fahrenheit")
// Prints "The default temperature is 32.0° Fahrenheit"
```

このFahrenheit型には、「温度」を示す変数temperatureをDouble型として宣言します。 
そして、パラメータがないデフォルト・イニシャライザを定義します。 
初期化プロセスでは、すべてのプロパティに既定値をする必要があるので、「温度」に32.0を設定します。 
なお、32度は華氏スケールにおける「水の凝固点」です。 

デフォルト・イニシャライザを呼び出して、華氏スケールのインスタンスを作成できます。 
「温度」には既定値の32.0が設定されています。

## プロパティの既定値

以前に説明したように、格納プロパティの既定値はイニシャライザで設定できます。 
あるいは、プロパティを宣言する際に既定値を割り当てることもできます。 
プロパティの定義として、最初に割り当てた値が既定値になります。

***
NOTE\
プロパティの既定値が常に同じ値になる場合、イニシャライザで値を設定せずに、プロパティ定義で既定値を割り当てます。 結果は同じですが、定義において既定値を設定すると、プロパティ値がより密接に初期化されます。 また、イニシャライザがよりシンプルになり、既定値からプロパティのデータ型を推論できるようにもなります。 後述するように、プロパティ定義で既定値を設定しておくと、デフォルト・イニシャライザとイニシャライザの継承が扱いやすくなります。
***

プロパティが宣言された時点で既定値を割り当てておくと、構造体をよりシンプルに記述できます。 
次の例は、以前の「華氏スケールの温度」を示すFahrenheit構造体の定義を改善します。
```Swift
struct Fahrenheit {
   var temperature = 32.0
}
```

# 初期化の手続きをカスタムする

初期化プロセスのカスタムは「イニシャライザが受け取るパラメータ」を定義したり、インスタンスの定数プロパティに既定値を設定します。 インスタンスのプロパティには、オプショナルな型を使用することもできます。 

以降で、これらのカスタマイズ方法を説明していきます。

## 初期化パラメータ

イニシャライザのパラメータとして「値の型と名前」を宣言すると、初期化プロセスをカスタマイズできます。 イニシャライザのパラメータに関する機能と構文は、関数およびメソッドのパラメータと同じです。 

次の例は、摂氏スケールをモデル化するCelsius構造体を定義します。
```Swift
struct Celsius {
   var temperatureInCelsius: Double
   init(fromFahrenheit fahrenheit: Double) {
       temperatureInCelsius = (fahrenheit - 32.0) / 1.8
   }
   init(fromKelvin kelvin: Double) {
       temperatureInCelsius = kelvin - 273.15
   }
}
let boilingPointOfWater = Celsius(fromFahrenheit: 212.0)
// boilingPointOfWater.temperatureInCelsius is 100.0
let freezingPointOfWater = Celsius(fromKelvin: 273.15)
// freezingPointOfWater.temperatureInCelsius is 0.0
```

このCelsius型には、「温度」を示す変数としてtemperatureInCelsiusプロパティを定義します。 

さらに、独自のイニシャライザを2つ実装します。 いずれのイニシャライザも「異なるスケール温度」に基づいて、「摂氏スケール」のインスタンスを新たに作成します。

最初のイニシャライザは、ラベルがfromFahrenheitで、パラメータ名がfahrenheitです。 これは「華氏スケールの温度」から「摂氏スケール」のインスタンスを作成します。 「水の凝固点」は摂氏スケールでは0度ですが、華氏スケールでは32.0度です。 つまり、スケール間の補正値は32.0です。 また、摂氏スケールにおける1度差は、華氏スケールの1.8度に相当します。
```Swift
init(fromFahrenheit fahrenheit: Double) {
    temperatureInCelsius = (fahrenheit - 32.0) / 1.8
}
```

2つ目のイニシャライザは、ラベルがfromKelvinで、パラメータ名がkelvinです。 これは「ケルビン度」から「摂氏スケール」のインスタンスを作成します。 摂氏スケールの0度は273.15ケルビン度と定められています。
```Swift
init(fromKelvin kelvin: Double) {
    temperatureInCelsius = kelvin - 273.15
}
```

## パラメータ名と引数ラベル

イニシャライザのパラメータは、「関数とメソッドにおけるパラメータ」と似ています。 つまり、指定するのは「実装で使用されるパラメータ名」と「呼び出すときに使用される引数ラベル」です。 

ただし、イニシャライザは「関数」や「メソッド」とは異なり、名前の指定がありません。 したがって、イニシャライザの場合は、パラメータ名とそのデータ型によって「どのイニシャライザを呼び出したか」が識別されます。 このため、Swiftは特に指定しない限り、イニシャライザの全パラメータに引数ラベルを自動的に提供します。 

次の例は、三原色によって色をモデル化するColor構造体を定義します。
```Swift
struct Color {
   let red, green, blue: Double
   init(red: Double, green: Double, blue: Double) {
       self.red   = red
       self.green = green
       self.blue  = blue
   }
   init(white: Double) {
       red   = white
       green = white
       blue  = white
   }
}
```

三原色の「赤・緑・青」を3つの定数プロパティとして定義します。 これらは、それぞれの「色配合の割合」を0から1の小数点数で示します。
次に、「赤・緑・青」の各成分に対応する3つのDouble型パラメータを受け取るイニシャライザを定義します。
さらに、すべての色成分に同じ値を設定するイニシャライザも定義します。 白は「赤・緑・青の各成分」が常に同じなので、パラメータ名はwhiteにします。

次の例は、「色」のインスタンスを新たに作成するために、2つのイニシャライザを使用します。
```Swift
let magenta  = Color(red: 1.0, green: 0.0, blue: 1.0)
let halfGray = Color(white: 0.5)
```

イニシャライザの実装に引数ラベルは指定されていませんが、呼び出し側ではパラメータ名がラベルを兼ねます。 

次の例は、イニシャライザを呼び出す際に引数ラベルを省略します。
イニシャライザは、呼び出し時に「引数ラベルを省略することできない」ので、このコードはコンパイルエラーになります。
```Swift
let veryGreen = Color(0.0, 1.0, 0.0)
// this reports a compile-time error - argument labels are required
```

## イニシャライザのパラメータから引数ラベルを省略する

イニシャライザに「パラメータの引数ラベル」を指定したくない場合は、アンダースコア_を使用します。 

次の例は、以前の「摂氏スケール」をモデル化するCelsius構造体にイニシャライザを追加します。
```Swift
struct Celsius {
   var temperatureInCelsius: Double
   init(fromFahrenheit fahrenheit: Double) {
       temperatureInCelsius = (fahrenheit - 32.0) / 1.8
   }
   init(fromKelvin kelvin: Double) {
       temperatureInCelsius = kelvin - 273.15
   }
   init(_ celsius: Double) {
       temperatureInCelsius = celsius
   }
}
let bodyTemperature = Celsius(37.0)
// bodyTemperature.temperatureInCelsius is 37.0

ここで追加するイニシャライザは、「摂氏スケールの温度」に基づいてCelsius型インスタンスを作成します。
このイニシャライザを実装する際、パラメータのラベルにアンダースコア_を使用します。 こうすることで、引数ラベルを省略して呼び出すことができます。 しかしながら、呼び出したイニシャライザが「摂氏スケールの37.0度」を意図していることは明確です。

## オプショナル型のプロパティ

独自に型を定義する際に、「初期化プロセスで値を設定できない」または「値がない状態になりうる」ような格納プロパティは、オプショナル型として宣言します。 オプショナル型のプロパティは、初期化プロセスにおいて自動的にnilが既定値として設定されます。 つまり、そのプロパティの初期状態は「値が未定である」ことを明示しています。 

次の例は、アンケートとしての「質問と回答」をモデル化するSurveyQuestionクラスを定義します。
```Swift
class SurveyQuestion {
   var text: String
   var response: String?
   init(text: String) {
       self.text = text
   }
   func ask() {
       print(text)
   }
}
let cheeseQuestion = SurveyQuestion(text: "Do you like cheese?")
cheeseQuestion.ask()
// Prints "Do you like cheese?"
cheeseQuestion.response = "Yes, I do like cheese."
```

ここでは、「質問」を示すtextプロパティに既定値を設定するため、文字列を受け取るイニシャライザを実装します。 
さらに、「質問」をコンソール出力するask()メソッドを定義します。

一般的に、アンケートに「どう回答するか」は質問されるまで不明です。 したがって、「回答」を示すresponseプロパティはオプショナルなString?型とします。
したがって、SurveyQuestion型のインスタンスを初期化した時点で、自動的に「回答」はnilになります。
作成されたインスタンスからコンソールに出力した「質問」を読んでから、「回答」します。

## 初期化中に定数プロパティの値を割り当てる

インスタンスの初期化プロセスでは、いつでも定数プロパティに既定値を設定できます。 ただし、いったん定数プロパティに既定値を設定した後は、値を変更できません。

***
NOTE\
クラスのインスタンスを初期化する際は「それ自身が定義されたクラス」においてのみ、定数プロパティの既定値を設定できます。 初期化中であっても、サブクラスで「継承した定数プロパティ」に既定値を設定することはできません。
***

次の例は、以前の「アンケートをモデル化したSurveyQuestionクラス」について、「質問」を変更できないようにします。
```Swift
class SurveyQuestion {
  let text: String
  var response: String?

  init(text: String) {
      self.text = text
  }

  func ask() {
      print(text)
  }
}
let beetsQuestion = SurveyQuestion(text: "How about beets?")
beetsQuestion.ask()
// Prints "How about beets?"
beetsQuestion.response = "I also like beets. (But not with cheese.)"
```

# デフォルトイニシャライザ



