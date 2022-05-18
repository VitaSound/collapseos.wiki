# Collapse OS

*Технология первоночальной загрузки (bootstrap) в пост апокалипсисе*

[Winter is coming](http://collapseos.org/why.html) - Грядет зима и операционная система Collapse OS стремится смягчить жизнь в тяжелые времена. Это Forth операционная система ([почему Forth?](http://collapseos.org/forth.html)) и коллекция инструментов и документации, собранных с одной целью: сохранить возможность к программиррованию микрроконтроллеров во времена, когда наступит [коллапс нашей цивилизации](http://collapseos.org/civ.html) (пост апокалипсис). Предназначена для:

1. Запуска на минимальных импровизированных самодельных машинах.
2. Интерфейсов с помощью подручных средств (паралелльный интерфейс, клавиатура, дисплей).
3. Редактирования текстовых файлов
4. Компиляции ассемблерного кода для широкого спектра процессоров(CPU) и микроконтроллеров(MCU).
5. Считывания и записи с широкого спектра устройств хранения данных.
6. Сборки самой себя для развертывания на другой машине

Кроме того, цель этого проекта - быть автономным и самодостаточным. Имея копию этого проекта, способный
и творческий челове должен уметь создавать и устанавливать Collapse OS без внешних ресурсов (например Интернета)
на машине имеющейся у него архитектуры, собранной из добытых деталей с помощью низкотехнологиичных инструментов. 

# Status
Проект Collapse OS [готов](http://collapseos.org/roadmap.html#completed)! Вы можете [скачать его тут](http://collapseos.org/download.html). Основные моменты:

* Запускается на Z80, 8086, 6809 и 6502 с очень слабыми ресурсами. [См. список поддерживаемого оборудования](http://collapseos.org/hardware.html).
* Может компилировать ассемблер Z80, AVR, 8086, 6809 и 6502 в двоичные коды.
* Может дизассемблировать 6502 и 6809.
* Может эмулировать 6502 and 6809 (в самой Collapse OS!).
* Может программирровать AVR микроконтроллеры.
* Имеется текстовый редактор командной строки Forth'а в традиционном виде, а так же текстовый редактор, вдохновленный UNIX VI.
* Имеется визуальный редактор двоичного кода
* Имеется полноценный, не плохо оснащенный интерпретатор Forth.
* Очено просто: реальная часть кода(за исключением CVM, POSIX tools, doc, но включая в себя все, что потребуется компьютеру после коллапса, чтобы полностью выполнять свои задачи на всех поддерживаемых устройствах) составляет менее 200 килобайт.
* Выполняется в любом POSIX окружении в виртуальной машине, написанной на С.
Built from a POSIX environment with minimal tooling: only cc, make and curses are needed.
* Собирается в среде POSIX с минимальным набором инструментов: требуется только cc, make и curses

# Начало работы
Collapse OS можно [скачать тут](http://collapseos.org/download.html).

Документация в текстовых файлах находится в "doc/". Начиная от "intro.txt". Кроме того, James Stanley хостит [онлайн версию документации Collapse OS для просмотра через браузер](https://incoherency.co.uk/collapseos/).

Другой интересной альтернативой является экспорт документации [в формате PDF от Michael Schierl](https://schierlm.github.io/CollapseOS-Web-Emulator/documentation.html) ([код для генерации](https://github.com/schierlm/CollapseOS-Web-Emulator/tree/master/pdf)). В отличие от экспорта James'а, оно не обновляется автоматически, но это отличный способ распечатать все сразу

You can also try Collapse OS directly on your browser with Michael Schierl's JS Collapse OS emulator which is awesome but it isn't always up to date. The "Javascript Forth" version is especially awesome: it's not a z80 emulator, but a javascript port of Collapse OS!

Еще можно попробовать Collapse OS напрямую в вашем браузерре с эмулятором от [Michael Schierl's - JS Collapse OS emulator](https://schierlm.github.io/CollapseOS-Web-Emulator/) который просто потрясающий, но он не всегда актуален. Версия "JavaScript Forth" особенно удивительна: это не эмулятор z80, а порт Collapse OS на JavaScript!

# Краудфайндинг

Вы вдохновились идеями Collapse OS и хотели бы внести пожертвования на развитие? Автор не занимается сбором пожертвований, но если вы богатый филантроп, [то возможно мы могли бы придумать что-нибудь.](http://collapseos.org/funding.html)

# Обсуждения

Лучшее место для обсуждения проекта - в [приватном мейллисте](http://collapseos.org/discuss.html).

Collapse OS изначально располагалась на [Github](https://github.com/hsoft/collapseos) и там имеется несколько интересных дискуссий в issues.

На многие вопросы, которые у вас могли возникнуть, возможно, уже обсуждены и на них даны ответы в ходе [большой дискуссии на Reddit](https://old.reddit.com/r/collapse/comments/dejmvz/collapse_os_bootstrap_postcollapse_technology/). Автор ответил там на многие вопросы.

Так же было [интересное обсуждение на Hacker News](https://news.ycombinator.com/item?id=21182628) про Collapse OS (а так же [еще одно](https://news.ycombinator.com/item?id=23450287) и [еще одно](https://news.ycombinator.com/item?id=25910108)), Но автор не участвовал, потому что не имеет аккаунта на HN. Кроме того, похоже, что сообщество не осознает коллапса (хотя в последнее время они прониклись идеей), поэтому участие в этом обсуждении мне показалось утомительным. Но пользователь "yellowapple" отлично ответил на множество вопросов примерно так же, как ответил бы автор проекта (по его мнению).

# Похожие темы

Вот список связанных тем, которые заслуживают внимания по мнению автора проекта:

[Public Domain Books to Restart Computer Technology](https://blogbyjoshcogliati.blogspot.com/2021/05/public-domain-books-to-restart-computer.html)

[Civboot: a civilizational bootstrapper](https://github.com/civboot/civboot)

[Simplifier](https://simplifier.neocities.org/)

[Sci.Electronics.Repair FAQ](https://www.repairfaq.org/)

[The Vintage Technology Digital Archive](http://vtda.org/)

[A big collection of Apple-related documentation](https://www.apple.asimov.net/)

[Daniel Marks' electronic designs focusing on resilience](https://github.com/profdc9/)
