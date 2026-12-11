# 第一章 · C# 语言核心

> 语言地基章，需要深入理解。每个点都可能往下挖两层。
> 模板：核心要点 → 深度问答 → 代码示例 → 自查问答

---

## 1.1 值类型 vs 引用类型

### 核心要点

**先纠正一个最常见的错误说法**：❌「值类型存在栈上，引用类型存在堆上」。

✅ 正确理解：**存储位置取决于变量"声明在哪里"，不取决于它是值类型还是引用类型。**

- 一个**值类型变量**，它的数据就**内联**在它所在的那个容器里：
  - 作为方法**局部变量** → 在**栈**上
  - 作为**类的字段** → 在**堆**上（跟着那个对象一起）
  - 作为**数组元素** → 在堆上（数组对象在堆上，元素内联其中）
- 一个**引用类型变量**本身，在栈上/堆上存的是一个**引用（指针）**，而它指向的**对象实例永远在堆上**。

一句话：**对象实例（引用类型的对象）永远在堆上；"值类型在栈上"只是"局部变量值类型在栈上"的简化说法。**

| 类别 | 例子 | 谁在堆 | 谁在栈 |
|------|------|--------|--------|
| 引用类型 | class / string / 数组 / 委托 | 对象实例 | 引用变量（局部时） |
| 值类型 | int / double / struct / enum / bool | 只有被装箱时 | 局部变量本身 |

**为什么要有值类型**：避免堆分配和 GC 压力（大数组的 int 如果每个都上堆，GC 直接崩）。代价是**拷贝语义**——赋值/传参是复制整个值。

**栈 vs 堆的核心差异**：
- 栈：分配/释放快（移动栈指针），容量小，随线程，自动回收。
- 堆：分配需内存管理，大，全局共享，靠 GC 回收，有碎片问题。

### 深度问答

> **Q：一个 int 变量在栈上还是堆上？一个 class 对象呢？**

解析顺序（讲清楚原理，而不是背口诀）：
1. 先纠正：这个问题的答案**不由类型决定，由变量所在位置决定**。
2. int 作为局部变量 → 栈；作为类字段 → 在堆（随对象）；作为数组元素 → 在堆。
3. class 的**引用变量**可能在栈（局部时），但**对象实例永远在堆上**。
4. 补一句"除非装箱"——值类型装箱后进堆。

> **Q：struct 和 class 怎么选？**

解析：struct 适合**小、短命、值语义**的数据（如 Point、Money、坐标），避免频繁堆分配；但 struct 有拷贝成本（大 struct 传参要复制），且不能继承。class 适合有身份、有行为、需要继承/多态、生命周期长的对象。经验阈值：**超过 ~16~24 字节的 struct 就要慎重**，传参用 `in` 避免拷贝。

### 代码示例

```csharp
struct Point    { public int X, Y; }   // 值类型
class  RefPoint { public int X, Y; }   // 引用类型

void Demo()
{
    Point    a = new Point { X = 1 };  // a 的数据在栈上
    Point    b = a;                    // 复制整个值：b 是独立副本
    b.X = 99;
    Console.WriteLine(a.X);            // 1  ← a 不受影响

    RefPoint c = new RefPoint { X = 1 }; // c 引用在栈，对象实例在堆
    RefPoint d = c;                      // 复制的是引用，c d 指向同一对象
    d.X = 99;
    Console.WriteLine(c.X);            // 99 ← 同一对象，被改了
}
```

### 自查问答

**Q1：`Point` 明明是用 `new` 创建的，为什么说它在栈上？**
解析：`new` 只是调用构造函数初始化。对值类型，它不会触发堆分配——变量本身在哪就在哪初始化。`new` 之于 struct ≈"初始化"，不是"堆分配"。

**Q2：把 struct 放进 `List<Point>` 会怎样？**
解析：元素内联在 List 内部的数组中（堆上连续存储），不会每个 Point 单独装箱，这正是 struct 数组的性能优势。

---

## 1.2 装箱 / 拆箱（Boxing / Unboxing）

### 核心要点

- **装箱**：值类型 → `object`（或接口）引用。过程：**堆分配**一个新对象 + **拷贝**值进去。
- **拆箱**：`object` → 值类型。过程：**先检查类型**是否匹配，再把值拷贝出来。类型不对抛 `InvalidCastException`。

**开销来源**：
1. **堆分配**（每次装箱一个新对象）
2. **内存拷贝**
3. **GC 压力**（装箱对象最终要被回收）

