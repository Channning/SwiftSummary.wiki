
## 协议

协议定义了一个蓝图，规定了用来实现某一特定任务或者功能的方法、属性，以及其他需要的东西。类、结构体或枚举都可以遵循协议，并为协议定义的这些要求提供具体实现。某个类型能够满足某个协议的要求，就可以说该类型遵循这个协议。

## 除了遵循协议的类型必须实现的要求外，还可以对协议进行扩展，通过扩展来实现一部分要求或者实现一些附加功能，这样遵循协议的类型就能够使用这些功能。

协议语法

协议的定义方式与类、结构体和枚举的定义非常相似：

protocol SomeProtocol {

// 这里是协议的定义部分

}

要让自定义类型遵循某个协议，在定义类型时，需要在类型名称后加上协议名称，中间以冒号（:）分隔。遵循多个协议时，各协议之间用逗号（,）分隔：

struct SomeStructure: FirstProtocol, AnotherProtocol {

// 这里是结构体的定义部分

}

若一个拥有父类的类在遵循协议时，应该将父类名放在协议名之前，以逗号分隔：

class SomeClass: SomeSuperClass, FirstProtocol, AnotherProtocol {

// 这里是类的定义部分

}

---

属性要求

协议可以要求遵循协议的类型提供特定名称和类型的实例属性或类型属性。协议不指定属性是存储属性还是计算属性，它只指定属性的名称和类型。此外，协议还指定属性是可读的还是可读可写的。

如果协议要求属性是可读可写的，那么该属性不能是常量属性或只读的计算型属性。如果协议只要求属性是可读的，那么该属性不仅可以是可读的，如果代码需要的话，还可以是可写的。

协议总是用 var关键字来声明变量属性，在类型声明后加上 { set get }来表示属性是可读可写的，可读属性则用 { get }来表示：

protocol SomeProtocol {

var mustBeSettable: Int { get set }

var doesNotNeedToBeSettable: Int { get }

}

在协议中定义类型属性时，总是使用 static关键字作为前缀。当类类型遵循协议时，除了 static关键字，还可以使用 class关键字来声明类型属性：

protocol AnotherProtocol {

static var someTypeProperty: Int { get set }

}

如下所示，这是一个只含有一个实例属性要求的协议：

protocol FullyNamed {

var fullName: String { get }

}

FullyNamed协议除了要求遵循协议的类型提供 fullName属性外，并没有其他特别的要求。这个协议表示，任何遵循 FullyNamed的类型，都必须有一个可读的 String类型的实例属性 fullName。

下面是一个遵循 FullyNamed协议的简单结构体：

struct Person: FullyNamed {

var fullName: String

}

let john = Person(fullName: "John Appleseed")

// john.fullName 为 "John Appleseed"

这个例子中定义了一个叫做 Person的结构体，用来表示一个具有名字的人。从第一行代码可以看出，它遵循了 FullyNamed协议。

Person结构体的每一个实例都有一个 String类型的存储型属性 fullName。这正好满足了 FullyNamed协议的要求，也就意味着 Person结构体正确地符合了协议。（如果协议要求未被完全满足，在编译时会报错。）

下面是一个更为复杂的类，它采纳并遵循了 FullyNamed协议：

