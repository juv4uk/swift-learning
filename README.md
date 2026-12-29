<!-- vyshnia-logo -->
<h5 align="center"><samp>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;,-.&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;,'&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;/&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;.--'.-'&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;.&nbsp;&nbsp;\&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;'&nbsp;.&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`---'&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;.-~~~~~~~~~~~~~~~~~~~~~-.<br>
&nbsp;(&nbsp;&nbsp;~&nbsp;&nbsp;~&nbsp;&nbsp;~&nbsp;&nbsp;~&nbsp;&nbsp;~&nbsp;&nbsp;~&nbsp;&nbsp;~&nbsp;&nbsp;)<br>
&nbsp;`-.__.-~~-.__.-~~-.__.--'<br>
&nbsp;|&nbsp;&nbsp;*&nbsp;&nbsp;.&nbsp;&nbsp;*&nbsp;&nbsp;.&nbsp;&nbsp;*&nbsp;&nbsp;.&nbsp;&nbsp;*&nbsp;&nbsp;|<br>
&nbsp;|=======================|<br>
&nbsp;|&nbsp;&nbsp;.&nbsp;&nbsp;*&nbsp;&nbsp;.&nbsp;&nbsp;*&nbsp;&nbsp;.&nbsp;&nbsp;*&nbsp;&nbsp;.&nbsp;&nbsp;|<br>
&nbsp;|_______________________|
</samp></h5>

# Swift крок за кроком