**高频隐式装箱场景**（坑）：
```csharp
ArrayList list = new ArrayList();
list.Add(42);              // 隐式装箱：int → object
int x = (int)list[0];      // 拆箱

// 字符串拼接里也装箱
string s = "value=" + 42;  // 42 装箱（现代 C# 有优化，但语义上算）

// 值类型当 object/接口参数
void Print(object o) {}
Print(42);                 // 装箱

// 老式 string.Format 的 {0} 参数
```

**避免方式**：泛型（`List<int>` 直接存 int，不装箱）、用 `EqualityComparer<T>.Default`、用 `TryFormat` / `Span` 做字符串。

### 深度问答

> **Q：装箱拆箱的开销在哪？怎么避免？**

解析：开销 = 堆分配 + 拷贝 + GC 压力。拆箱还有类型检查。避免手段核心是**用泛型消除到 object 的转换**——`List<T>` 取代 `ArrayList`，泛型方法取代 object 参数。也可以提一下 `ref struct` / `Span<T>` 完全避开。

> **Q：下面这段循环哪里在装箱？**
> ```csharp
> var list = new List<object>();
> for (int i = 0; i < 1000; i++) list.Add(i);
> ```
解析：`list.Add(i)` 每次都把 `int` 装箱成 `object`，1000 次堆分配 + 1000 个装箱对象。改成 `List<int>` 即可零装箱。

### 代码示例

```csharp
object boxed = 42;     // 装箱：堆上新建对象，拷贝 42
int unboxed  = (int)boxed; // 拆箱：检查类型 + 拷回

// 拆箱类型必须精确匹配
object o = 42;
// long bad = (long)o;   // ❌ InvalidCastException（object 里其实是 int）

// 泛型零装箱对比
List<int>    noBox = new();   // ✅ 直接存 int
List<object> boxes = new();   // ❌ 每次 Add(int) 都装箱
```

### 自查问答

**Q1：`(int)o` 拆箱时，`o` 里装的是 `int` 但值超出范围会怎样？**
解析：不会——装进去时就是 int，拆出来还是 int，没有溢出问题。真正会抛异常的是**类型不匹配**，比如箱子里是 `int` 你当 `long` 拆。

**Q2：`int?`（Nullable）装箱时箱什么？**
解析：有值就箱底层 int；是 null 则得到 null 引用（不产生装箱对象）。

---

## 1.3 ref / in / out 修饰符

### 核心要点

三者都让方法**按引用传递**（传地址而非拷贝），但语义不同：

| 修饰符 | 读 | 写 | 调用前是否必须初始化 | 典型用途 |
|--------|----|----|----------------------|----------|
| `ref`  | ✅ | ✅ | 必须已初始化 | 双向读写，如 `ref int x` |
| `in`   | ✅ | ❌ | 必须已初始化 | 只读大 struct 传参，避免拷贝 |
| `out`  | ❌ | ✅（方法内必须赋值） | 不需要 | 返回多个值，`int.TryParse(s, out n)` |

**易错点**：
- `out` 参数：方法**必须**在返回前给它赋值，否则编译错误；调用方传进来的值会被忽略。
- `in` 参数：编译器可能仍会拷贝（对某些类型），但语义上是只读引用，能降低大 struct 拷贝成本。
- `ref`/`out` **不能用于 async 方法**、不能用于 lambda 捕获、不能用于迭代器。
- `ref` 与重载：`ref` 和 `out` 不能仅靠它俩区分重载（`ref`/`out` 不算签名差异）。

### 深度问答

> **Q：ref 和 out 的区别？**

解析：`ref` 要求调用前初始化，可读可写，是"进也用它出也用它"；`out` 不要求初始化，但方法内必须赋值，语义是"专门用来输出的"。经典场景：`ref` 用于交换/累加，`out` 用于 TryParse 这种"成功返回值 + 输出结果"模式。

> **Q：为什么 TryParse 用 out 而不是返回 nullable？**

解析：历史与性能：`int?` 会引入 Nullable 结构体和装箱压力，而 `out` + bool 返回零分配，且语义清晰（bool 表示成败）。现代也可用 `int.TryParse(s, out var n)` 内联声明。

### 代码示例

```csharp
void Swap(ref int a, ref int b)      { (a, b) = (b, a); }        // ref 读写
bool TryHalf(int x, out int result)  { result = x / 2; return x % 2 == 0; }
void ReadBig(in BigStruct s)         { var copy = s; /* s 只读 */ }

// 调用
int p = 1, q = 2;
Swap(ref p, ref q);

if (int.TryParse("42", out var n)) { /* 用 n */ }
```