class Starship: FullyNamed {

var prefix: String?

var name: String

init(name: String, prefix: String? = nil) {

[self.name](http://self.name) = name

self.prefix = prefix

}

var fullName: String {

return (prefix != nil ? prefix! + " " : "") + name

}

}

var ncc1701 = Starship(name: "Enterprise", prefix: "USS")

// ncc1701.fullName 为 "USS Enterprise"

## Starship类把 fullName作为只读的计算属性来实现。每一个 Starship类的实例都有一个名为 name的非可选属性和一个名为 prefix的可选属性。 当 prefix存在时，计算属性 fullName会将 prefix插入到 name之前，从而得到一个带有 prefix的 fullName。

方法要求

协议可以要求遵循协议的类型实现某些指定的实例方法或类方法。这些方法作为协议的一部分，像普通方法一样放在协议的定义中，但是不需要大括号和方法体。可以在协议中定义具有可变参数的方法，和普通方法的定义方式相同。但是，不支持为协议中的方法提供默认参数。

正如属性要求中所述，在协议中定义类方法的时候，总是使用 static关键字作为前缀。即使在类实现时，类方法要求使用 class或 static作为关键字前缀，前面的规则仍然适用：

protocol SomeProtocol {

static func someTypeMethod()

}

下面的例子定义了一个只含有一个实例方法的协议：

protocol RandomNumberGenerator {

func random() -> Double

}

RandomNumberGenerator协议要求遵循协议的类型必须拥有一个名为 random， 返回值类型为 Double的实例方法。尽管这里并未指明，但是我们假设返回值是从 0.0到（但不包括）1.0。

RandomNumberGenerator协议并不关心每一个随机数是怎样生成的，它只要求必须提供一个随机数生成器。

如下所示，下边是一个遵循并符合 RandomNumberGenerator协议的类。该类实现了一个叫做 线性同余生成器（linear congruential generator）的伪随机数算法。

class LinearCongruentialGenerator: RandomNumberGenerator {

var lastRandom = 42.0

let m = 139968.0

let a = 3877.0

let c = 29573.0

func random() -> Double {

lastRandom = ((lastRandom * a + c).truncatingRemainder(dividingBy:m))

return lastRandom / m

}

}

let generator = LinearCongruentialGenerator()

print("Here's a random number: (generator.random())")

// 打印 “Here's a random number: 0.37464991998171”

print("And another one: (generator.random())")

// 打印 “And another one: 0.729023776863283”

---

异变方法要求

有时需要在方法中改变（或异变）方法所属的实例。例如，在值类型（即结构体和枚举）的实例方法中，将 mutating关键字作为方法的前缀，写在 func关键字之前，表示可以在该方法中修改它所属的实例以及实例的任意属性的值。这一过程在 在实例方法中修改值类型章节中有详细描述。

如果你在协议中定义了一个实例方法，该方法会改变遵循该协议的类型的实例，那么在定义协议时需要在方法前加 mutating关键字。这使得结构体和枚举能够遵循此协议并满足此方法要求。

> 注意

> 实现协议中的 mutating方法时，若是类类型，则不用写 mutating关键字。而对于结构体和枚举，则必须写 mutating关键字。
如下所示，Togglable协议只定义了一个名为 toggle的实例方法。顾名思义，toggle()方法将改变实例属性，从而切换遵循该协议类型的实例的状态。
toggle()方法在定义的时候，使用 mutating关键字标记，这表明当它被调用时，该方法将会改变遵循协议的类型的实例：

protocol Togglable {

mutating func toggle()

}

当使用枚举或结构体来实现 Togglable协议时，需要提供一个带有 mutating前缀的 toggle()方法。

下面定义了一个名为 OnOffSwitch的枚举。这个枚举在两种状态之间进行切换，用枚举成员 On和 Off表示。枚举的 toggle()方法被标记为 mutating，以满足 Togglable协议的要求：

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

// lightSwitch 现在的值为 .on

---

构造器要求

协议可以要求遵循协议的类型实现指定的构造器。你可以像编写普通构造器那样，在协议的定义里写下构造器的声明，但不需要写花括号和构造器的实体：

protocol SomeProtocol {

init(someParameter: Int)

}

协议构造器要求的类实现

你可以在遵循协议的类中实现构造器，无论是作为指定构造器，还是作为便利构造器。无论哪种情况，你都必须为构造器实现标上 required修饰符：

class SomeClass: SomeProtocol {

required init(someParameter: Int) {

// 这里是构造器的实现部分

}

}

使用 required修饰符可以确保所有子类也必须提供此构造器实现，从而也能符合协议。

关于 required构造器的更多内容，请参考 必要构造器。

> 注意

> 如果类已经被标记为 final，那么不需要在协议构造器的实现中使用 required修饰符，因为 final类不能有子类。关于 final修饰符的更多内容，请参见 防止重写。
如果一个子类重写了父类的指定构造器，并且该构造器满足了某个协议的要求，那么该构造器的实现需要同时标注 required和 override修饰符：

protocol SomeProtocol {

init()

}

class SomeSuperClass {

init() {

// 这里是构造器的实现部分

}

}

class SomeSubClass: SomeSuperClass, SomeProtocol {

// 因为遵循协议，需要加上 required

// 因为继承自父类，需要加上 override

required override init() {

// 这里是构造器的实现部分

}

}

可失败构造器要求

协议还可以为遵循协议的类型定义可失败构造器要求，详见 可失败构造器。

## 遵循协议的类型可以通过可失败构造器（init?）或非可失败构造器（init）来满足协议中定义的可失败构造器要求。协议中定义的非可失败构造器要求可以通过非可失败构造器（init）或隐式解包可失败构造器（init!）来满足。

协议作为类型

尽管协议本身并未实现任何功能，但是协议可以被当做一个功能完备的类型来使用。协议作为类型使用，有时被称作「存在类型」，这个名词来自「存在着一个类型 T，该类型遵循协议 T」。

协议可以像其他普通类型一样使用，使用场景如下：

- 作为函数、方法或构造器中的参数类型或返回值类型
- 作为常量、变量或属性的类型
- 作为数组、字典或其他容器中的元素类型

> 注意

> 协议是一种类型，因此协议类型的名称应与其他类型（例如 Int，Double，String）的写法相同，使用大写字母开头的驼峰式写法，例如（FullyNamed和 RandomNumberGenerator）。
下面是将协议作为类型使用的例子：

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

例子中定义了一个 Dice类，用来代表桌游中拥有 N 个面的骰子。Dice的实例含有 sides和 generator两个属性，前者是整型，用来表示骰子有几个面，后者为骰子提供一个随机数生成器，从而生成随机点数。

generator属性的类型为 RandomNumberGenerator，因此任何遵循了 RandomNumberGenerator协议的类型的实例都可以赋值给 generator，除此之外并无其他要求。并且由于其类型是 RandomNumberGenerator，在 Dice类中与 generator交互的代码，必须适用于所有 generator实例都遵循的方法。这句话的意思是不能使用由 generator底层类型提供的任何方法或属性。但是你可以通过向下转型，从协议类型转换成底层实现类型，比如从父类向下转型为子类。请参考 [向下转型](https://github.com/SwiftGGTeam/the-swift-programming-language-in-chinese/tree/ae117bdfbc7a0032b7a0a209ede52a3fead55e54/source/chapter2/18_Type_Casting/README.md#downcasting)。

Dice类还有一个构造器，用来设置初始状态。构造器有一个名为 generator，类型为 RandomNumberGenerator的形参。在调用构造方法创建 Dice的实例时，可以传入任何遵循 RandomNumberGenerator协议的实例给 generator。

Dice类提供了一个名为 roll的实例方法，用来模拟骰子的面值。它先调用 generator的 random()方法来生成一个 [0.0,1.0)区间内的随机数，然后使用这个随机数生成正确的骰子面值。因为 generator遵循了 RandomNumberGenerator协议，可以确保它有个 random()方法可供调用。

下面的例子展示了如何使用 LinearCongruentialGenerator的实例作为随机数生成器来创建一个六面骰子：

var d6 = Dice(sides: 6, generator: LinearCongruentialGenerator())

for _ in 1...5 {

print("Random dice roll is (d6.roll())")

}

// Random dice roll is 3

// Random dice roll is 5

// Random dice roll is 4

// Random dice roll is 5

// Random dice roll is 4

---

委托

委托是一种设计模式，它允许类或结构体将一些需要它们负责的功能委托给其他类型的实例。委托模式的实现很简单：定义协议来封装那些需要被委托的功能，这样就能确保遵循协议的类型能提供这些功能。委托模式可以用来响应特定的动作，或者接收外部数据源提供的数据，而无需关心外部数据源的类型。

下面的例子定义了两个基于骰子游戏的协议：

protocol DiceGame {

var dice: Dice { get }

func play()

}

protocol DiceGameDelegate {

func gameDidStart(_ game: DiceGame)

func game(_ game: DiceGame, didStartNewTurnWithDiceRoll diceRoll: Int)

func gameDidEnd(_ game: DiceGame)

}

DiceGame协议可以被任意涉及骰子的游戏遵循。

DiceGameDelegate协议可以被任意类型遵循，用来追踪 DiceGame的游戏过程。为了防止强引用导致的循环引用问题，可以把协议声明为弱引用，更多相关的知识请看 类实例之间的循环强引用，当协议标记为类专属可以使 SnakesAndLadders类在声明协议时强制要使用弱引用。若要声明类专属的协议就必须继承于 AnyObject，更多请看 类专属的协议。

如下所示，SnakesAndLadders是 控制流章节引入的蛇梯棋游戏的新版本。新版本使用 Dice实例作为骰子，并且实现了 DiceGame和 DiceGameDelegate协议，后者用来记录游戏的过程：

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

var delegate: DiceGameDelegate?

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

关于这个蛇梯棋游戏的详细描述请参阅 中断（Break）。

这个版本的游戏封装到了 SnakesAndLadders类中，该类遵循了 DiceGame协议，并且提供了相应的可读的 dice属性和 play()方法。（ dice属性在构造之后就不再改变，且协议只要求 dice为可读的，因此将 dice声明为常量属性。）

游戏使用 SnakesAndLadders类的 init()构造器来初始化游戏。所有的游戏逻辑被转移到了协议中的 play()方法，play()方法使用协议要求的 dice属性提供骰子摇出的值。

注意，delegate并不是游戏的必备条件，因此 delegate被定义为 DiceGameDelegate类型的可选属性。因为 delegate是可选值，因此会被自动赋予初始值 nil。随后，可以在游戏中为 delegate设置适当的值。

DicegameDelegate协议提供了三个方法用来追踪游戏过程。这三个方法被放置于游戏的逻辑中，即 play()方法内。分别在游戏开始时，新一轮开始时，以及游戏结束时被调用。

因为 delegate是一个 DiceGameDelegate类型的可选属性，因此在 play()方法中通过可选链式调用来调用它的方法。若 delegate属性为 nil，则调用方法会优雅地失败，并不会产生错误。若 delegate不为 nil，则方法能够被调用，并传递 SnakesAndLadders实例作为参数。

如下示例定义了 DiceGameTracker类，它遵循了 DiceGameDelegate协议：

class DiceGameTracker: DiceGameDelegate {

var numberOfTurns = 0

func gameDidStart(_ game: DiceGame) {

numberOfTurns = 0

if game is SnakesAndLadders {

print("Started a new game of Snakes and Ladders")

}

print("The game is using a (game.dice.sides)-sided dice")

}

func game(_ game: DiceGame, didStartNewTurnWithDiceRoll diceRoll: Int) {

numberOfTurns += 1

print("Rolled a (diceRoll)")

}

func gameDidEnd(_ game: DiceGame) {

print("The game lasted for (numberOfTurns) turns")

}

}

DiceGameTracker实现了 DiceGameDelegate协议要求的三个方法，用来记录游戏已经进行的轮数。当游戏开始时，numberOfTurns属性被赋值为 0，然后在每新一轮中递增，游戏结束后，打印游戏的总轮数。

gameDidStart(*:)方法从 game参数获取游戏信息并打印。game参数是 DiceGame类型而不是 SnakeAndLadders类型，所以在 gameDidStart(*:)方法中只能访问 DiceGame协议中的内容。当然了，SnakeAndLadders的方法也可以在类型转换之后调用。在上例代码中，通过 is操作符检查 game是否为 SnakesAndLadders类型的实例，如果是，则打印出相应的消息。

无论当前进行的是何种游戏，由于 game符合 DiceGame协议，可以确保 game含有 dice属性。因此在 gameDidStart(_:)方法中可以通过传入的 game参数来访问 dice属性，进而打印出 dice的 sides属性的值。

DiceGameTracker的运行情况如下所示：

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

---

在扩展里添加协议遵循

即便无法修改源代码，依然可以通过扩展令已有类型遵循并符合协议。扩展可以为已有类型添加属性、方法、下标以及构造器，因此可以符合协议中的相应要求。详情请在 扩展章节中查看。

> 注意

> 通过扩展令已有类型遵循并符合协议时，该类型的所有实例也会随之获得协议中定义的各项功能。
例如下面这个 TextRepresentable协议，任何想要通过文本表示一些内容的类型都可以实现该协议。这些想要表示的内容可以是实例本身的描述，也可以是实例当前状态的文本描述：

protocol TextRepresentable {

var textualDescription: String { get }

}

可以通过扩展，令先前提到的 Dice类可以扩展来采纳和遵循 TextRepresentable协议：

extension Dice: TextRepresentable {

var textualDescription: String {

return "A (sides)-sided dice"

}

}

通过扩展遵循并采纳协议，和在原始定义中遵循并符合协议的效果完全相同。协议名称写在类型名之后，以冒号隔开，然后在扩展的大括号内实现协议要求的内容。

现在所有 Dice的实例都可以看做 TextRepresentable类型：

let d12 = Dice(sides: 12, generator: LinearCongruentialGenerator())

print(d12.textualDescription)

// 打印 “A 12-sided dice”

同样，SnakesAndLadders类也可以通过扩展来采纳和遵循 TextRepresentable协议：

extension SnakesAndLadders: TextRepresentable {

var textualDescription: String {

return "A game of Snakes and Ladders with (finalSquare) squares"

}

}

print(game.textualDescription)

// 打印 “A game of Snakes and Ladders with 25 squares”

---

有条件地遵循协议

泛型类型可能只在某些情况下满足一个协议的要求，比如当类型的泛型形式参数遵循对应协议时。你可以通过在扩展类型时列出限制让泛型类型有条件地遵循某协议。在你采纳协议的名字后面写泛型 where分句。更多关于泛型 where分句，见 泛型 Where 分句。

下面的扩展让 Array类型只要在存储遵循 TextRepresentable协议的元素时就遵循 TextRepresentable协议。

extension Array: TextRepresentable where Element: TextRepresentable {

var textualDescription: String {

let itemsAsText = self.map { $0.textualDescription }

return "[" + itemsAsText.joined(separator: ", ") + "]"

}

}

let myDice = [d6, d12]

print(myDice.textualDescription)

// 打印 "[A 6-sided dice, A 12-sided dice]"

---

在扩展里声明采纳协议

当一个类型已经符合了某个协议中的所有要求，却还没有声明采纳该协议时，可以通过空的扩展来让它采纳该协议：

struct Hamster {

var name: String

var textualDescription: String {

return "A hamster named (name)"

}

}

extension Hamster: TextRepresentable {}

从现在起，Hamster的实例可以作为 TextRepresentable类型使用：

let simonTheHamster = Hamster(name: "Simon")

let somethingTextRepresentable: TextRepresentable = simonTheHamster

print(somethingTextRepresentable.textualDescription)

// 打印 “A hamster named Simon”

注意

即使满足了协议的所有要求，类型也不会自动遵循协议，必须显式地遵循协议。

---

协议类型的集合

协议类型可以在数组或者字典这样的集合中使用，在 协议类型提到了这样的用法。下面的例子创建了一个元素类型为 TextRepresentable的数组：

let things: [TextRepresentable] = [game, d12, simonTheHamster]

如下所示，可以遍历 things数组，并打印每个元素的文本表示：

for thing in things {

print(thing.textualDescription)

}

// A game of Snakes and Ladders with 25 squares

// A 12-sided dice

// A hamster named Simon

注意 thing常量是 TextRepresentable类型而不是 Dice，DiceGame，Hamster等类型，即使实例在幕后确实是这些类型中的一种。由于 thing是 TextRepresentable类型，任何 TextRepresentable的实例都有一个 textualDescription属性，所以在每次循环中可以安全地访问 thing.textualDescription。

---

协议的继承

协议能够继承一个或多个其他协议，可以在继承的协议的基础上增加新的要求。协议的继承语法与类的继承相似，多个被继承的协议间用逗号分隔：

protocol InheritingProtocol: SomeProtocol, AnotherProtocol {

// 这里是协议的定义部分

}

如下所示，PrettyTextRepresentable协议继承了 TextRepresentable协议：

protocol PrettyTextRepresentable: TextRepresentable {

var prettyTextualDescription: String { get }

}

例子中定义了一个新的协议 PrettyTextRepresentable，它继承自 TextRepresentable协议。任何遵循 PrettyTextRepresentable协议的类型在满足该协议的要求时，也必须满足 TextRepresentable协议的要求。在这个例子中，PrettyTextRepresentable协议额外要求遵循协议的类型提供一个返回值为 String类型的 prettyTextualDescription属性。

如下所示，扩展 SnakesAndLadders，使其遵循并符合 PrettyTextRepresentable协议：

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

上述扩展令 SnakesAndLadders遵循了 PrettyTextRepresentable协议，并提供了协议要求的 prettyTextualDescription属性。每个 PrettyTextRepresentable类型同时也是 TextRepresentable类型，所以在 prettyTextualDescription的实现中，可以访问 textualDescription属性。然后，拼接上了冒号和换行符。接着，遍历数组中的元素，拼接一个几何图形来表示每个棋盘方格的内容：

- 当从数组中取出的元素的值大于 0时，用 ▲表示。
- 当从数组中取出的元素的值小于 0时，用 ▼表示。
- 当从数组中取出的元素的值等于 0时，用 ○表示。

任意 SankesAndLadders的实例都可以使用 prettyTextualDescription属性来打印一个漂亮的文本描述：

print(game.prettyTextualDescription)

// A game of Snakes and Ladders with 25 squares:

// ○ ○ ▲ ○ ○ ▲ ○ ○ ▲ ▲ ○ ○ ○ ▼ ○ ○ ○ ○ ▼ ○ ○ ▼ ○ ▼ ○

---

类专属的协议

你通过添加 AnyObject关键字到协议的继承列表，就可以限制协议只能被类类型采纳（以及非结构体或者非枚举的类型）。

protocol SomeClassOnlyProtocol: AnyObject, SomeInheritedProtocol {

// 这里是类专属协议的定义部分

}

在以上例子中，协议 SomeClassOnlyProtocol只能被类类型采纳。如果尝试让结构体或枚举类型采纳 SomeClassOnlyProtocol，则会导致编译时错误。

注意

当协议定义的要求需要遵循协议的类型必须是引用语义而非值语义时，应该采用类类型专属协议。关于引用语义和值语义的更多内容，请查看 [结构体和枚举是值类型](https://github.com/SwiftGGTeam/the-swift-programming-language-in-chinese/tree/ae117bdfbc7a0032b7a0a209ede52a3fead55e54/source/chapter2/09_Classes_and_Structures.md#structures_and_enumerations_are_value_types)和 [类是引用类型](https://github.com/SwiftGGTeam/the-swift-programming-language-in-chinese/tree/ae117bdfbc7a0032b7a0a209ede52a3fead55e54/source/chapter2/09_Classes_and_Structures.md#classes_are_reference_types)。

---

协议合成

要求一个类型同时遵循多个协议是很有用的。你可以使用协议组合来复合多个协议到一个要求里。协议组合行为就和你定义的临时局部协议一样拥有构成中所有协议的需求。协议组合不定义任何新的协议类型。

协议组合使用 SomeProtocol & AnotherProtocol的形式。你可以列举任意数量的协议，用和符号（&）分开。除了协议列表，协议组合也能包含类类型，这允许你标明一个需要的父类。

下面的例子中，将 Named和 Aged两个协议按照上述语法组合成一个协议，作为函数参数的类型：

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

print("Happy birthday, ([celebrator.name](http://celebrator.name)), you're (celebrator.age)!")

}

let birthdayPerson = Person(name: "Malcolm", age: 21)

wishHappyBirthday(to: birthdayPerson)

// 打印 “Happy birthday Malcolm - you're 21!”

Named协议包含 String类型的 name属性。Aged协议包含 Int类型的 age属性。Person结构体采纳了这两个协议。

wishHappyBirthday(to:)函数的参数 celebrator的类型为 Named & Aged， 这意味着“任何同时遵循 Named 和 Aged 的协议”。它不关心参数的具体类型，只要参数符合这两个协议即可。

上面的例子创建了一个名为 birthdayPerson的 Person的实例，作为参数传递给了 wishHappyBirthday(to:)函数。因为 Person同时符合这两个协议，所以这个参数合法，函数将打印生日问候语。

这里有一个例子：将 Location 类和前面的 Named 协议进行组合：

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

[self.name](http://self.name) = name

super.init(latitude: latitude, longitude: longitude)

}

}

func beginConcert(in location: Location & Named) {

print("Hello, ([location.name](http://location.name))!")

}

let seattle = City(name: "Seattle", latitude: 47.6, longitude: -122.3)

beginConcert(in: seattle)

// 打印 "Hello, Seattle!"

beginConcert(in:)函数接受一个类型为 Location & Named的参数，这意味着“任何 Location 的子类，并且遵循 Named 协议”。例如，City 就满足这样的条件。

将 birthdayPerson 传入 beginConcert(in:)函数是不合法的，因为 Person 不是 Location 的子类。同理，如果你新建一个类继承于 Location，但是没有遵循 Named 协议，而用这个类的实例去调用 beginConcert(in:)函数也是非法的。

---

检查协议一致性

你可以使用 类型转换中描述的 is和 as操作符来检查协议一致性，即是否符合某协议，并且可以转换到指定的协议类型。检查和转换协议的语法与检查和转换类型是完全一样的：

- is用来检查实例是否符合某个协议，若符合则返回 true，否则返回 false；
- as?返回一个可选值，当实例符合某个协议时，返回类型为协议类型的可选值，否则返回 nil；
- as!将实例强制向下转换到某个协议类型，如果强转失败，将触发运行时错误。

下面的例子定义了一个 HasArea协议，该协议定义了一个 Double类型的可读属性 area：

protocol HasArea {

var area: Double { get }

}

如下所示，Circle类和 Country类都遵循了 HasArea协议：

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

Circle类把 area属性实现为基于存储型属性 radius的计算型属性。Country类则把 area属性实现为存储型属性。这两个类都正确地遵循了 HasArea协议。

如下所示，Animal是一个未遵循 HasArea协议的类：

class Animal {

var legs: Int

init(legs: Int) { self.legs = legs }

}

Circle，Country，Animal并没有一个共同的基类，尽管如此，它们都是类，它们的实例都可以作为 AnyObject类型的值，存储在同一个数组中：

let objects: [AnyObject] = [

Circle(radius: 2.0),

Country(area: 243_610),

Animal(legs: 4)

]

objects数组使用字面量初始化，数组包含一个 radius为 2的 Circle的实例，一个保存了英国国土面积的 Country实例和一个 legs为 4的 Animal实例。

如下所示，objects数组可以被迭代，并对迭代出的每一个元素进行检查，看它是否符合 HasArea协议：

for object in objects {

if let objectWithArea = object as? HasArea {

print("Area is (objectWithArea.area)")

} else {

print("Something that doesn't have an area")

}

}

// Area is 12.5663708

// Area is 243610.0

// Something that doesn't have an area

当迭代出的元素符合 HasArea协议时，将 as?操作符返回的可选值通过可选绑定，绑定到 objectWithArea常量上。objectWithArea是 HasArea协议类型的实例，因此 area属性可以被访问和打印。

## objects数组中的元素的类型并不会因为强转而丢失类型信息，它们仍然是 Circle，Country，Animal类型。然而，当它们被赋值给 objectWithArea常量时，只被视为 HasArea类型，因此只有 area属性能够被访问。

可选的协议要求

协议可以定义可选要求，遵循协议的类型可以选择是否实现这些要求。在协议中使用 optional关键字作为前缀来定义可选要求。可选要求用在你需要和 Objective-C 打交道的代码中。协议和可选要求都必须带上 @objc属性。标记 @objc特性的协议只能被继承自 Objective-C 类的类或者 @objc类遵循，其他类以及结构体和枚举均不能遵循这种协议。

使用可选要求时（例如，可选的方法或者属性），它们的类型会自动变成可选的。比如，一个类型为 (Int) -> String的方法会变成 ((Int) -> String)?。需要注意的是整个函数类型是可选的，而不是函数的返回值。

协议中的可选要求可通过可选链式调用来使用，因为遵循协议的类型可能没有实现这些可选要求。类似 someOptionalMethod?(someArgument)这样，你可以在可选方法名称后加上 ?来调用可选方法。详细内容可在 可选链式调用章节中查看。

下面的例子定义了一个名为 Counter的用于整数计数的类，它使用外部的数据源来提供每次的增量。数据源由 CounterDataSource协议定义，它包含两个可选要求：

@objc protocol CounterDataSource {

@objc optional func increment(forCount count: Int) -> Int

@objc optional var fixedIncrement: Int { get }

}

CounterDataSource协议定义了一个可选方法 increment(forCount:)和一个可选属性 fiexdIncrement，它们使用了不同的方法来从数据源中获取适当的增量值。

> 注意

> 严格来讲，CounterDataSource协议中的方法和属性都是可选的，因此遵循协议的类可以不实现这些要求，尽管技术上允许这样做，不过最好不要这样写。
Counter类含有 CounterDataSource?类型的可选属性 dataSource，如下所示：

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

Counter类使用变量属性 count来存储当前值。该类还定义了一个 increment方法，每次调用该方法的时候，将会增加 count的值。

increment()方法首先试图使用 increment(forCount:)方法来得到每次的增量。increment()方法使用可选链式调用来尝试调用 increment(forCount:)，并将当前的 count值作为参数传入。

这里使用了两层可选链式调用。首先，由于 dataSource可能为 nil，因此在 dataSource后边加上了 ?，以此表明只在 dataSource非空时才去调用 increment(forCount:)方法。其次，即使 dataSource存在，也无法保证其是否实现了 increment(forCount:)方法，因为这个方法是可选的。因此，increment(forCount:)方法同样使用可选链式调用进行调用，只有在该方法被实现的情况下才能调用它，所以在 increment(forCount:)方法后边也加上了 ?。

调用 increment(forCount:)方法在上述两种情形下都有可能失败，所以返回值为 Int?类型。虽然在 CounterDataSource协议中，increment(forCount:)的返回值类型是非可选 Int。另外，即使这里使用了两层可选链式调用，最后的返回结果依旧是单层的可选类型。关于这一点的更多信息，请查阅 [连接多层可选链式调用](https://github.com/SwiftGGTeam/the-swift-programming-language-in-chinese/tree/ae117bdfbc7a0032b7a0a209ede52a3fead55e54/source/chapter2/16_Optional_Chaining/README.md)。

在调用 increment(forCount:)方法后，Int?型的返回值通过可选绑定解包并赋值给常量 amount。如果可选值确实包含一个数值，也就是说，数据源和方法都存在，数据源方法返回了一个有效值。之后便将解包后的 amount加到 count上，增量操作完成。

如果没有从 increment(forCount:)方法获取到值，可能由于 dataSource为 nil，或者它并没有实现 increment(forCount:)方法，那么 increment()方法将试图从数据源的 fixedIncrement属性中获取增量。fixedIncrement是一个可选属性，因此属性值是一个 Int?值，即使该属性在 CounterDataSource协议中的类型是非可选的 Int。

下面的例子展示了 CounterDataSource的简单实现。ThreeSource类遵循了 CounterDataSource协议，它实现了可选属性 fixedIncrement，每次会返回 3：

class ThreeSource: NSObject, CounterDataSource {

let fixedIncrement = 3

}

可以使用 ThreeSource的实例作为 Counter实例的数据源：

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

上述代码新建了一个 Counter实例，并将它的数据源设置为一个 ThreeSource的实例，然后调用 increment()方法 4次。按照预期预期一样，每次调用都会将 count的值增加 3.

下面是一个更为复杂的数据源 TowardsZeroSource，它将使得最后的值变为 0：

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

TowardsZeroSource实现了 CounterDataSource协议中的 increment(forCount:)方法，以 count参数为依据，计算出每次的增量。如果 count已经为 0，此方法将返回 0，以此表明之后不应再有增量操作发生。

你可以使用 TowardsZeroSource实例将 Counter实例来从 -4增加到 0。一旦增加到 0，数值便不会再有变动：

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

---

协议扩展

协议可以通过扩展来为遵循协议的类型提供属性、方法以及下标的实现。通过这种方式，你可以基于协议本身来实现这些功能，而无需在每个遵循协议的类型中都重复同样的实现，也无需使用全局函数。

例如，可以扩展 RandomNumberGenerator协议来提供 randomBool()方法。该方法使用协议中定义的 random()方法来返回一个随机的 Bool值：

extension RandomNumberGenerator {

func randomBool() -> Bool {

return random() > 0.5

}

}

通过协议扩展，所有遵循协议的类型，都能自动获得这个扩展所增加的方法实现而无需任何额外修改：

let generator = LinearCongruentialGenerator()

print("Here's a random number: (generator.random())")

// 打印 “Here's a random number: 0.37464991998171”

print("And here's a random Boolean: (generator.randomBool())")

// 打印 “And here's a random Boolean: true”

提供默认实现

可以通过协议扩展来为协议要求的属性、方法以及下标提供默认的实现。如果遵循协议的类型为这些要求提供了自己的实现，那么这些自定义实现将会替代扩展中的默认实现被使用。

> 注意

> 通过协议扩展为协议要求提供的默认实现和可选的协议要求不同。虽然在这两种情况下，遵循协议的类型都无需自己实现这些要求，但是通过扩展提供的默认实现可以直接调用，而无需使用可选链式调用。
例如，PrettyTextRepresentable协议继承自 TextRepresentable协议，可以为其提供一个默认的 prettyTextualDescription属性来简单地返回 textualDescription属性的值：

extension PrettyTextRepresentable {

var prettyTextualDescription: String {

return textualDescription

}

}

为协议扩展添加限制条件

在扩展协议的时候，可以指定一些限制条件，只有遵循协议的类型满足这些限制条件时，才能获得协议扩展提供的默认实现。这些限制条件写在协议名之后，使用 where子句来描述，正如 泛型 Where 子句中所描述的。

例如，你可以扩展 Collection协议，适用于集合中的元素遵循了 Equatable协议的情况。通过限制集合元素遵 Equatable协议， 作为标准库的一部分， 你可以使用 ==和 !=操作符来检查两个元素的等价性和非等价性。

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

如果集合中的所有元素都一致，allEqual()方法才返回 true。

看看两个整数数组，一个数组的所有元素都是一样的，另一个不一样：

let equalNumbers = [100, 100, 100, 100, 100]

let differentNumbers = [100, 100, 200, 100, 200]

由于数组遵循 Collection而且整数遵循 Equatable，equalNumbers和 differentNumbers都可以使用 allEqual()方法。

print(equalNumbers.allEqual())

// 打印 "true"

print(differentNumbers.allEqual())

// 打印 "false"

注意

如果一个遵循的类型满足了为同一方法或属性提供实现的多个限制型扩展的要求， Swift 会使用最匹配限制的实现。