**Автор · Author:** [AHAPXICT](https://github.com/juv4uk)

Україномовний практичний курс **Swift 6 і розробки для Apple-платформ**. Маршрут побудований так, щоб ти міг почати на Windows, а після придбання MacBook перейти до Xcode та створення нативного застосунку.

## Мета

Підготуватися до самостійної початкової роботи на MacBook: розуміти Swift, користуватися macOS як середовищем розробника, працювати в Xcode, створювати інтерфейси на SwiftUI, зберігати дані, тестувати й налагоджувати застосунок.

Це навчальний маршрут до впевненого старту, а не обіцянка професійного рівня за 12 тижнів.

## Дві частини — один маршрут

| Етап | Коли | Результат |
|---|---|---|
| **I. Фундамент Swift (тижні 1–8)** | Windows / Linux / macOS | Мова, типи, пам'ять, concurrency, пакети, тести та готова логіка навчального трекера |
| **II. Apple-розробка (тижні 9–12)** | Після отримання MacBook | macOS, Xcode, SwiftUI, збереження даних, налагодження й завершений нативний застосунок |

Перші вісім тижнів і консольний проєкт доступні на Windows, Linux та macOS. **Для тижнів 9–12 потрібен Mac**, оскільки Xcode та Apple SDK не є повноцінно доступними на Windows/Linux.

## Навчальний маршрут — 12 тижнів

| Тиждень | Тема | Результат |
|---|---|---|
| 1 | Основи Swift: значення, типи, умови, цикли | Самостійні невеликі програми |
| 2 | Функції, колекції, Optional | Каталог навчальних тем |
| 3 | struct, class, enum, властивості | Модель предметної області |
| 4 | Протоколи, extensions, generics | Повторно використовуваний код |
| 5 | Closures, функції вищого порядку, помилки | Безпечна обробка даних |
| 6 | ARC, value/reference semantics, async/await, actor | Розуміння пам'яті й конкурентності |
| 7 | SwiftPM, модулі, Codable, XCTest, Git | Структурований пакет із тестами |
| 8 | Кросплатформний Study Tracker (CLI) | Перевірена модель, логіка та JSON-сховище |
| 9 | Підготовка Mac, macOS, Terminal, Xcode | Власний Xcode-проєкт, Simulator, збірка й запуск |
| 10 | SwiftUI: View, layout, state, списки, форми, навігація | Повноцінний інтерфейс трекера |
| 11 | Архітектура, SwiftData, асинхронність, мережа | Збереження даних і стани завантаження/помилок |
| 12 | Тестування, налагодження, доступність, збірка | Завершений macOS-застосунок і власний релізний чекліст |

Детальний календар: [CURRICULUM.md](CURRICULUM.md).

## Платформи

| Можливість | Windows | Linux | macOS |
|---|:---:|:---:|:---:|
| Swift і стандартна бібліотека | ✓ | ✓ | ✓ |
| Консольні програми та Swift Package Manager | ✓ | ✓ | ✓ |
| XCTest у Swift-пакеті | ✓ | ✓ | ✓ |
| JSON, файли, async/await | ✓ | ✓ | ✓ |
| Xcode, Apple SDK, SwiftUI для Apple-платформ | — | — | ✓ |
| Simulator, підписування та архівування Apple-застосунків | — | — | ✓ |

На Windows інтерактивний REPL не підтримується: для окремих файлів використовуй `swiftc`, `swift run` або навчальний PowerShell-скрипт.

## Android-довідник

Для навчання з телефона є окремий офлайн-застосунок **[Swift Pocket Guide](android-handbook/README.md)** на Kotlin та Jetpack Compose. У ньому є короткі пояснення Swift, приклади коду, пошук, словник, закладки й локальний прогрес. Він не запускає Swift-код і не замінює основний курс.

## Якщо ти зовсім новачок

Почни з [гіда «Старт із нуля»](docs/START-HERE.md). У ньому пояснено, що таке Swift, термінал, компілятор, Git і Swift Package Manager, а також є перше заняття на 30 хвилин і розділ із типовими помилками. Для швидкого повторення термінів використовуй [словник Swift](docs/GLOSSARY.md).

## З чого почати

1. Якщо це перше знайомство з програмуванням, пройди [«Старт із нуля»](docs/START-HERE.md).
2. Пройди [урок 0 — підготовка середовища](lessons/00-platform-setup.md).
3. Виконуй [GitHub Issues #1–#8](https://github.com/juv4uk/swift-learning/issues) — це твій журнал навчання.
4. Після восьмого тижня переходь до [Apple-етапу](docs/MACBOOK-ROADMAP.md) та Issues #9–#12.

## Швидкий старт

```bash
git clone https://github.com/juv4uk/swift-learning.git
cd swift-learning
swift --version
swift build
swift run
swift test
```

### Windows (PowerShell)

```powershell
.\scripts\run-example.ps1 01-hello
swift build
swift run
swift test
```

### Linux / macOS (Terminal)

```bash
./scripts/run-example.sh 01-hello
swift build
swift run
swift test
```

Інструкції: [Windows](docs/SETUP-WINDOWS.md), [Linux](docs/SETUP-LINUX.md), [macOS](docs/SETUP-MACOS.md).

## Як проходити курс

- Рекомендований ритм: 5 занять на тиждень, 45–60 хвилин на день. Apple-етап може вимагати більше часу на освоєння Xcode.
- Набирай приклади самостійно, змінюй їх і пояснюй собі результат.
- Не копіюй готове рішення вправи: спочатку спробуй сам, потім проси підказку або рев'ю.
- Фіксуй прогрес Git-комітами та коментарями в Issue.
- Не позначай платформу перевіреною, якщо реально не збирав і не запускав проєкт на ній.

## Принципи

- Пояснення та завдання — українською; API й ідентифікатори — у звичному Swift-стилі англійською.
- Спочатку стандартна бібліотека; залежності додаються лише за потреби.
- Спершу відокремлюй модель і логіку від інтерфейсу, потім підключай SwiftUI.
- Версії Xcode, macOS та SDK не фіксуються назавжди: перед встановленням перевіряй офіційну сумісність зі своєю моделлю Mac.
- Основний інструмент Apple-етапу — Xcode і SwiftUI; UIKit/AppKit вивчай за потреби, не намагаючись охопити всі фреймворки одразу.

## Офіційні ресурси Apple

- [Xcode — системні вимоги та сумісність](https://developer.apple.com/xcode/system-requirements/)
- [Apple: Develop apps for Apple platforms](https://developer.apple.com/tutorials/app-dev-training/)
- [SwiftUI Pathway](https://developer.apple.com/swiftui/get-started)
- [SwiftUI documentation](https://developer.apple.com/documentation/swiftui)

## Права та ВОЛЬНОСТІ

**Авторство.** Авторська робота в цьому репозиторії є виключно роботою AHAPXICT. Автор не дозволяє применшувати його внесок у розвиток наук і технологій або приписувати його роботу машині чи іншій людині.

**Authorship.** The authored work in this repository is solely the work of AHAPXICT. The author does not permit belittling this contribution to science and technology, or attributing the work to a machine or to another person.

Виправлення історичної помилкової атрибуції та правило проти машинних авторів і співавторів: [AUTHORSHIP-CORRECTION.md](AUTHORSHIP-CORRECTION.md).

Авторська робота в цьому сховищі — під ВОЛЬНОСТЯМИ. Дослівний текст: [LICENSE](LICENSE). Сторонні складники лишаються під умовами своїх авторів.

Історичні машинні записи авторства та співавторства в Git зафіксовані в [реєстрі корекцій атрибуції](https://github.com/juv4uk/pravda/blob/master/docs/AUTHORSHIP-CORRECTIONS-2026-12-23.md); ці записи не визнаються людським авторством.