### 自查问答

**Q1：`in` 参数能防止调用方意外修改吗？**
解析：能，方法内不能给 `in` 参数赋值（编译期报错）。它是"只读引用"，主要目的就是省掉大 struct 的拷贝。

**Q2：`ref return`（引用返回）是什么？**
解析：方法可以返回一个引用（`ref int GetSlot()`），调用方直接拿到原存储位置的引用，能原地修改。详见 1.8 的 Span 部分场景。

---

## 1.4 面向对象三特性 & 多态支撑开闭原则

### 核心要点

三特性：**封装、继承、多态**。真正要讲透的是**多态怎么落地"开闭原则"**。

- **封装**：隐藏实现细节，只暴露必要接口。价值：可替换、可演进、防误用。
- **继承**：`is-a` 关系，复用 + 扩展。⚠️ 优先组合而非继承（继承耦合强）。
- **多态**：**同一个接口/基类引用，调用到不同的实现**。两种形式：
  - **编译期多态**（重载 overload）：编译时决定调哪个方法。
  - **运行时多态**（重写 override）：靠**虚方法表(vtable)** 在运行时**动态派发**。

**多态如何支撑开闭原则**：
> 开闭原则 = **对扩展开放，对修改关闭**。
> 你写一段"针对抽象"的代码（依赖接口/基类），未来新增实现时，**不用改这段代码**，只加一个新类即可。这就是"扩展开放、修改关闭"。

例：支付流程依赖 `IPaymentProcessor`，新增"微信支付"时，订单逻辑一行不改，只加一个 `WeChatProcessor : IPaymentProcessor`。

**关键机制（深挖点）：虚方法动态派发**
- 虚方法调用时，CLR 通过对象的**方法表指针**找到实际类型的方法，这叫 **dynamic dispatch**。
- `sealed` / `new` 会打断虚派发（`new` 是隐藏而非重写，依据**引用类型**调用，不依据运行时类型——坑）。

### 深度问答

> **Q：多态是怎么实现开闭原则的？**

解析：开闭原则要求新增功能不改老代码。多态通过"依赖抽象"做到——业务代码面向接口/基类编程，运行时按实际对象派发。新增实现只是"扩展"一个新类，老代码因为依赖的是抽象，完全不用改。这就是运行时多态把"变化点"隔离在新增类里。

> **Q：override 和 new 的区别？**

解析：`override` 是**重写虚方法**，按对象**运行时类型**派发（真多态）；`new` 是**隐藏**基类同名成员，按**引用类型**调用（编译期决定），是坑。用 `new` 隐藏虚方法往往会得到反直觉结果。

### 代码示例

```csharp
abstract class Shape { public abstract double Area(); }
class Circle : Shape { public double R; public override double Area() => Math.PI * R * R; }
class Square : Shape { public double S; public override double Area() => S * S; }

// 针对抽象编程：新增形状不改这里
double TotalArea(IEnumerable<Shape> shapes) => shapes.Sum(s => s.Area());

// override vs new 的坑
class Base { public virtual string Who() => "Base"; }
class Hook : Base { public new string Who() => "Hook"; }
class Over : Base { public override string Who() => "Over"; }

Base b1 = new Hook(); Console.WriteLine(b1.Who()); // Base  ← new 隐藏，按引用类型
Base b2 = new Over(); Console.WriteLine(b2.Who()); // Over  ← override，按运行时类型
```

### 自查问答

**Q1：接口和抽象类怎么选？**
解析：抽象类表达 `is-a`、可带实现和状态、单继承；接口表达"能力/契约"、多实现、无状态（默认实现是补充）。原则：**定义能力用接口，共享实现用抽象类/基类**。需要多继承语义（一个类实现多个能力）只能靠接口。

**Q2：不加 `virtual` 的方法能被 override 吗？**
解析：不能。只能重写 `virtual`/`abstract`/已被 `override` 的成员。非虚方法没有 vtable 槽位，无法动态派发。

---

## 1.5 泛型

### 核心要点

泛型 = **类型参数化**：写一次代码，适配多种类型，**编译期类型安全 + 零装箱 + 代码复用**。

**泛型约束（constraints）**（要点，要能列全）：

| 约束 | 含义 |
|------|------|
| `where T : class` | 引用类型 |
| `where T : struct` | 非空值类型 |
| `where T : new()` | 有无参构造函数（须放最后） |
| `where T : BaseClass` | 继承自某基类 |
| `where T : IInterface` | 实现某接口 |
| `where T : notnull` | 非 null（配合可空引用类型） |
| `where T : unmanaged` | 非托管类型（无引用字段，用于指针/互操作） |
| `where T : System.Enum` / `Delegate` | 限定为枚举/委托 |

