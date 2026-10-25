# <a href="Home">Справочник по DSL</a>

<details><summary><a href="Preface">Предисловие</a></summary>

- [От составителя](Preface#от-составителя)
- [Особенности терминологии](Preface#особенности-терминологии)
- [Условные обозначения](Preface#условные-обозначения)
- [Благодарности](Preface#благодарности)
</details>
<details><summary><a href="DSL">Что такое DSL</a></summary>

- [О языке DSL](DSL#о-языке-dsl)
- [О формате DSL](DSL#о-формате-dsl)
- [Ограничения формата DSL](DSL#ограничения-формата-dsl)
</details>
<details><summary><a href="Creation">О создании словарей DSL</a></summary>

- [Простой словарь DSL](Creation#простой-словарь-dsl)  
- [Форматированный словарь DSL](Creation#форматированный-словарь-dsl)  
- [Рекомендуемые инструменты](Creation#рекомендуемые-инструменты)  
- [Рекомендуемая литература](Creation#рекомендуемая-литература)  
</details>
<details><summary><a href="Structure">Строение словаря DSL</a></summary>

- [Общие сведения](Structure#общие-сведения)  
- [Наименование файлов словаря](Structure#наименование-файлов-словаря)  
- [Файл основного текста](Structure#файл-основного-текста)  
- [Файл аннотации](Structure#файл-аннотации)  
- [Файл иконки](Structure#файл-иконки)  
- [Вспомогательный словарь аббревиатур](Structure#вспомогательный-словарь-аббревиатур)  
</details>
<details><summary><a href="Entry">Структура словарной статьи</a></summary>

- [Словарная статья](Entry#словарная-статья)  
- [Заголовок статьи](Entry#заголовок-статьи)  
- [Тело статьи](Entry#тело-статьи)  
</details>
<details><summary><a href="TagAbout">О тэгах DSL</a></summary>

- [Устройство тэгов](TagAbout#устройство-тэгов)  
- [Метасимволы и литералы](TagAbout#метасимволы-и-литералы)  
- [Общий синтаксис](TagAbout#общий-синтаксис)  
</details>

[Тэги форматирования текста](TagFormat)  
- [Тэг `[b] [/b]`](TagFormat#тэг-b-b)  
- [Тэг `[i] [/i]`](TagFormat#тэг-i-i)  
- [Тэг `[u] [/u]`](TagFormat#тэг-u-u)  
- [Тэг `[c] [/c]`](TagFormat#тэг-c-c)  
- [Тэг `[sup] [/sup]`](TagFormat#тэг-sup-sup)  
- [Тэг `[sub] [/sub]`](TagFormat#тэг-sub-sub)  
- [Тэг `[m] [/m]`](TagFormat#тэг-m-m)  
- [Тэг `['] [/']`](TagFormat#тэг--)  
- [Тэг `[br]`](TagFormat#тэг-br) 🥷  
- [Команда `^`](TagFormat#команда-)  

[Тэги словарной структуры](TagStructure)  
- [Тэг `[p] [/p]`](TagStructure#тэг-pp)  
- [Тэг `[t] [/t]`](TagStructure#тэг-tt) 🥷  
- [Тэг `[*] [/*]`](TagStructure#тэг-)  
- [Команда `@`](TagStructure#команда-)  

[Тэги поисковой обработки](TagSearch)  
- [Общие характеристики](TagSearch#общие-характеристики)  
- [Тэг `[ex] [/ex]`](TagSearch#тэг-exex)  
- [Тэг `[com] [/com]`](TagSearch#тэг-comcom)  
- [Тэг `[trn] [/trn]`](TagSearch#тэг-trntrn)  
- [Тэг `[trn1] [/trn1]`](TagSearch#тэг-trn1trn1) 🥷  
- [Тэг `[!trs] [/!trs]`](TagSearch#тэг-trstrs)  
- [Тэг `[lang] [/lang]`](TagSearch#тэг-langlang)  

[Тэги мультимедиа](TagMultimedia)  
- [Тэг `[s] [/s]`](TagMultimedia#тэг-ss)  
  - [Изображения](TagMultimedia#изображения)
  - [Звук](TagMultimedia#звук)
  - [Видео](TagMultimedia#видео)
- [Тэг `[video] [/video]`](TagMultimedia#тэг-videovideo) 🥷  
- [Тэг `[preview] [/preview]`](TagMultimedia#тэг-previewpreview) 🥷  

[Ссылки](TagLinks)  
- [Общие характеристики](TagLinks#общие-характеристики)  
- [Тэг `<< >>`](TagLinks#тэг-)  
- [Тэг `[ref] [/ref]`](TagLinks#тэг-refref)  
- [Тэг `[url] [/url]`](TagLinks#тэг-urlurl)  

[Служебные тэги и команды](TagService)  
- [Тэг `{{ }}`](TagService#h2com)  
- [Команда `( )`](TagService#h2alt)  
- [Команда `{ }`](TagService#h2hid)  
- [Команда `~`](TagService#h2tld)  
- [Команда `\`](TagService#h2bsl)  
- [Команда `#`](TagService#h2num)  

[Директивы предварительной обработки](Directives)  
- [Общее описание](Directives#общее-описание)  
- [Директива `#NAME`](Directives#директива-name)  
- [Директива `#INDEX_LANGUAGE`](Directives#директива-index_language)  
- [Директива `#CONTENTS_LANGUAGE`](Directives#директива-contents_language)  
- [Директива `#SOURCE_CODE_PAGE`](Directives#директива-source_code_page)  
- [Директива `#INCLUDE`](Directives#директива-include)  
- [Директива `#ICON_FILE`](Directives#директива-icon_file) 🥷  
- [Директива `#LANGUAGE`](Directives#директива-language)  
- [Директива `#FULL_NAME`](Directives#директива-full_name)  

<details><summary><a href="Compiler">Компилирование и компилятор DSL</a></summary>

- [Общие сведения](Compiler#общие-сведения)  
- [Графический интерфейс пользователя](Compiler#графический-интерфейс-пользователя)  
- [Командная строка](Compiler#командная-строка) 🥷  
- [Отчёт об ошибках](Compiler#отчёт-об-ошибках)  
</details>
<details><summary><a href="Colors">Цветовая палитра DSL</a></summary>

- [Ключевые цвета](#ключевые-цвета)  
- [Сортировка по группам оттенков](#сортировка-по-группам-оттенков)  
- [Сортировка по цветовой гамме](#сортировка-по-цветовой-гамме)  
</details>
<details><summary><a href="Languages">Списки языков</a></summary>

- [Языки, поддерживаемые Lingvo](Languages#языки-поддерживаемые-lingvo)  
- [Коды наименований языков](Languages#коды-наименований-языков)  
- [Коды локалей Microsoft](Languages#коды-локалей-microsoft)  
- [Кодовые страницы ANSI в Windows](Languages#кодовые-страницы-ansi-в-windows)  
</details>
<details><summary>Сопутствующие сведения</summary>

- [Поиск и индексирование в Lingvo](SearchIndex)  
</details>
