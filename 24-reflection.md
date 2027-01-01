# Рефлексия в C++26

*Лекция 24 · 19 декабря 2026 года · 70 мин*

<a id="contents"></a>

## Содержание

| Раздел | Время |
| :----- | :---- |
| [Что в C++ называется рефлексией](#part-1) | [00:05] |
| [Какие задачи требуют повторять описание типа](#part-2) | [03:14] |
| [X-макросы и Boost.Describe](#part-3) | [07:15] |
| [Как получить имена значений без макроса](#part-4) | [09:57] |
| [Внешние генераторы и генерация, встроенная в компилятор](#part-5) | [13:42] |
| [`std::meta::info` и оператор рефлексии](#part-6) | [18:28] |
| [Что можно написать справа от `^^`](#part-7) | [22:18] |
| [Почему для разных сущностей используется один тип](#part-8) | [24:43] |
| [Операции над отражениями](#part-9) | [26:36] |
| [Обратное преобразование, или сплайсинг](#part-10) | [28:01] |
| [Доступ к полям агрегата по индексу](#part-11) | [31:02] |
| [`template for` и раскрытие последовательности](#part-12) | [32:15] |
| [Хеширование полей через `template for`](#part-13) | [35:45] |
| [Как перенести результат константного вычисления в программу](#part-14) | [36:48] |
| [Какие данные действительно нужны во время выполнения](#part-15) | [40:11] |
| [`define_static_array`, `define_static_string` и `define_static_object`](#part-16) | [45:06] |
| [`to_string` и `from_string` для произвольного перечисления](#part-17) | [47:37] |
| [Какие члены класса видны при рефлексии](#part-18) | [50:21] |
| [Определение агрегата по списку полей](#part-19) | [53:48] |
| [Реализация `tuple` через `define_aggregate`](#part-20) | [55:56] |
| [Почему прямой обход полей в `template for` не компилируется](#part-21) | [57:27] |
| [Печать полей через статический массив отражений](#part-22) | [1:01:06] |
| [Аннотации и имена полей при сериализации](#part-23) | [1:02:27] |
| [Исключения во время компиляции](#part-24) | [1:07:02] |
| [Рекурсивный обход и сочетания аннотаций](#part-25) | [1:08:24] |
| [Отражение псевдонима типа](#part-26) | [1:10:23] |
| [Поддержка рефлексии на момент лекции](#part-27) | [1:11:07] |
| [Возможности генерации кода и вопросы о применении](#part-28) | [1:15:40] |

<a id="part-1"></a>

## 1. Что в C++ называется рефлексией

Одна из крупных возможностей C++26 — рефлексия. Лектор оговаривает, что на момент записи её поддержка в компиляторах экспериментальная. Возможность проверить одни и те же примеры на нескольких независимых реализациях пока ограничена. <sup>[00:05]</sup>

**Рефлексия** в рассматриваемом смысле позволяет во время компиляции запросить у компилятора информацию о самой программе. Например, узнать базовые классы и члены класса, получить сведения о функции, перечислить именованные значения перечисления. <sup>[01:19]</sup>

Вместе с операциями получения информации появились ограниченные возможности генерации кода. Обычно оба механизма будут использоваться совместно. Сначала программа получает и обрабатывает информацию, затем по результатам вычисления что-то генерирует. <sup>[01:55]</sup>

В разных языках программирования под рефлексией понимаются разные вещи. В частности, так могут называть то, что в C++ относится к RTTI. Здесь речь идёт о вычислениях во время компиляции. <sup>[02:26]</sup>

<a id="part-2"></a>

## 2. Какие задачи требуют повторять описание типа

Первый пример — преобразование перечисления в строку и обратно. Список имён появляется в объявлении `color`, в ветвях `switch` и в проверках входной строки. <sup>[03:14]</sup>

```cpp
enum class color
{
    red,
    green,
    blue,
};

std::string_view to_string(color c)
{
    switch (c)
    {
    case color::red:   return "red";
    case color::green: return "green";
    case color::blue:  return "blue";
    }
    return "<unknown>";
}

std::optional<color> from_string(std::string_view s)
{
    if (s == "red")   return color::red;
    if (s == "green") return color::green;
    if (s == "blue")  return color::blue;
    return std::nullopt;
}
```

При добавлении значения в перечисление нужно помнить об обеих функциях. Можно пропустить ветвь или проверить одно имя и вернуть значение, соответствующее другому имени. Чем больше перечисление, тем больше повторяющегося кода приходится поддерживать. <sup>[03:52]</sup>

### Вывод и чтение структур

Второй пример — вывод структуры. В потоке для каждого поля должны появиться его имя и значение. <sup>[05:17]</sup>

```cpp
struct person
{
    std::string name;
    int age;
    double height;
};

std::ostream& operator<<(std::ostream& os, person const& p)
{
    os << "{\n";
    os << "    name: " << p.name << '\n';
    os << "    age: " << p.age << '\n';
    os << "    height: " << p.height << '\n';
    os << "}\n";
    return os;
}
```

Та же задача возникает при чтении, при сериализации и десериализации в JSON или XML. Для каждой структуры приходится заново перечислять поля в коде обработки данных. <sup>[05:39]</sup>

### Сравнение, обмен и хеширование

В примере `employee` одни и те же поля участвуют в проверке на равенство, в `swap` и в вычислении хеша. <sup>[06:36]</sup>

```cpp
struct employee
{
    std::string name;
    int id;
    std::string department;

    friend bool operator==(employee const& a, employee const& b)
    {
        return a.name == b.name
            && a.id == b.id
            && a.department == b.department;
    }

    friend void swap(employee& a, employee& b) noexcept
    {
        using std::swap;
        swap(a.name, b.name);
        swap(a.id, b.id);
        swap(a.department, b.department);
    }
};
```

В специализации `std::hash` опять перечислены `name`, `id` и `department`. Для каждого поля выполняется одна и та же операция. <sup>[06:51]</sup>

```cpp
template <>
struct std::hash<employee>
{
    std::size_t operator()(employee const& e) const noexcept
    {
        std::size_t seed = 0;
        boost::hash_combine(seed, e.name);
        boost::hash_combine(seed, e.id);
        boost::hash_combine(seed, e.department);
        return seed;
    }
};
```

<a id="part-3"></a>

## 3. X-макросы и Boost.Describe

Для перечисления можно один раз записать весь список значений внутри определения макроса. При каждом использовании списка задаётся свой смысл операции `X`. <sup>[07:15]</sup>

```cpp
#define COLOR_LIST \
    X(red)         \
    X(green)       \
    X(blue)

enum class color
{
#define X(name) name,
    COLOR_LIST
#undef X
};
```

В определении перечисления каждое имя сопровождается запятой. Для преобразования в строку по каждому имени генерируется `case` с `return`. Для обратного преобразования из того же списка генерируются проверки строк. <sup>[07:47]</sup>

```cpp
std::string_view to_string(color c)
{
    switch (c)
    {
#define X(name) case color::name: return #name;
        COLOR_LIST
#undef X
    }
    return "<unknown>";
}

std::optional<color> from_string(std::string_view s)
{
#define X(name) if (s == #name) return color::name;
    COLOR_LIST
#undef X
    return std::nullopt;
}
```

Вариант этого приёма, часто встречающийся в LLVM, — вынести таблицу вызовов макроса в отдельный файл. В каждом месте применения определяется нужный макрос и включается файл с таблицей. Так из одних и тех же данных можно получать разный текст. <sup>[08:09]</sup>

Дублирование списка исчезает, но читать и модифицировать такой код становится сложнее. <sup>[08:47]</sup>

### Описание членов класса библиотечным макросом

В [Boost.Describe](https://www.boost.org/doc/libs/latest/libs/describe/doc/html/describe.html) можно описать базовые классы и члены структуры. Для `person` список базовых классов пуст. <sup>[09:05]</sup>

```cpp
BOOST_DESCRIBE_STRUCT(person, (), (name, age, height))
```

Функцию вывода теперь можно написать для всех типов, для которых доступно такое описание. Через `describe_members` запрашиваются публичные члены. Внутри `mp_for_each` из описания получаются имя и указатель на член. <sup>[09:27]</sup>

```cpp
template <typename T>
    requires boost::describe::has_describe_members<T>::value
std::ostream& operator<<(std::ostream& os, T const& value)
{
    using members =
        boost::describe::describe_members<T, boost::describe::mod_public>;

    os << "{\n";
    boost::mp11::mp_for_each<members>([&](auto member) {
        os << "    " << member.name << ": " << value.*member.pointer << '\n';
    });
    os << "}\n";
    return os;
}
```

Лектор раскрывает макрос в редакторе. Для поля `age` в сгенерированном описании `pointer()` возвращает `&person::age`, а `name()` — строку `"age"`. Аналогичные описания создаются для остальных полей. <sup>[09:40]</sup>

<a id="part-4"></a>

## 4. Как получить имена значений без макроса

[Magic Enum](https://github.com/Neargye/magic_enum) позволяет получать имена значений перечисления, не требуя от пользователя дополнительно описывать их макросами. В файле `ak07-magic-enum.cpp` лектор показывает принцип работы этого приёма. <sup>[09:57]</sup>

В пользовательской части примера снова объявлено обычное перечисление `color`. Общие функции проверяются на существующих и отсутствующих значениях. Лектор отмечает, что файл компилируется, хотя в редакторе ReSharper подчёркивает проверки. <sup>[10:34]</sup>

```cpp
static_assert(to_string(color::red) == "red");
static_assert(to_string(color::blue) == "blue");
static_assert(to_string(static_cast<color>(42)) == "");

static_assert(from_string<color>("green") == color::green);
static_assert(!from_string<color>("yellow"));
```

У компилятора в этом примере нет прямой операции получения имени значения перечисления. Зато MSVC предоставляет `__FUNCSIG__`, строку с сигнатурой текущей функции. В сигнатуре специализации виден и шаблонный аргумент. <sup>[11:06]</sup>

```text
... __cdecl enum_value_name<color::red>(void)
... __cdecl enum_value_name<(enum color)0x3>(void)
```

Если передать значение перечисления как шаблонный аргумент, можно найти часть сигнатуры между известными фрагментами. Для именованного значения в ней будет `color::red`. При числовом представлении без имени пример возвращает пустую строку. <sup>[11:41]</sup>

```cpp
template <auto V>
constexpr std::string_view enum_value_name()
{
    constexpr std::string_view prefix = "enum_value_name<";

    std::string_view s = __FUNCSIG__;
    s = s.substr(s.find(prefix) + prefix.size());
    s = s.substr(0, s.find(">("));

    if (s.contains(')'))
        return {};

    return s.substr(s.find_last_of(':') + 1);
}
```

В других компиляторах отличаются и средства получения сигнатуры, и формат самой строки. Для каждого компилятора можно предусмотреть свой вариант разбора с помощью условной компиляции. <sup>[12:13]</sup>

Остаётся вопрос, для каких значений инстанцировать шаблон. Перебирать все варианты для 32- или 64-битного представления перечисления непрактично. В учебной реализации проверяются числа от 0 до 63. <sup>[12:33]</sup>

```cpp
template <typename E, std::size_t... I>
constexpr auto enum_names_impl(std::index_sequence<I...>)
{
    return std::array{enum_value_name<static_cast<E>(I)>()...};
}

template <typename E>
constexpr auto enum_names = enum_names_impl<E>(std::make_index_sequence<64>{});
```

Получается таблица имён для каждого типа перечисления. По числовому индексу можно получить строку, а при обратном преобразовании пройти по таблице в поисках имени. <sup>[13:00]</sup>

```cpp
template <typename E>
constexpr std::string_view to_string(E value)
{
    auto i = static_cast<std::size_t>(value);
    if (i < enum_names<E>.size())
        return enum_names<E>[i];
    return {};
}

template <typename E>
constexpr std::optional<E> from_string(std::string_view name)
{
    if (name.empty())
        return std::nullopt;

    for (std::size_t i = 0; i != enum_names<E>.size(); ++i)
        if (enum_names<E>[i] == name)
            return static_cast<E>(i);

    return std::nullopt;
}
```

Такой способ работает, но опирается на конкретное строковое представление сигнатуры и на ограничение диапазона перебора. <sup>[13:22]</sup>

<a id="part-5"></a>

## 5. Внешние генераторы и генерация, встроенная в компилятор

Для более сложных задач используются отдельные языки описания данных и генераторы кода. В [примере Protocol Buffers для C++](https://protobuf.dev/getting-started/cpptutorial/) показано описание `Person` с полями `name`, `id` и `email`, вложенным `PhoneType`, сообщением `PhoneNumber` и повторяющимся полем `phones`. В `AddressBook` хранится последовательность `Person`. <sup>[13:42]</sup>

В ответ на замечание о [`BOOST_CURRENT_FUNCTION`](https://www.boost.org/doc/libs/latest/libs/assert/doc/html/assert.html#boost_current_function) лектор возвращается к примеру с сигнатурой. Даже если предоставить общий для компиляторов способ получить строку, форматирование у разных компиляторов остаётся разным. <sup>[14:27]</sup>

Аналогично с отдельными языками описания интерфейсов, IDL. После компиляции описания можно получить заголовочные файлы и файлы реализации. <sup>[15:19]</sup>

Другой вариант — читать непосредственно исходный текст C++. В лекции приведены два примера. <sup>[15:38]</sup>

- `moc` в Qt читает заголовочный файл, распознаёт известные ему конструкции и генерирует дополнительный `.cpp` с функциями.
- UnrealHeaderTool анализирует заголовок и создаёт специальный сгенерированный заголовочный файл.

Такие генераторы хрупки. Они могут понимать только часть C++ и накладывать дополнительные ограничения на исходный текст. В качестве примера лектор приводит различие между обработкой обычного и шаблонного класса в `moc`. <sup>[16:27]</sup>

Для некоторых операций генерацию можно встроить непосредственно в компилятор. В C++20 для сравнения можно запросить определение `operator==` и `operator<=>` с помощью `= default`. <sup>[17:06]</sup>

Даже если представить аналогичную поддержку для обмена и вычисления хеша, встраивать в компилятор логику генерации, специфичную для Unreal, не имеет смысла. У каждого из рассмотренных подходов есть ограничения. <sup>[17:35]</sup>

<a id="part-6"></a>

## 6. `std::meta::info` и оператор рефлексии

В C++26 можно запросить у компилятора сведения о сущностях программы. Для представления этой информации используется тип `std::meta::info`. С ним работают во время компиляции. <sup>[18:28]</sup>

В [примере в Compiler Explorer](https://godbolt.org/z/MPo39KTxG) GCC 16.2 запускается с параметрами `-std=c++26 -freflection`. <sup>[18:56]</sup>

```cpp
#include <meta>

std::meta::info x;
```

Компилятор сообщает, что переменная `x` типа, предназначенного только для константных вычислений, не объявлена `constexpr` и используется вне контекста константного вычисления. <sup>[19:12]</sup>

Значение `std::meta::info` может представлять класс, функцию, пространство имён и другие сущности. Дальше по нему можно узнавать имя, члены класса, базовые классы и другие свойства. <sup>[19:28]</sup>

Стандартный заголовок называется `<meta>`. В локальных примерах в Visual Studio лектор подставил собственный `"ak99-meta.h"` для работы ReSharper. Компилятор Microsoft, которым он пользуется в этой демонстрации, рефлексию ещё не поддерживает. <sup>[19:55]</sup>

Оператор `^^` получает по языковой сущности её отражение, то есть значение `std::meta::info`. В примере используется уже знакомый `enum class color { red, green, blue };`. <sup>[20:39]</sup>

В ответ на вопрос о Clang лектор упоминает отдельную ветку Bloomberg с реализацией рефлексии. <sup>[21:02]</sup>

```cpp
consteval std::string_view ak09_demo()
{
    std::meta::info color_info = ^^color;

    std::vector<std::meta::info> enumerators = enumerators_of(color_info);

    return identifier_of(enumerators[0]);
}

static_assert(ak09_demo() == "red");
```

`^^color` даёт информацию о перечислении. `enumerators_of` возвращает вектор отражений его именованных значений. У первого элемента запрашивается идентификатор с помощью `identifier_of`. <sup>[21:22]</sup>

Когда индекс меняется с `0` на `1`, прежний `static_assert` перестаёт выполняться. Теперь результат `ak09_demo()` — `"green"`. <sup>[21:47]</sup>

<a id="part-7"></a>

## 7. Что можно написать справа от `^^`

Операндом может быть тип или имя сущности. Есть и специальная запись для получения отражения глобального пространства имён. <sup>[22:18]</sup>

```cpp
int var;
void fn();

constexpr std::meta::info r1 = ^^int;
constexpr std::meta::info r2 = ^^var;
constexpr std::meta::info r3 = ^^fn;
constexpr std::meta::info r4 = ^^::;
```

При разборе типа оператор захватывает всё, что ещё можно прочитать как часть типа. В первой строке `&&` присоединяется к `int` и получается тип `int&&`. Для логического выражения границу операнда можно явно обозначить скобками. <sup>[22:56]</sup>

```cpp
static_assert(r1 == ^^int && true);   // ошибка
static_assert(r1 == (^^int) && true);
```

В `ak11-meta-info-entities.cpp` приведён перечень того, на что может ссылаться `std::meta::info`. Есть также нулевое отражение `std::meta::info{}`. <sup>[23:41]</sup>

| Сущности | Примеры на экране |
| --- | --- |
| Тип и псевдоним типа | `^^int`, `^^S`, `^^alias` для `using alias = int;` |
| Пространство имён и его псевдоним | `^^ns`, `^^::`, `^^ns_alias` |
| Переменная, имя из structured binding | `^^var`, `^^a1` для `auto [a1, a2] = pair;` |
| Функция и параметр функции | `^^fn`, `parameters_of(^^fn)[0]` |
| Именованное значение перечисления | `^^color::red` |
| Члены класса | `^^S::mem`, `^^S::fn` |
| Безымянное битовое поле | Отражение из `members_of(^^S, ctx)[i]` |
| Прямой базовый класс | `bases_of(^^S, ctx)[0]` |
| Описание поля для генерации агрегата | `data_member_spec(^^int, {.name = "x"})` |
| Шаблоны класса, функции, переменной и псевдонима | `^^std::vector`, `^^std::to_underlying`, `^^std::is_same_v`, `^^std::remove_cvref_t` |
| Концепт | `^^std::integral` |

В этот список не входят, например, параметры шаблона. Лектор упоминает, что по этому поводу ещё идёт обсуждение. <sup>[24:08]</sup>

Зачем отдельная запись для глобального пространства имён? Если есть возможность запрашивать информацию о пространстве имён, её желательно иметь и для глобального пространства. <sup>[24:26]</sup>

<a id="part-8"></a>

## 8. Почему для разных сущностей используется один тип

Тип `std::meta::info` один и тот же для переменной, типа, функции и пространства имён. Лектор открывает [P2996R13, раздел 2.2 *Why a single opaque reflection type?*](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p2996r13.html#why-a-single-opaque-reflection-type). <sup>[24:43]</sup>

Если отдельным категориям сущностей поставить в соответствие разные типы вроде `std::meta::variable` и `std::meta::type`, придётся зафиксировать в системе типов сегодняшнее разбиение конструкций языка на категории. При дальнейшем развитии языка это разбиение может измениться. <sup>[25:04]</sup>

Пример из обсуждения — понятие переменной. Если бы тип для отражения переменной стандартизовали в C++03, пользовательский код опирался бы на тогдашнее определение. В C++11 к переменным стали относиться и ссылки. Менять уже использованную в программах иерархию стандартных типов было бы трудно. <sup>[25:32]</sup>

В выбранной модели один тип позволяет представлять разные языковые конструкции. Вид конкретной сущности можно выяснять с помощью операций над её отражением. <sup>[26:05]</sup>


<a id="part-9"></a>

## 9. Операции над отражениями

В `ak12-meta-accessors.cpp` показан список функций из `std::meta`. В примерах они вызываются без квалификации благодаря ADL. На экране используются обозначения `r` для отражения и `ctx` для контекста доступа. <sup>[26:36]</sup>

| Группа | Операции из примера |
| --- | --- |
| Имя | `identifier_of(r)`, `has_identifier(r)`, `display_string_of(r)` |
| Место объявления | `source_location_of(r)` |
| Навигация | `type_of(r)`, `parent_of(r)`, `dealias(r)`, `object_of(r)`, `variable_of(r)` |
| Состав класса или пространства имён | `members_of(r, ctx)` |
| Поля | `nonstatic_data_members_of(r, ctx)`, `static_data_members_of(r, ctx)` |
| Прямые базы, базы вместе с полями | `bases_of(r, ctx)`, `subobjects_of(r, ctx)` |
| Именованные значения перечисления | `enumerators_of(r)` |
| Параметры и возвращаемый тип функции | `parameters_of(r)`, `return_type_of(r)` |
| Шаблон и аргументы | `has_template_arguments(r)`, `template_of(r)`, `template_arguments_of(r)` |
| Размещение в памяти | `size_of(r)`, `alignment_of(r)`, `offset_of(r)`, `bit_size_of(r)` |
| Значения | `extract<T>(r)`, `constant_of(r)` |
| Аннотации | `annotations_of(r)`, `annotations_of_with_type(r, ^^T)` |
| Текущее окружение | `current_function()`, `current_class()`, `current_namespace()` |
| Операторы | `operator_of(r)`, `symbol_of(op)` |

В примерах рядом с функциями показано, что по `^^S::x` можно получить тип поля и его родителя. От `^^std::vector<int>` можно перейти к шаблону `^^std::vector` и получить аргументы, включая тип аллокатора. <sup>[26:53]</sup>

Отдельный большой список — предикаты. Лектор отмечает, что их больше ста. В таблице на экране они сгруппированы по тому, о чём задаётся вопрос. <sup>[27:08]</sup>

| Что проверяется | Предикаты из списка |
| --- | --- |
| Вид сущности | `is_type`, `is_type_alias`, `is_namespace`, `is_namespace_alias`, `is_variable`, `is_structured_binding`, `is_function`, `is_function_parameter`, `is_enumerator`, `is_value`, `is_object`, `is_annotation`, `is_base`, `is_data_member_spec` |
| Члены класса | `is_class_member`, `is_namespace_member`, `is_nonstatic_data_member`, `is_static_member`, `is_bit_field`, `is_mutable_member`, `has_default_member_initializer` |
| Доступ | `is_public`, `is_protected`, `is_private`, `is_accessible`, `has_inaccessible_nonstatic_data_members`, `has_inaccessible_bases`, `has_inaccessible_subobjects` |
| Функции | `is_virtual`, `is_pure_virtual`, `is_override`, `is_final`, `is_deleted`, `is_defaulted`, `is_user_provided`, `is_user_declared`, `is_explicit`, `is_noexcept`, `is_vararg_function`, `is_lvalue_reference_qualified`, `is_rvalue_reference_qualified` |
| Специальные функции | `is_special_member_function`, `is_constructor`, `is_default_constructor`, `is_copy_constructor`, `is_move_constructor`, `is_assignment`, `is_copy_assignment`, `is_move_assignment`, `is_destructor`, `is_conversion_function`, `is_operator_function`, `is_literal_operator` |
| Параметры | `is_explicit_object_parameter`, `has_default_argument` |
| Шаблоны | `is_template`, `is_class_template`, `is_function_template`, `is_variable_template`, `is_alias_template`, `is_concept`, `is_conversion_function_template`, `is_operator_function_template`, `is_literal_operator_template`, `is_constructor_template` |
| Квалификаторы | `is_const`, `is_volatile` |
| Время хранения | `has_static_storage_duration`, `has_thread_storage_duration`, `has_automatic_storage_duration` |
| Связывание | `has_linkage`, `has_internal_linkage`, `has_module_linkage`, `has_external_linkage`, `has_c_language_linkage` |
| Другие свойства | `has_identifier`, `has_parent`, `has_template_arguments`, `is_complete_type`, `is_enumerable_type` |

Многие операции, которые прежде предоставлял `<type_traits>`, доступны в виде функций над отражениями. Лектор быстро пролистывает продолжение списка. <sup>[27:25]</sup>

| Группа | Имена из `ak12-meta-accessors.cpp` |
| --- | --- |
| Категории типов | `is_void_type`, `is_null_pointer_type`, `is_integral_type`, `is_floating_point_type`, `is_array_type`, `is_pointer_type`, `is_lvalue_reference_type`, `is_rvalue_reference_type`, `is_member_object_pointer_type`, `is_member_function_pointer_type`, `is_enum_type`, `is_union_type`, `is_class_type`, `is_function_type`, `is_reflection_type` |
| Группы типов | `is_reference_type`, `is_arithmetic_type`, `is_fundamental_type`, `is_object_type`, `is_scalar_type`, `is_compound_type`, `is_member_pointer_type` |
| Свойства | `is_const_type`, `is_volatile_type`, `is_trivially_copyable_type`, `is_standard_layout_type`, `is_empty_type`, `is_polymorphic_type`, `is_abstract_type`, `is_final_type`, `is_aggregate_type`, `is_structural_type`, `is_signed_type`, `is_unsigned_type`, `is_bounded_array_type`, `is_unbounded_array_type`, `is_scoped_enum_type`, `is_implicit_lifetime_type`, `has_virtual_destructor`, `has_unique_object_representations` |
| Создание и изменение | `is_constructible_type`, `is_default_constructible_type`, `is_copy_constructible_type`, `is_move_constructible_type`, `is_assignable_type`, `is_copy_assignable_type`, `is_move_assignable_type`, `is_swappable_with_type`, `is_swappable_type`, `is_destructible_type`, варианты с `is_trivially_` и `is_nothrow_` |
| Ссылки и временные объекты | `reference_constructs_from_temporary`, `reference_converts_from_temporary` |
| Размерности | `rank`, `extent` |
| Отношения типов | `is_same_type`, `is_base_of_type`, `is_virtual_base_of_type`, `is_convertible_type`, `is_nothrow_convertible_type`, `is_layout_compatible_type`, `is_pointer_interconvertible_base_of_type` |
| Вызов | `is_invocable_type`, `is_invocable_r_type`, `is_nothrow_invocable_type`, `is_nothrow_invocable_r_type`, `is_applicable_type`, `is_nothrow_applicable_type` |
| Изменение квалификаторов | `remove_const`, `remove_volatile`, `remove_cv`, `add_const`, `add_volatile`, `add_cv` |
| Другие преобразования | `remove_reference`, `add_lvalue_reference`, `add_rvalue_reference`, `make_signed`, `make_unsigned`, `remove_extent`, `remove_all_extents`, `remove_pointer`, `add_pointer`, `remove_cvref`, `decay` |
| Получение типов | `common_type`, `common_reference`, `underlying_type`, `invoke_result`, `apply_result`, `unwrap_reference`, `unwrap_ref_decay` |
| `tuple` и `variant` | `tuple_size`, `tuple_element`, `variant_size`, `variant_alternative` |
| Порядок типов | `type_order(a, b)` с результатом `std::strong_ordering` |

<a id="part-10"></a>

## 10. Обратное преобразование, или сплайсинг

Оператор `^^` получает по языковой конструкции значение `std::meta::info`. **Сплайсинг** позволяет использовать результат вычисления над отражениями в том месте программы, где требуется сама языковая конструкция. <sup>[28:01]</sup>

В `ak13-splicing.cpp` по типу `int` получают отражение, применяют к нему `make_unsigned` и вставляют результат в объявление псевдонима типа. <sup>[28:25]</sup>

```cpp
void ak13_demo()
{
    constexpr std::meta::info type1 = ^^int;
    constexpr std::meta::info type2 = make_unsigned(type1);

    using x = [: type2 :]; // using x = unsigned;
}
```

ReSharper при просмотре `type2` показывает отражение беззнакового типа. Для `x` в итоге получается тот же тип, что и при записи `using x = unsigned;`. <sup>[28:49]</sup>

В процессе стандартизации обсуждались разные варианты синтаксиса. Вставлять результат нужно в разных местах программы, в том числе после точки при выборе члена объекта. <sup>[29:12]</sup>

| Запись в `ak14-splice-syntax.cpp` | Пример применения |
| --- | --- |
| `[: r :]` | Переменная, функция, именованное значение перечисления, значение |
| `template [: r :]<args>` | Шаблон функции или переменной, концепт |
| `typename [: r :]` | Тип, например `typename [: ^^int :] v;` |
| `obj.[: m :]`, `ptr->[: m :]` | Доступ к члену |
| `namespace A = [: r :];` | Псевдоним пространства имён |
| `using namespace [: r :];` | Использование пространства имён |
| `using enum [: r :];` | Введение имён из перечисления |

Подобно зависимым именам в шаблонном коде, иногда требуется явно указать `template` или `typename`. На экране для неоднозначной записи `f<[: r :]>()` приведены варианты `f<([: r :])>()` и `f<typename [: r :]>()`. <sup>[29:49]</sup>

В C++26 набор мест для сплайсинга ограничен. Среди ограничений в файле лектора отмечены конструкторы, деструкторы, безымянные битовые поля, определение пространства имён через вставку, designated initializers и раскрытие диапазона в пакет. Случаи, требующие дополнительной спецификации, отложили. <sup>[30:20]</sup>

<a id="part-11"></a>

## 11. Доступ к полям агрегата по индексу

С помощью рефлексии и сплайсинга можно предоставить агрегату интерфейс, похожий на интерфейс `tuple`. Одна шаблонная переменная сообщает число полей, а функция получает поле по индексу. <sup>[31:02]</sup>

```cpp
template <typename T>
constexpr std::size_t field_count =
    nonstatic_data_members_of(^^T, std::meta::access_context::current()).size();

template <std::size_t I, typename T>
constexpr auto& get_field(T& obj)
{
    return obj.[: nonstatic_data_members_of(
        ^^T, std::meta::access_context::current())[I] :];
}
```

У типа `T` запрашиваются нестатические поля. В `get_field` из полученного списка выбирается отражение с индексом `I`. Именно оно подставляется после точки при обращении к `obj`. <sup>[31:28]</sup>

В этом примере у `person` два поля. Через `get_field<1>` меняют возраст, а через `get_field<0>` проверяют имя. Изменение видно и при непосредственном обращении к `p.age`. <sup>[31:44]</sup>

```cpp
struct person
{
    std::string name;
    int age;
};

static_assert(field_count<person> == 2);

constexpr bool ak15_demo()
{
    person p{"Alice", 30};
    get_field<1>(p) = 31; // p.age = 31
    return get_field<0>(p) == "Alice" && p.age == 31;
}

static_assert(ak15_demo());
```

<a id="part-12"></a>

## 12. `template for` и раскрытие последовательности

`template for` — самостоятельный механизм, появившийся в той же версии стандарта. Он часто будет использоваться совместно с рефлексией. Название «цикл времени компиляции» не вполне объясняет его смысл. Обычный `for` внутри `constexpr`-функции тоже может выполняться во время компиляции. <sup>[32:15]</sup>

`template for` позволяет сгенерировать последовательность фрагментов кода. В примере обрабатываются элементы кортежа. <sup>[32:58]</sup>

```cpp
using record = std::tuple<int, std::string, double>;

void ak16_template_for(record const& t)
{
    template for (auto x : t)
    {
        std::println("{}", x);
    }
}
```

По смыслу это близко к раскрытию пакета параметров. Число элементов известно, для каждого элемента выписывается свой фрагмент. <sup>[33:21]</sup>

```cpp
void ak16_expanded(record const& t)
{
    {
        auto x = std::get<0>(t); // int
        std::println("{}", x);
    }
    {
        auto x = std::get<1>(t); // std::string
        std::println("{}", x);
    }
    {
        auto x = std::get<2>(t); // double
        std::println("{}", x);
    }
}
```

В трёх блоках одинаково написано `auto x`, но типы у переменных разные. Одна имеет тип `int`, вторая — `std::string`, третья — `double`. <sup>[33:52]</sup>

### Три формы записи

Первый вариант — перечисление в фигурных скобках. В примере элементы имеют разные типы. В комментарии специально отмечено отличие от `std::initializer_list`. <sup>[34:23]</sup>

```cpp
template for (auto x : {1, 2.5, 'c'})
```

Второй вариант — декомпозиция объекта, для которого работают structured bindings. На экране приведены заголовки для кортежа, пары, массива и агрегата. <sup>[34:40]</sup>

```cpp
template for (auto x : std::tuple{1, 2.5, 'c'})
template for (auto x : std::pair{1, 2.5})
template for (auto x : c_array)
template for (auto& x : point)
```

Третий вариант — диапазон с `begin()` и `end()`, для которого при раскрытии известно число элементов. <sup>[35:00]</sup>

```cpp
static constexpr std::array a{1, 2, 3};
template for (constexpr int x : a)
```

Требование к числу элементов связано с тем, что нужно заранее сгенерировать соответствующее число фрагментов. При этом у конструкции есть общие с циклом свойства, в частности поддерживаются `break` и `continue`. <sup>[35:20]</sup>

<a id="part-13"></a>

## 13. Хеширование полей через `template for`

Для вычисления хеша агрегата можно декомпозировать объект и для каждой его части вызвать `boost::hash_combine`. <sup>[35:45]</sup>

```cpp
template <typename T>
std::size_t ak18_template_for(T const& obj)
{
    std::size_t seed = 0;
    template for (auto const& field : obj)
    {
        boost::hash_combine(seed, field);
    }
    return seed;
}
```

В `ak18_expanded` для структуры `employee` лектор показывает эквивалентное раскрытие через `auto const& [f0, f1, f2] = obj;`. В трёх блоках тип поля последовательно будет `std::string`, `int` и `std::string`. <sup>[36:12]</sup>

[![Сверху template for, внизу раскрытие для employee с тремя вызовами hash_combine](assets/24/template-for-expanded.jpg)][36:17]

Здесь не запрашивались ни имена полей, ни отражения их типов. Для самой операции оказалось достаточно декомпозиции и `template for`. <sup>[36:29]</sup>

<a id="part-14"></a>

## 14. Как перенести результат константного вычисления в программу

Лектор возвращается к ограничению динамических выделений памяти при вычислениях времени компиляции. В C++20 допустимы *transient allocations*. Память, выделенная в ходе константного вычисления, должна быть освобождена в пределах этого вычисления. <sup>[36:48]</sup>

С этой проблемой уже встречались на примерах векторов и строк. Теперь результат вычисления представлен деревом. <sup>[37:22]</sup>

```cpp
constexpr std::set<int> ak19_compute_numbers()
{
    return {4, 8, 15, 16, 23, 42};
}

constexpr std::set<int> numbers = ak19_compute_numbers();
```

В показанной реализации есть и более раннее препятствие. Возможность пользоваться `std::set` в константных вычислениях появилась в C++26, а в той версии библиотеки Microsoft, на которой открыт пример, вызывается неконстантный конструктор. <sup>[37:51]</sup>

Даже если бы все нужные операции `set` уже могли выполняться в константном вычислении, осталась бы другая проблема. При построении дерева были выделены узлы. Для сохранения `numbers` в таком виде эти узлы должны продолжать существовать после окончания вычисления. <sup>[38:13]</sup>

Обсуждались разные предложения разрешить выделения памяти, переживающие константное вычисление, — *non-transient allocations*. Лектор предлагает посмотреть, какое именно представление результата понадобится во время работы программы. <sup>[38:52]</sup>

Например, если бы переменная была объявлена с `constinit` и её можно было менять, программа могла бы удалять старые узлы и добавлять новые. Тогда возник бы вопрос, когда и как перенести все эти узлы в динамическую память, которую можно будет освобождать при выполнении программы. <sup>[39:28]</sup>

<a id="part-15"></a>

## 15. Какие данные действительно нужны во время выполнения

Если после вычисления множества требуется только поиск, структуру дерева сохранять не обязательно. Для поиска можно использовать отсортированный массив. Расположение узлов слева и справа и сделанные при построении повороты для этого несущественны. <sup>[40:11]</sup>

Элементы можно положить в статическую память в отсортированном виде и выполнять двоичный поиск непосредственно по массиву. <sup>[40:47]</sup>

Если во время выполнения требуется изменяемое множество, его узлы всё равно придётся выделять так, чтобы операции удаления могли освобождать память. Из этого не следует, что нужно повторить все выделения в том порядке, в котором они происходили во время компиляции. <sup>[41:05]</sup>

Можно посчитать множество во время компиляции, сохранить отсортированный массив, а при запуске построить из него дерево. Например, можно построить сразу сбалансированное дерево. Его форма не обязана совпадать с формой исходного дерева. <sup>[41:50]</sup>

У вектора есть `size` элементов и запас памяти до `capacity`. В статические данные хотелось бы поместить сами элементы. Зарезервированный, но не использованный при вычислении хвост для этого не нужен. Если позднее понадобится изменяемый вектор, его ёмкость тоже не обязана совпадать с прежней. <sup>[42:23]</sup>

Для `unordered_map` необязательно воспроизводить число и расположение бакетов. Для чтения можно было бы использовать специальное представление, подобрав хеш-функцию с учётом уже известных данных, количества коллизий и занимаемой памяти. <sup>[43:14]</sup>

Таким образом, задача состоит в сохранении необходимых данных для последующего обращения к ним. Потребности переносить в программу всю историю распределения памяти из константного вычисления может вообще не возникнуть. <sup>[44:08]</sup>

Один способ представить себе этот процесс — сериализация в массив байтов во время компиляции и десериализация при запуске. Иногда удобнее сразу оставить статический объект или массив в форме, с которой можно работать непосредственно. <sup>[44:26]</sup>

<a id="part-16"></a>

## 16. `define_static_array`, `define_static_string` и `define_static_object`

На cppreference лектор показывает операции C++26, позволяющие разместить результат в статической памяти. <sup>[45:06]</sup>

| Операция | Что ей передаётся и что получается |
| --- | --- |
| [`std::define_static_array`](https://en.cppreference.com/cpp/meta/define_static_array) | Из элементов входного диапазона создаётся массив со статическим временем хранения. Результат — `span` константных элементов |
| [`std::define_static_string`](https://en.cppreference.com/cpp/meta/define_static_string) | Аналогичная операция для строки |
| [`std::define_static_object`](https://en.cppreference.com/cpp/meta/define_static_object) | Для переданного объекта создаются статические данные и возвращается указатель на них |

В сигнатуре `define_static_array` входной аргумент ограничен концептом `input_range`. Можно, в частности, передать вектор и получить `span` на данные, которые будут существовать независимо от этого вектора. <sup>[45:35]</sup>

Статические данные можно использовать для восстановления нужного объекта. Если они уже находятся в удобном представлении, можно работать прямо с ними. <sup>[46:08]</sup>

В ответ на вопрос о кросс-компиляции лектор замечает, что в рассматриваемом преобразовании нет привязки к конкретной архитектуре. <sup>[46:45]</sup>

В `ak21_compute_numbers` роль результата промежуточного вычисления играет временный вектор с теми же числами. Он передаётся в `define_static_array`. <sup>[46:55]</sup>

```cpp
consteval std::span<int const> ak21_compute_numbers()
{
    std::vector<int> tmp = {4, 8, 15, 16, 23, 42};
    return std::define_static_array(tmp);
}

constexpr std::span<int const> numbers_storage = ak21_compute_numbers();
std::set<int> const numbers(numbers_storage.begin(), numbers_storage.end());
```

В `numbers_storage` остаётся доступ к элементам статического массива. В последней строке по ним построен `set`. Если множество как отдельный объект не требуется, достаточно самого `span`. <sup>[47:15]</sup>


<a id="part-17"></a>

## 17. `to_string` и `from_string` для произвольного перечисления

В `ak22-enum-to-string-reflection.cpp` лектор возвращается к преобразованию перечисления в строку и обратно. Для каждого типа `E`, для которого понадобится преобразование, строится таблица. Каждая строка таблицы хранит значение перечислителя и его имя. <sup>[47:37]</sup>

```cpp
template <typename E>
struct enum_entry
{
    E value;
    char const* name;
};
```

Вызов `enumerators_of(^^E)` даёт отражения перечислителей. Из каждого отражения `e` извлекаются само значение типа `E` и строка с именем. Для имени вызывается `std::define_static_string`. После заполнения временного вектора для всей таблицы вызывается `std::define_static_array`. <sup>[48:22]</sup>

```cpp
template <typename E>
consteval std::span<enum_entry<E> const> make_enum_table()
{
    std::vector<enum_entry<E>> table;
    for (std::meta::info e : enumerators_of(^^E))
        table.push_back({std::meta::extract<E>(e),
                         std::define_static_string(identifier_of(e))});
    return std::define_static_array(table);
}

template <typename E>
constexpr std::span<enum_entry<E> const> enum_table = make_enum_table<E>();
```

На вопрос, можно ли вместо отдельной функции написать лямбду и сразу её вызвать, лектор отвечает, что в некоторых из этих примеров так и можно сделать. Существеннее выбор представления. Данные во время компиляции и во время исполнения могут быть устроены по-разному. То же относится к их представлению в динамической и в статической памяти. <sup>[49:06]</sup>

В обоих направлениях достаточно линейного прохода по одной таблице. В первом случае сравнивается значение, во втором — имя. <sup>[49:41]</sup>

```cpp
template <typename E>
constexpr std::string_view to_string(E value)
{
    for (enum_entry<E> const& entry : enum_table<E>)
        if (entry.value == value)
            return entry.name;
    return "<unknown>";
}

template <typename E>
constexpr std::optional<E> from_string(std::string_view name)
{
    for (enum_entry<E> const& entry : enum_table<E>)
        if (entry.name == name)
            return entry.value;
    return std::nullopt;
}
```

В редакторе часть кода подсвечена как ошибочная. Лектор показывает [тот же пример в Compiler Explorer](https://godbolt.org/z/KaWWsb7Go) с заголовком `<meta>`. GCC 16.2 с ключами `-std=c++26 -freflection` принимает все пять проверок. <sup>[49:52]</sup>

```cpp
enum class color { red, green, blue };

static_assert(to_string(color::red) == "red");
static_assert(to_string(color::blue) == "blue");
static_assert(to_string(static_cast<color>(42)) == "<unknown>");
static_assert(from_string<color>("green") == color::green);
static_assert(!from_string<color>("yellow"));
```

Лектор меняет ожидаемую строку `"red"` на `"r1ed"`. Теперь компиляция завершается ошибкой на `static_assert`. <sup>[50:07]</sup>

<a id="part-18"></a>

## 18. Какие члены класса видны при рефлексии

У класса могут быть открытые, защищённые и закрытые члены. Права доступа у внешней функции и у друга класса могут различаться. При запросе списка полей можно передать информацию о том, откуда производится обращение. <sup>[50:21]</sup>

За это отвечает параметр типа `std::meta::access_context`. <sup>[51:09]</sup>

| Способ создать контекст | Какие права используются |
| --- | --- |
| `current()` | Права в месте вызова `current()` |
| `unprivileged()` | Доступ только к открытым членам |
| `unchecked()` | Все члены независимо от ограничений доступа |

При проверке кода места, где решено получить доступ ко всем членам, можно найти поиском по `unchecked`. <sup>[51:45]</sup>

В классе `account` поле `id` открыто, а `balance` закрыто. Функция `ak23_count` возвращает размер списка нестатических полей в переданном контексте. <sup>[51:58]</sup>

```cpp
class account
{
public:
    int id;
private:
    double balance;

    friend consteval std::size_t ak23_count_in_friend();
};

consteval std::size_t ak23_count(std::meta::access_context ctx)
{
    return nonstatic_data_members_of(^^account, ctx).size();
}
```

Если вызвать `current()` снаружи класса, получится одно поле, `id`. Такой же результат даёт `unprivileged()`. С `unchecked()` видны и `id`, и `balance`. <sup>[52:07]</sup>

```cpp
static_assert(ak23_count(std::meta::access_context::current()) == 1);
static_assert(ak23_count(std::meta::access_context::unprivileged()) == 1);
static_assert(ak23_count(std::meta::access_context::unchecked()) == 2);
```

При вызове `current()` внутри дружественной функции видны оба поля. В `ak23_count` передаётся контекст, полученный в теле друга класса. <sup>[52:20]</sup>

```cpp
consteval std::size_t ak23_count_in_friend()
{
    return ak23_count(std::meta::access_context::current());
}
```

Обсуждается передача функций из `std::meta` в качестве функциональных объектов. В отличие от случая с алгоритмами `ranges`, приходится писать обёртку в виде лямбды. <sup>[52:33]</sup>

Лектор замечает, что такая трудность возникает и с обычными перегруженными функциями. Набор перегрузок нельзя просто передать дальше как один объект. <sup>[53:19]</sup>

<a id="part-19"></a>

## 19. Определение агрегата по списку полей

Помимо сплайсинга и `template for`, в C++26 есть возможность определить структуру, задав её поля. Возможности генерации ограничены. Сгенерировать произвольный класс с функциями, тела которых также задаются при генерации, этим способом нельзя. <sup>[53:48]</sup>

Сначала объявляется `struct point;`. Пока это неполный тип. В блоке `consteval` функция `define_aggregate` получает его отражение и список описаний полей. После этого типом можно пользоваться. <sup>[54:16]</sup>

```cpp
struct point;

consteval
{
    define_aggregate(^^point,
    {
        data_member_spec(^^int,    {.name = "x"}),
        data_member_spec(^^int,    {.name = "y"}),
        data_member_spec(^^double, {.name = "w", .alignment = 16}),
    });
}

point p{.x = 1, .y = 2, .w = 0.5};
```

В продолжение вопроса о `ranges` обсуждаются ADL и выбор перегрузок. Лектор вспоминает о конкуренции старых алгоритмов, например `find`, с одноимёнными алгоритмами для диапазонов. <sup>[54:47]</sup>

У `define_aggregate` первый аргумент задаёт определяемый класс, второй — диапазон описаний членов. `data_member_spec` строит описание одного поля по отражению его типа и параметрам. Для проверки такого описания есть `is_data_member_spec`. <sup>[55:22]</sup>

```cpp
consteval info data_member_spec(info type, data_member_options options);
consteval bool is_data_member_spec(info);
template <reflection_range R = initializer_list<info>>
consteval info define_aggregate(info type_class, R&& member_specs);
```

В `data_member_options` показаны имя поля `name`, выравнивание `alignment`, ширина битового поля `bit_width`, признак `no_unique_address` и список аннотаций `annotations`. В комментарии к аннотациям указано предложение [P3795R2](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3795r2.html#data_member_spec-api). <sup>[55:39]</sup>

<a id="part-20"></a>

## 20. Реализация `tuple` через `define_aggregate`

При реализации кортежа через цепочку наследования на каждом шаге можно отделять по одному типу. С помощью `define_aggregate` для всех типов из пакета `Ts...` сразу строится одна структура `storage`. <sup>[55:56]</sup>

```cpp
template <typename... Ts>
struct tuple
{
    struct storage;

    consteval
    {
        define_aggregate(^^storage, {data_member_spec(^^Ts, {.name = "_"})...});
    }

    storage data;
};
```

Для каждого типа создаётся поле соответствующего типа с именем `_`. Здесь это имя-заполнитель. Несколько таких полей друг с другом не конфликтуют. <sup>[56:23]</sup>

Чтобы обратиться к элементу по индексу, у типа `t.data` запрашиваются нестатические поля. Из последовательности отражений выбирается элемент с индексом `I`. Сплайсинг после точки даёт доступ к самому полю. <sup>[56:43]</sup>

```cpp
template <std::size_t I, typename... Ts>
constexpr auto& get(tuple<Ts...>& t)
{
    constexpr auto ctx = std::meta::access_context::current();
    return t.data.[: nonstatic_data_members_of(^^decltype(t.data), ctx)[I] :];
}
```

Возвращённая ссылка позволяет изменить второй элемент кортежа. В `ak26_demo` это проверяется при компиляции. <sup>[56:57]</sup>

```cpp
constexpr bool ak26_demo()
{
    tuple<int, double, char> t{1, 2.5, 'c'};
    get<1>(t) = 3.5;
    return get<0>(t) == 1 && get<1>(t) == 3.5 && get<2>(t) == 'c';
}

static_assert(ak26_demo());
```


<a id="part-21"></a>

## 21. Почему прямой обход полей в `template for` не компилируется

В `ak27_print` требуется вывести для каждого поля структуры `person` его имя и значение. Список полей известен во время компиляции, `template for` тоже раскрывается во время компиляции. <sup>[57:27]</sup>

Первая попытка — передать в `template for` результат `nonstatic_data_members_of`. <sup>[57:47]</sup>

```cpp
struct person
{
    std::string name;
    int age;
    double height;
};

void ak27_print(std::ostream& os, person const& p)
{
    constexpr auto ctx = std::meta::access_context::current();

    os << "{\n";
    template for (constexpr std::meta::info m : nonstatic_data_members_of(^^person, ctx))
    {
        os << "    " << identifier_of(m) << ": " << p.[: m :] << '\n';
    }
    os << "}\n";
}
```

В [Compiler Explorer с этим примером](https://godbolt.org/clientstate/eyJzZXNzaW9ucyI6W3siaWQiOjEsImxhbmd1YWdlIjoiYysrIiwic291cmNlIjoiI2luY2x1ZGUgPG1ldGE-XG5cbiNpbmNsdWRlIDxvc3RyZWFtPlxuI2luY2x1ZGUgPHN0cmluZz5cblxuc3RydWN0IHBlcnNvblxue1xuICAgIHN0ZDo6c3RyaW5nIG5hbWU7XG4gICAgaW50IGFnZTtcbiAgICBkb3VibGUgaGVpZ2h0O1xufTtcblxudm9pZCBhazI3X3ByaW50KHN0ZDo6b3N0cmVhbSYgb3MsIHBlcnNvbiBjb25zdCYgcClcbntcbiAgICBjb25zdGV4cHIgYXV0byBjdHggPSBzdGQ6Om1ldGE6OmFjY2Vzc19jb250ZXh0OjpjdXJyZW50KCk7XG5cbiAgICBvcyA8PCBcIntcXG5cIjtcbiAgICB0ZW1wbGF0ZSBmb3IgKGNvbnN0ZXhwciBzdGQ6Om1ldGE6OmluZm8gbSA6IG5vbnN0YXRpY19kYXRhX21lbWJlcnNfb2YoXl5wZXJzb24sIGN0eCkpIC8vIEVSUk9SXG4gICAge1xuICAgICAgICBvcyA8PCBcIiAgICBcIiA8PCBpZGVudGlmaWVyX29mKG0pIDw8IFwiOiBcIiA8PCBwLls6IG0gOl0gPDwgJ1xcbic7XG4gICAgfVxuICAgIG9zIDw8IFwifVxcblwiO1xufVxuIiwiY29tcGlsZXJzIjpbeyJpZCI6ImcxNjIiLCJvcHRpb25zIjoiLXN0ZD1jKysyNiAtZnJlZmxlY3Rpb24ifV19XX0) GCC 16.2 сообщает, что выражение `nonstatic_data_members_of(^^person, ctx)` не является константным выражением. На первый взгляд это неожиданно, ведь получить список полей при компиляции можно. <sup>[58:08]</sup>

Для объяснения лектор показывает, как определяется раскрытие `template for` по диапазону. Сначала инициализатор диапазона сохраняется в переменной. <sup>[58:44]</sup>

```cpp
static constexpr auto&& range = nonstatic_data_members_of(^^person, ctx);
static constexpr auto begin = range.begin();
static constexpr auto end = range.end();

{ constexpr std::meta::info m = *(begin + 0); ... }
{ constexpr std::meta::info m = *(begin + 1); ... }
{ constexpr std::meta::info m = *(begin + 2); ... }
```

Проблема возникает уже в первой строке. Внутри обычной функции определена переменная `static constexpr`. Вектор с отражениями полей при построении выделяет память, и эта память должна была бы сохраниться после окончания вычисления инициализатора. Снова возникает вопрос о *non-transient allocations*. <sup>[59:14]</sup>

В данном случае использовать этот диапазон во время исполнения никто не собирается. Он нужен только для раскрытия цикла. Тем не менее в определении `template for` присутствует именно такое сохранение диапазона. <sup>[59:39]</sup>

При работе над реализацией рефлексии в Clang в Bloomberg столкнулись с трудностями при попытке разрешить этот частный случай. Сделать оговорку в тексте стандарта было бы проще, чем обеспечить такое поведение в компиляторе. <sup>[59:57]</sup>

Для C++26 специального разрешения на такие выделения памяти внутри `template for` не сделали. Лектор допускает, что в следующих стандартах это ограничение могут ослабить. <sup>[1:00:34]</sup>

<a id="part-22"></a>

## 22. Печать полей через статический массив отражений

Решение состоит в том, чтобы перед обходом скопировать элементы диапазона в статический массив. Временный вектор исчезнет, а `span`, который вернула `std::define_static_array`, можно сохранить. <sup>[1:01:06]</sup>

Лектор показывает этот приём как идиому обхода полей в C++26. В `ak28_print` тип структуры уже является параметром шаблона. <sup>[1:01:37]</sup>

```cpp
template <typename T>
void ak28_print(std::ostream& os, T const& obj)
{
    constexpr auto ctx = std::meta::access_context::current();

    os << "{\n";
    template for (constexpr std::meta::info m :
                  std::define_static_array(nonstatic_data_members_of(^^T, ctx)))
    {
        os << "    " << identifier_of(m) << ": " << obj.[: m :] << '\n';
    }
    os << "}\n";
}
```

Для каждого поля печатается его имя, затем двоеточие и значение этого поля у переданного объекта. Имя получается через `identifier_of(m)`, доступ к значению — через `obj.[: m :]`. <sup>[1:02:06]</sup>

<a id="part-23"></a>

## 23. Аннотации и имена полей при сериализации

При сериализации могут понадобиться имена, отличающиеся от имён в исходном тексте программы. Например, в C++ поле называется `name`, а в JSON, которым программа обменивается с другими программами, оно должно называться `full_name`. Для роста требуется указать единицы измерения в имени `height_m`. <sup>[1:02:27]</sup>

В объявлении структуры рядом с двумя полями записаны аннотации. Для `age` ничего не задано. <sup>[1:03:10]</sup>

```cpp
struct person
{
    [[=display_name("full_name")]]
    std::string name;

    int age;

    [[=display_name("height_m")]]
    double height;
};
```

Синтаксис напоминает атрибуты C++11. У аннотации после двух открывающих скобок стоит знак `=`. Атрибуты дают общий синтаксис для указаний компилятору. У программы нет общего способа пройти по атрибутам или спросить о наличии произвольного атрибута. <sup>[1:03:28]</sup>

Аннотация — пользовательское значение. Компилятор запоминает его и позволяет запросить аннотации указанного типа. В примере таким значением служит объект `display_name`. <sup>[1:04:09]</sup>

```cpp
struct display_name
{
    char const* value;

    consteval display_name(std::string_view s)
        : value(std::define_static_string(s))
    {}
};
```

Вызов `annotations_of_with_type(m, ^^display_name)` возвращает все аннотации указанного типа для поля `m`. Их может быть несколько. В этом примере берётся первая. Если цикл не выполнился ни разу, используется собственное имя поля. <sup>[1:04:43]</sup>

```cpp
consteval std::string_view ak29_printed_name(std::meta::info m)
{
    for (std::meta::info a : annotations_of_with_type(m, ^^display_name))
        return std::meta::extract<display_name>(a).value;
    return identifier_of(m);
}
```

В `ak29_print` вместо `identifier_of(m)` вызывается `ak29_printed_name(m)`. Для трёх полей получаются соответственно `full_name`, `age` и `height_m`. <sup>[1:05:07]</sup>

```cpp
os << "    " << ak29_printed_name(m) << ": " << obj.[: m :] << '\n';
```

Аннотациями можно настраивать сериализацию и десериализацию. Другой пример — разбор командной строки. В структуре описываются получаемые из командной строки данные, а в аннотациях можно указать, как именно должны задаваться соответствующие параметры. <sup>[1:05:28]</sup>

**Можно ли раскрыть поле, которое само имеет структурный тип?** В месте, где сейчас значение поля передаётся в поток, можно рекурсивно вызвать функцию печати для этого поля. Тогда она спустится внутрь вложенной структуры. <sup>[1:06:02]</sup>

<a id="part-24"></a>

## 24. Исключения во время компиляции

Один тип `std::meta::info` используется для разных языковых сущностей. Не всякую операцию можно применить к каждой из них. Например, запрос базовых классов у пространства имён лишён смысла. <sup>[1:07:02]</sup>

При неприменимости операции может быть брошено исключение `std::meta::exception`. Это происходит в ходе константного вычисления. <sup>[1:07:29]</sup>

В примере `foo` — переменная с именем, а её тип — безымянная структура. <sup>[1:07:43]</sup>

```cpp
struct
{
    int x;
} foo;

consteval std::string_view ak30_name_or_default(std::meta::info r)
{
    try
    {
        return identifier_of(r);
    }
    catch (std::meta::exception const&)
    {
        return "<anonymous>";
    }
}

static_assert(ak30_name_or_default(^^foo) == "foo");
static_assert(ak30_name_or_default(type_of(^^foo)) == "<anonymous>");
```

Для `^^foo` операция `identifier_of` возвращает `"foo"`. Для `type_of(^^foo)` у структуры нет имени. Исключение перехватывается, и функция возвращает `"<anonymous>"`. <sup>[1:08:03]</sup>

<a id="part-25"></a>

## 25. Рекурсивный обход и сочетания аннотаций

Возникает предложение задавать аннотацией, нужно ли при сериализации заходить внутрь объекта. По предположению лектора, авторы библиотек будут предоставлять функции сериализации вместе с набором аннотаций, управляющих их поведением. <sup>[1:08:24]</sup>

Для вложенной структуры можно было бы по умолчанию обойти и её поля. Для `unique_ptr` может понадобиться уточнение, переходить ли к объекту по указателю или применить особый способ сериализации. <sup>[1:08:55]</sup>

**Как сочетаются несколько аннотаций?** Компилятор сохраняет все аннотации. Если у сущности несколько объявлений, аннотации из них объединяются. <sup>[1:09:33]</sup>

Для компилятора это список объектов. Правила применения нескольких значений одного или разных типов определяет программа, которая их запрашивает и обрабатывает. <sup>[1:10:01]</sup>

<a id="part-26"></a>

## 26. Отражение псевдонима типа

Псевдоним — отдельная сущность, у которой есть собственное имя. Отражения `age_t` и `int` различаются. <sup>[1:10:23]</sup>

```cpp
using age_t = int;

static_assert(^^age_t != ^^int);
static_assert(identifier_of(^^age_t) == "age_t");
static_assert(dealias(^^age_t) == ^^int);
static_assert(is_same_type(^^age_t, ^^int));
```

Операция `dealias` снимает псевдоним. После этого отражения совпадают. Если требуется выяснить, обозначают ли исходные отражения один и тот же тип, `is_same_type` сразу даёт положительный ответ. <sup>[1:10:45]</sup>

<a id="part-27"></a>

## 27. Поддержка рефлексии на момент лекции

Лектор относит окончательное определение состава C++26 к марту 2026 года. На момент записи речь идёт об экспериментальной поддержке. В файле `ak32-tool-support.cpp` приведён следующий список. <sup>[1:11:07]</sup>

| Инструмент | Что показано в лекции |
| --- | --- |
| GCC 16, 30 апреля 2026 года | `-std=c++26 -freflection` |
| [Bloomberg `clang-p2996`](https://github.com/bloomberg/clang-p2996) | Экспериментальная ветка Clang |
| EDG 7.0, 28 сентября 2026 года | Экспериментальная поддержка |
| ReSharper C++ и CLion 2026.2, 22 июля 2026 года | Поддержка в среде разработки |
| MSVC | Поддержки рефлексии нет |
| Основная ветка Clang | Из обсуждавшихся механизмов есть `template for` |

Наиболее полной лектор называет поддержку в GCC 16. Именно эти два ключа использовались в [первом примере в Compiler Explorer](https://godbolt.org/z/MPo39KTxG) и в [примере с пятью проверками](https://godbolt.org/z/KaWWsb7Go). <sup>[1:11:31]</sup>

`template for` можно реализовать отдельно, поскольку сам по себе этот механизм не зависит от рефлексии. <sup>[1:11:52]</sup>

Степень готовности ветки Bloomberg лектор не берётся оценивать. В процессе стандартизации рефлексию пробовали реализовать и в GCC, и в Clang, чтобы проверить, насколько предлагаемые механизмы реализуемы в настоящих компиляторах. <sup>[1:12:07]</sup>

В выпущенной в сентябре версии EDG также есть экспериментальная поддержка. <sup>[1:12:46]</sup>

Для анализа кода в ReSharper C++ и CLion используется одна и та же реализация. Различие в том, какой компилятор можно использовать вместе со средой. <sup>[1:13:03]</sup>

В CLion можно выбрать GCC и скомпилировать код с рефлексией. В показанной конфигурации Visual Studio с ReSharper редактор понимает конструкции языка, но компилятор Microsoft их пока не поддерживает. <sup>[1:13:44]</sup>

По словам лектора, о полной поддержке рефлексии пока не заявляет ни один из перечисленных инструментов. <sup>[1:14:52]</sup>

<a id="part-28"></a>

## 28. Возможности генерации кода и вопросы о применении

В C++26 из рассмотренных механизмов доступны сплайсинг, создание данных со статическим временем хранения и определение агрегата. Лектор ожидает дальнейшего развития генерации кода. <sup>[1:15:40]</sup>

Например, хотелось бы генерировать классы с произвольными функциями и телами этих функций. Лектор упоминает существующее предложение расширить возможности генерации. <sup>[1:16:40]</sup>

**Какие применения есть помимо `to_string`, `from_string` и сериализации?** В качестве долгосрочной цели лектор называет возможность выразить средствами C++ действия, для которых сейчас требуются внешние генераторы вроде `moc` в Qt и UnrealHeaderTool. Пример для Qt — генерация кода для сигналов. <sup>[1:17:33]</sup>

В связи с упрощением реализации списков типов и `variant` лектор возвращается к примеру с `tuple`. Создание одной структуры по пакету типов заметно упрощает такую задачу метапрограммирования. <sup>[1:18:24]</sup>

В вопросе из аудитории упоминается компиляция часто выполняемых SQL-запросов через LLVM в ClickHouse. Лектор уточняет момент, в который происходит генерация кода в обсуждаемых примерах. Все операции над `std::meta::info` выполняются при компиляции самой программы. <sup>[1:18:53]</sup>

Для многих задач, решаемых внешней генерацией кода, сведений во время компиляции достаточно. Обсуждается и другой путь — расширить RTTI и хранить в исполняемом файле гораздо больше сведений о типах. <sup>[1:19:38]</sup>

При таком подходе размер исполняемого файла вырос бы за счёт данных, которые могут вообще не использоваться. А программе, которой эти сведения нужны, всё равно пришлось бы разбирать их во время исполнения, чтобы выполнить свой алгоритм. <sup>[1:19:58]</sup>

В вопросе о более сложных применениях упоминаются параметры шейдера. Лектор ожидает, что с появлением поддержки в компиляторах рефлексию начнут применять для многих задач, которые сейчас пытаются решать шаблонным метапрограммированием. <sup>[1:20:40]</sup>

[00:05]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=5s
[01:19]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=79s
[01:55]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=115s
[02:26]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=146s
[03:14]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=194s
[03:52]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=232s
[05:17]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=317s
[05:39]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=339s
[06:36]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=396s
[06:51]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=411s
[07:15]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=435s
[07:47]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=467s
[08:09]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=489s
[08:47]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=527s
[09:05]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=545s
[09:27]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=567s
[09:40]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=580s
[09:57]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=597s
[10:34]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=634s
[11:06]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=666s
[11:41]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=701s
[12:13]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=733s
[12:33]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=753s
[13:00]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=780s
[13:22]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=802s
[13:42]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=822s
[14:27]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=867s
[15:19]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=919s
[15:38]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=938s
[16:27]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=987s
[17:06]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=1026s
[17:35]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=1055s
[18:28]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=1108s
[18:56]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=1136s
[19:12]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=1152s
[19:28]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=1168s
[19:55]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=1195s
[20:39]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=1239s
[21:02]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=1262s
[21:22]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=1282s
[21:47]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=1307s
[22:18]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=1338s
[22:56]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=1376s
[23:41]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=1421s
[24:08]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=1448s
[24:26]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=1466s
[24:43]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=1483s
[25:04]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=1504s
[25:32]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=1532s
[26:05]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=1565s
[26:36]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=1596s
[26:53]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=1613s
[27:08]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=1628s
[27:25]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=1645s
[28:01]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=1681s
[28:25]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=1705s
[28:49]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=1729s
[29:12]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=1752s
[29:49]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=1789s
[30:20]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=1820s
[31:02]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=1862s
[31:28]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=1888s
[31:44]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=1904s
[32:15]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=1935s
[32:58]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=1978s
[33:21]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=2001s
[33:52]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=2032s
[34:23]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=2063s
[34:40]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=2080s
[35:00]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=2100s
[35:20]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=2120s
[35:45]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=2145s
[36:12]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=2172s
[36:17]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=2177s
[36:29]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=2189s
[36:48]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=2208s
[37:22]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=2242s
[37:51]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=2271s
[38:13]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=2293s
[38:52]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=2332s
[39:28]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=2368s
[40:11]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=2411s
[40:47]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=2447s
[41:05]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=2465s
[41:50]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=2510s
[42:23]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=2543s
[43:14]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=2594s
[44:08]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=2648s
[44:26]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=2666s
[45:06]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=2706s
[45:35]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=2735s
[46:08]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=2768s
[46:45]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=2805s
[46:55]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=2815s
[47:15]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=2835s
[47:37]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=2857s
[48:22]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=2902s
[49:06]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=2946s
[49:41]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=2981s
[49:52]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=2992s
[50:07]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=3007s
[50:21]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=3021s
[51:09]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=3069s
[51:45]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=3105s
[51:58]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=3118s
[52:07]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=3127s
[52:20]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=3140s
[52:33]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=3153s
[53:19]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=3199s
[53:48]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=3228s
[54:16]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=3256s
[54:47]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=3287s
[55:22]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=3322s
[55:39]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=3339s
[55:56]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=3356s
[56:23]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=3383s
[56:43]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=3403s
[56:57]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=3417s
[57:27]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=3447s
[57:47]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=3467s
[58:08]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=3488s
[58:44]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=3524s
[59:14]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=3554s
[59:39]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=3579s
[59:57]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=3597s
[1:00:34]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=3634s
[1:01:06]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=3666s
[1:01:37]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=3697s
[1:02:06]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=3726s
[1:02:27]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=3747s
[1:03:10]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=3790s
[1:03:28]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=3808s
[1:04:09]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=3849s
[1:04:43]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=3883s
[1:05:07]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=3907s
[1:05:28]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=3928s
[1:06:02]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=3962s
[1:07:02]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=4022s
[1:07:29]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=4049s
[1:07:43]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=4063s
[1:08:03]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=4083s
[1:08:24]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=4104s
[1:08:55]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=4135s
[1:09:33]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=4173s
[1:10:01]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=4201s
[1:10:23]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=4223s
[1:10:45]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=4245s
[1:11:07]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=4267s
[1:11:31]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=4291s
[1:11:52]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=4312s
[1:12:07]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=4327s
[1:12:46]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=4366s
[1:13:03]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=4383s
[1:13:44]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=4424s
[1:14:52]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=4492s
[1:15:40]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=4540s
[1:16:40]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=4600s
[1:17:33]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=4653s
[1:18:24]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=4704s
[1:18:53]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=4733s
[1:19:38]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=4778s
[1:19:58]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=4798s
[1:20:40]: https://www.youtube.com/watch?v=_-yUKwp5RDk&t=4840s