**泛型 vs object 方案——为什么泛型快**：
- object 方案：每次存取都**装箱/拆箱** + 类型转换。
- 泛型：CLR 为**值类型**的每个封闭泛型**生成专门代码**（如 `List<int>` 内是真正的 int 数组），零装箱；**引用类型**共享同一份代码（因为引用大小相同）。
- 类型安全在编译期检查，避免运行时 `InvalidCastException`。

**协变 / 逆变（in / out）（进阶重点）**：
- 只能用在**接口**和**委托**上，且只作用于**类型参数**。泛型类不支持。
- `out T` = **协变**：`T` 只出现在**输出位置**（返回值）。`IEnumerable<out T>`，所以 `IEnumerable<string>` 可赋给 `IEnumerable<object>`。
- `in T` = **逆变**：`T` 只出现在**输入位置**（参数）。`IComparer<in T>`，所以 `IComparer<object>` 可赋给 `IComparer<string>`。
- 记忆法：`out` 出去（产出，子类→父类方向），`in` 进来（消费，父类→子类方向）。

### 深度问答

> **Q：泛型为什么比 object 快？**

解析：object 方案每次要装箱拆箱 + 类型检查，有堆分配和 GC 压力；泛型对值类型在 JIT 时生成专用代码（真实 int 数组），零装箱零转换，且编译期类型安全。引用类型共享代码，也没额外开销。

> **Q：协变和逆变是什么？举个真实例子。**

解析：协变(out)：把 `IEnumerable<string>` 当 `IEnumerable<object>` 用——因为"能读出 string 就一定读得出 object"，安全。逆变(in)：把 `IComparer<object>` 当 `IComparer<string>` 用——因为"能比较任意 object 的比较器，当然能比较两个 string"，安全。反之则不安全（会往 string 容器塞 object）。数组虽然也协变，但运行时才检查，容易 `ArrayTypeMismatchException`。

### 代码示例

```csharp
// 泛型约束
T Create<T>() where T : new() => new T();

// 协变：IEnumerable<out T>
IEnumerable<string> strs = new[] { "a", "b" };
IEnumerable<object> objs = strs;              // ✅ 协变成立

// 逆变：IComparer<in T>
IComparer<object> objCmp = Comparer<object>.Default;
IComparer<string> strCmp = objCmp;            // ✅ 逆变成立

// 自定义协变接口
interface IProducer<out T> { T Produce(); }   // T 只在返回值 → 协变
interface IConsumer<in T>  { void Consume(T t); } // T 只在参数 → 逆变
```

### 自查问答

**Q1：为什么 `List<object>` 不能接收 `List<string>`？**
解析：`List<T>` 既是生产者也是消费者（有 Add(T) 也有 T this[]），同时用 in/out 就互斥，所以泛型类不支持变体。否则能 `List<string>` 当 `List<object>` 用后往里 Add 一个 int，就破坏了类型安全。

**Q2：`where T : new()` 和反射 `Activator.CreateInstance` 比好在哪？**
解析：`new()` 约束在编译期保证有公共无参构造，直接 `new T()` 生成高效 IL；反射有运行时开销。前者也避免了"运行到这行才报错"。

---

## 1.6 委托与事件

### 核心要点

- **委托(delegate)**：类型安全的**方法引用**（"函数指针 + 类型检查"）。可指向静态/实例方法，签名必须匹配。
- **多播委托**：委托内部维护一个**调用列表**，`+=` 追加、`-=` 移除。调用时**按顺序依次执行所有目标**（`MulticastDelegate`）。
  - 返回值：多播调用**只返回最后一个**目标的结果（所以有返回值的多播很少用）。
  - 异常：某目标抛异常，**后续目标不再执行**。
- **事件(event)**：本质是**对委托字段的封装**。外部**只能 `+=` / `-=`**，不能直接调用、不能赋 null、不能读取订阅者。这是"发布-订阅"的安全模式，防止外部随意触发或清空别人的处理器。

**Func / Action / Predicate 的演进**：
- C# 早期：每种签名都得自定义 `delegate void MyHandler(...)`，样板代码多。
- C# 3.5+：内置泛型委托——`Action<T...>`（无返回值）、`Func<T..., TResult>`（有返回值，最后一个泛型参数是返回类型）、`Predicate<T>`（返回 bool）。
- 结果：**绝大多数场景不用再自定义委托**，直接用内置的，可读性和复用更好。

**记忆**：`Action` = 干完就完（void）；`Func` = 有产出（最后一个泛型参数是返回值）。

### 深度问答

> **Q：事件和委托什么关系？为什么要用事件而不是公开委托字段？**

解析：事件就是"加了访问限制的委托"。如果公开成委托字段，外部代码可以 `myDelegate = null` 清空所有订阅者，或者直接 `myDelegate()` 越权触发，破坏封装。事件对外只开放 `+=`/`-=`，只有声明方能在类内部触发，保证了"订阅者只能订阅，不能触发或篡改别人"。

> **Q：多播委托调用时某个订阅者抛异常会怎样？**

解析：默认会中断——异常沿调用列表传播，**后面的订阅者不会执行**。要全部执行可以手动遍历 `GetInvocationList()` 逐个 try/catch。这也是它在健壮性上需要注意的点。

### 代码示例

```csharp
class Button
{
    // event 封装：外部只能 += / -=
    public event EventHandler? Clicked;

    public void SimulateClick() => Clicked?.Invoke(this, EventArgs.Empty);
}

// Func / Action
Func<int, int, int> add  = (a, b) => a + b;
Action<string>       log  = s => Console.WriteLine(s);
Predicate<int>       isPos = n => n > 0;

// 多播：调用列表
Action multi = () => Console.WriteLine("A");
multi += () => Console.WriteLine("B");
multi();  // A 然后 B

// 手动遍历容错
foreach (var d in multi.GetInvocationList())
    try { d.DynamicInvoke(); } catch { /* 记录 */ }
```

### 自查问答

**Q1：`event` 能和 `+=` 一个 lambda 后再 `-=` 掉吗？**
解析：不能可靠移除——每次写 `{...}` 都产生**新的委托实例**，`-=` 按相等性找不到就无效。需先把它存成变量再 `+=`/`-=`。

**Q2：委托是不可变的吗？**
解析：是。`d += handler` 实际是 `d = (Action)Delegate.Combine(d, handler)`，返回**新委托**，原委托不变。所以委托可以安全地跨线程读取。

---

## 1.7 接口演进：默认实现 & 接口隔离

### 核心要点

**接口默认实现（DIM，C# 8+）**：
- 接口方法可以带方法体作为**默认实现**，实现类不实现也能用。
- 目的：**演进接口时不破坏现有实现者**（给老接口加方法，老实现类不用改）。
- 注意：**默认实现只能通过接口引用调用**，不能通过类引用调用（因为它不是类成员）。实现类如果自己也实现了，用自己的。
- 慎用：容易造成"类里看不到这个方法"的困惑，且 vtable 更复杂。

**接口隔离原则（ISP）**：
- 客户端不应被迫依赖它不用的方法。**接口要小而专**，而不是一个大而全的接口。
- 坏味道：一个接口 20 个方法，某个实现类只用到 3 个，其余全 `throw NotImplementedException`——这就是接口太胖。

### 深度问答

> **Q：接口默认实现有什么用？坑在哪？**

解析：用于**向后兼容地演进接口**（给库接口加方法不破坏用户实现）。坑：只能通过接口引用调用；类和接口里出现"同名方法看不到"的困惑；它引入的不是传统接口的纯抽象，实现层次容易乱。团队协作中要约定清楚，别滥用。

> **Q：接口该多细？**

解析：按"**使用方需要什么**"来切，遵循 ISP。宁可多个小接口（如 `IReadable` / `IWritable`）让人按需实现，也不要一个臃肿接口逼所有人实现一堆空方法。小接口也更好 Mock、更好组合。

### 代码示例

```csharp
interface ILogger
{
    void Log(string msg);
    // 默认实现：老实现者不用改
    void LogError(string msg) => Log("[ERROR] " + msg);
}

class ConsoleLogger : ILogger
{
    public void Log(string msg) => Console.WriteLine(msg);
    // 没实现 LogError，用接口默认的
}

ILogger l = new ConsoleLogger();
l.LogError("boom");   // ✅ 通过接口引用调用默认实现
// ((ConsoleLogger)l).LogError(...)  // ❌ 类上根本没有该方法
```

### 自查问答

**Q1：默认实现算不算"多继承"？**
解析：语义上接近（接口能带实现），但 CLR 上它落在接口自己的方法里，调用需通过接口引用；和类的继承体系是分开的，不是经典的多重继承语义。

**Q2：什么情况反而不该用接口隔离？**
解析：过度拆分会造成接口爆炸、导航困难；如果一组方法**总是**一起用，硬拆反而不自然。以"是否会独立演化、是否总被同时使用"判断。

---

## 1.8 现代语法特性（C# 8~12）

### 核心要点

**可空引用类型（Nullable Reference Types，C# 8）**：
- `string?` 表示可空，`string` 表示非空。**这是编译期静态分析**，运行时无保证（不会自动 null 检查）。
- 用 `#nullable enable` 开启，警告级别提示可能的 NRE；`!` 告诉编译器"我保证非空"（**空 forgiveness**，是断言，滥用会掩盖 bug）。
- 价值：把"空引用 bug"提前到编译期。

**record（C# 9 / record struct C# 10）**：
- 引用类型，自带**值相等**（按字段比较 `Equals`/`GetHashCode`）、`ToString` 友好、`with` 表达式生成副本、不可变（init-only）。
- 适合 **DTO / 值对象 / 消息**。`record struct` 是值类型的 record。

**模式匹配的演进**：
- `is` 类型模式 + 属性模式 + 位置模式 + `switch` 表达式 + 关系模式 + list 模式（C# 11）。

**Span<T> / Memory<T>（C# 7.2 / 7.3+，后续增强）**：
- `Span<T>`：**栈上**的连续内存切片（数组/栈内存/非托管内存），`ref struct`——**不能装箱、不能做堆字段、不能跨 await**。零分配切片。
- `Memory<T>`：**可存堆、可跨 await** 的版本（返回 `Span` 来做实际运算）。

### 深度问答

> **Q：record 和 class 的核心区别？什么时候用？**

解析：record 的核心是**值相等 + 不可变 + with**。两个 record 字段相同就相等（class 默认引用相等）。适合 DTO、事件、值对象、配置项这类"数据载体"。行为复杂、可变、有身份的实体还是用 class。

> **Q：Span 为什么不能跨 await？Memory 又是干嘛的？**

解析：`Span<T>` 是 `ref struct`，指向栈/连续内存，生命周期受限于当前栈帧，编译器禁止它进堆字段或跨越 await（否则栈帧销毁后引用悬空）。需要异步里持有切片就用 `Memory<T>`（可存堆），真正计算时再 `.Span` 取用。

> **Q：可空引用类型运行时真的防 NRE 吗？**

解析：不。它只是编译期静态流分析 + 警告，运行时和普通引用没区别，反射/动态/外部 JSON 反序列化照样能塞 null 进来。它是"减少"而非"杜绝"，边界输入仍需运行时校验。

### 代码示例

```csharp
#nullable enable
string  name  = "ok";
string? nickname = null;          // 明确标注可空
// Console.WriteLine(name.Length);   // ✅ 非空，不警告
// Console.WriteLine(nickname.Length); // ⚠️ 可能为空的解引用，警告

// record：值相等 + with
public record Money(decimal Amount, string Currency);
var a = new Money(10, "CNY");
var b = new Money(10, "CNY");
Console.WriteLine(a == b);          // True（值相等）
var c = a with { Amount = 20 };     // 生成副本，只改一个字段

// 模式匹配 switch 表达式
string Describe(object o) => o switch
{
    int n when n < 0     => "负整数",
    int n                => $"整数 {n}",
    string { Length: 0 } => "空字符串",
    string s             => $"字符串 {s}",
    null                 => "null",
    _                    => "其他"
};

// Span 零分配切片
ReadOnlySpan<char> span = "hello,world".AsSpan();
var head = span[..5];               // "hello"，无字符串分配
```

### 自查问答

**Q1：record 的可变字段能改吗？`init` 和 `set` 区别？**
解析：默认 record 用 `init`（只能在初始化时赋值），`with` 生成新对象。想可变可显式声明 `set` 或 `{ get; set; }`，但那就放弃了不可变优势。

**Q2：`Span<T>` 能做类的字段吗？**
解析：不能。`ref struct` 禁止作为堆对象字段、禁止装箱、禁止在 lambda 捕获。所以它只能活在栈上/方法内——这正是它零分配但生命周期受限的原因。

---

## 1.9 LINQ：延迟执行 & IQueryable vs IEnumerable

### 核心要点

**延迟执行（Deferred Execution）**：
- 大部分 LINQ 操作符（`Where`、`Select`、`OrderBy`…）**只是构建一个查询描述**，**真正枚举时才执行**（`foreach` / `ToList` / `Count` / `First` 时）。
- **坑**：每次枚举都会**重新执行**；循环里用延迟查询可能重复查库/重复计算；闭包变量在枚举时取"当时最新值"。

**立即执行的操作符**：`ToList` / `ToArray` / `ToDictionary` / `Count()` / `Sum` / `Max` / `First` 等"产生单个结果或集合"的。

**IEnumerable vs IQueryable**（核心区别）：

| | `IEnumerable<T>` | `IQueryable<T>` |
|---|---|---|
| 执行位置 | **内存中**（客户端） | **表达式树 → 翻译成 SQL 在数据库执行** |
| 底层 | 委托 | **表达式树 `Expression<Func<...>>`** |
| 适合 | 内存集合、聚合后的小数据 | 远程数据源（EF Core / LINQ to SQL） |
| 性能坑 | 数据先全量拉到内存再过滤 | 可把 `Where` 下推到数据库，减少传输 |

**表达式树**：`IQueryable` 把 lambda **编译成表达式树对象**（可被分析、翻译成 SQL），而不是直接编译成 IL 委托。EF Core 解析这棵树生成 SQL。

**关键坑**：把 `IQueryable` **过早 `.ToList()` 或 `.AsEnumerable()`**，会让后续过滤在**内存**里跑——本该在数据库做的 `WHERE` 变成"全表拉到内存再筛"，这就是性能杀手。

### 深度问答

> **Q：LINQ 什么时候执行？为什么 `x.Where(...)` 不当场过滤？**

解析：默认**延迟执行**——`Where` 只返回一个描述查询的对象，真正过滤发生在枚举时。这样能组合查询、把多个操作合并、让 IQueryable 把整条链翻译成一条 SQL。代价是"多次枚举会多次执行"，需要缓存结果就提前 `ToList()`。

> **Q：IEnumerable 和 IQueryable 的区别？什么样的代码会导致性能问题？**

解析：IEnumerable 在内存执行（委托），IQueryable 用表达式树在数据源执行（数据库）。典型性能坑：对 IQueryable 过早 `ToList()`/`AsEnumerable()`，导致后续 `Where` 在内存跑，把整表拉进应用。应把过滤/分页**下推到数据库**，最后才物化。

### 代码示例

```csharp
// 延迟执行：这里还没执行
var q = list.Where(x => { Console.WriteLine("检查 " + x); return x > 1; });

Console.WriteLine("--- 开始枚举 ---");
foreach (var x in q) { }   // 这时才打印"检查..."

// 闭包坑：捕获的是变量，不是值
var queries = new List<Func<int>>();
for (int i = 0; i < 3; i++) queries.Add(() => i);
foreach (var f in queries) Console.Write(f() + " "); // 3 3 3（不是 0 1 2）

// IQueryable：下推数据库
IQueryable<Order> q2 = db.Orders
    .Where(o => o.Amount > 100)   // → SQL WHERE
    .OrderBy(o => o.Id)
    .Take(20);                     // → SQL TOP / LIMIT
var page = q2.ToList();           // 到这里才执行，且已分页

// 反例（性能杀手）
var bad = db.Orders.AsEnumerable()   // ❌ 过早转内存
           .Where(o => o.Amount > 100); // 全表拉到内存再筛
```

### 自查问答

**Q1：为什么下面的循环输出全是 3？**
```csharp
var fns = new List<Func<int>>();
for (int i = 0; i < 3; i++) fns.Add(() => i);
```
解析：闭包捕获的是**变量 i** 本身，不是当时的值。循环结束后 i=3，所有委托读到的都是同一个 i。修正：循环体内 `int copy = i;` 再捕获 copy。

**Q2：`Count()` 和 `.Count` 有什么区别？**
解析：`.Count` 属性是集合已知大小时直接读（O(1)）；`Count()` 是 LINQ 方法，对 IEnumerable 可能要**枚举一遍**（O(n)）。对 IQueryable 的 `Count()` 会发 `SELECT COUNT(*)`。

**Q3：`First()` 和 `FirstOrDefault()` 区别？**
解析：`First()` 空集合抛 `InvalidOperationException`；`FirstOrDefault()` 返回默认值（引用类型 null，值类型 default）。要明确区分"必须有"与"可能没有"的语义。

---

## 1.10 本章综合自测

> 用法：让 Claude「用这一节抽查我，我答，你点评」。
> 先自己答，再看参考解析。

### A 组 · 内存与类型

**A1. "值类型在栈上，引用类型在堆上"这句话对吗？**
> 不严谨。存储位置由**变量声明位置**决定，不由类型决定。值类型作为局部变量在栈、作为字段/数组元素在堆；引用类型的**对象实例永远在堆**，引用变量本身可能在栈。加上"装箱则进堆"。

**A2. 装箱的开销具体是什么？给出 3 种高频隐式装箱场景。**
> 开销：堆分配 + 值拷贝 + GC 压力（拆箱还有类型检查）。场景：①值类型传入 `object`/接口参数；②非泛型集合 `ArrayList`；③`string.Format` / 字符串拼接中的值参数（语义上）。避免：泛型、`Span`/`TryFormat`。

**A3. `struct` 一定比 `class` 快吗？**
> 不一定。struct 省了堆分配和 GC，但有**拷贝成本**：大 struct 传参/赋值会复制整个值。大 struct 反而更慢。规律：小、短命、值语义用 struct；大或有身份用 class；大 struct 传参用 `in`。

### B 组 · 泛型与变体

**B1. 协变和逆变，各举一个 BCL 里的例子，并解释方向。**
> 协变 `out`：`IEnumerable<out T>`，`IEnumerable<string>`→`IEnumerable<object>`（子→父，产出）。逆变 `in`：`IComparer<in T>`，`IComparer<object>`→`IComparer<string>`（父→子，消费）。

**B2. 为什么数组协变是"危险"的？**
> 数组协变在**运行时**才检查：`object[] a = new string[1]; a[0] = 42;` 编译通过但运行抛 `ArrayTypeMismatchException`。泛型接口的变体是**编译期**静态安全，没这问题。

**B3. 泛型约束 `where T : struct` 和 `where T : class` 能否同时用？**
> 不能，它们互斥。但 `where T : class, new()` 可以叠加（引用类型 + 无参构造）。

### C 组 · 委托事件 & 接口

**C1. 事件为什么不能从类外部触发？**
> 因为 `event` 把委托字段封装了，外部只能 `+=`/`-=`。只有声明类内部能调用 `Invoke`。这防止外部越权触发或篡改订阅者列表。

**C2. 多播委托某订阅者抛异常，其他订阅者会执行吗？**
> 默认不会，异常会中断调用列表。需遍历 `GetInvocationList()` 逐个 try/catch 才能隔离。

**C3. 接口默认实现的调用限制是什么？**
> 只能通过**接口引用**调用，类引用上不存在该成员（除非类自己实现）。因为默认实现属于接口，不在类的成员表里。

### D 组 · 现代语法 & LINQ

**D1. record 的相等性怎么实现的？`with` 做了什么？**
> record 按**所有字段**生成 `Equals`/`GetHashCode`（值相等），`ToString` 显示字段。`with` 用"克隆 + 改指定属性"生成**新对象**，原对象不变（不可变风格）。

**D2. LINQ 延迟执行会导致什么线上问题？怎么规避？**
> ①同一查询多次枚举 → 多次查库/重复计算；②闭包捕获变量 → 结果随变量变化；③在热点路径反复构建查询。规避：需要固定结果就 `ToList()` 物化一次；闭包捕获当次副本；IQueryable 尽量把过滤下推数据库。

**D3. 一段 EF Core 代码"接口慢"，你怎么初步定位是不是 LINQ 的锅？**
> 看生成的 SQL（`ToQueryString()` / 日志）：①是否过早 `ToList`/`AsEnumerable` 导致全表加载；②是否 N+1（循环里查库）；③是否缺分页/索引；④表达式是否无法翻译导致客户端评估。先看 SQL 再优化。

---

## 本章速记卡（快速回顾）

- 值/引用：**对象实例永远在堆**；值类型位置看声明处；装箱 = 堆分配 + 拷贝 + GC。
- 泛型：值类型**专用代码零装箱**；`out` 协变(产出)、`in` 逆变(消费)；泛型类不变体。
- 多态 → 开闭原则：**依赖抽象，新增实现不改老代码**；override 按运行时类型，new 按引用类型。
- 委托 vs 事件：事件 = 封装委托，外部只能 +=/-=；多播踩异常会中断。
- 接口演进：默认实现只能通过接口引用调用；接口要小而专（ISP）。
- record：值相等 + with + 不可变，适合 DTO/值对象。
- Span：ref struct，栈上、不装箱、不跨 await；异步用 Memory。
- LINQ：延迟执行(枚举才跑) + 闭包坑；IQueryable 表达式树下推数据库，**别过早 ToList**。

---

*上一章：无（这是第一章） · 下一章：[02-运行时与底层.md](02-运行时与底层.md)（待写）*
