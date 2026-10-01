
# Компилирование и компилятор DSL

[Общие сведения](#общие-сведения)  
[Графический интерфейс пользователя](#графический-интерфейс-пользователя)  
[Командная строка](#командная-строка)  
[Отчёт об ошибках](#отчёт-об-ошибках)  

## Общие сведения

Для использования словарей DSL в программе Lingvo их необходимо преобразовать в формат LSD. LSD является форматом, изложенным на машинно-ориентированном языке, т.е. предназначенным для лучшего понимания компьютером. Кроме того, LSD — это своеобразный контейнер, в который помещаются объединённые, сжатые и перекодированные данные исходных файлов DSL, а также упаковываются связанные медиа-файлы, если такие есть в словаре. Процесс преобразования называется компилированием, а утилита, выполняющая процесс — компилятором.  

Во время компилирования также осуществляется синтаксическая проверка конструкций языка DSL и диагностика ошибок.  

Компилятор входил в состав дистрибутива Lingvo, начиная с первых версий. До версии 6.0 это был небольшой исполняемый файл `LC.EXE` (_сокращение от Lingvo Converter_), работающий только из командной строки. В версии 6.0 утилита получила графический интерфейс и новое название <abbr title="Компилятор DSL">DSL Compiler</abbr>, которое сохраняется до настоящего времени. Современный DSL Compiler может работать в двух режимах: через диалоговое окно графического интерфейса и из командной строки.  


## Графический интерфейс пользователя

Значение большинства элементов диалогового окна DSL Compiler самоочевидно и не нуждается в комментариях, поэтому данное описание выборочно коснётся лишь некоторых из них.  

[[https://github.com/yozhic/DSL-Reference/blob/master/source/images/dslcomp_gui.png]]  

- Элемент **<abbr title="Значок">Icon</abbr>**. Когда в комплекте DSL словаря есть иконка, она отображается в данном элементе (как на снимке). Иногда файл иконки есть, но она не отображается. Причины могут быть следующими:
  1. В имени файла иконки содержатся нерекомендуемые символы, например, точка `.`. Подробнее см. в главе [Наименование файлов словаря](Structure#наименование-файлов-словаря).
  2. Не соблюдены необходимые свойства графического файла. Подробнее см. в главе [Иконка](Structure#файл-иконки).
- Радиокнопка **<abbr title="Изменяемый пользовательский словарь">LUD</abbr>**. Предназначена для преобразования исходного файла в формат пользовательского редактируемого словаря Lingvo. Становится доступной только в тех случаях, когда исходным файлом является:
  1. Пользовательский редактируемый словарь ADC — устаревший формат, существовавший в первых версиях Lingvo до 5.0 включительно. Для успешного преобразования при файле `*.adc` необходимо наличие дополняющей его части — файла `*.adt`, содержащего тела словарных статей.
  2. Пользовательский редактируемый словарь LUD, созданный в предыдущих версиях Lingvo. Для успешного преобразования при файле `*.lud` необходимо наличие дополняющей его части — файла `*.adх`, содержащего тела словарных статей.
- Радиокнопка **<abbr title="Исходный текст">DSL</abbr>**. Предназначена для декомпилирования словарей LSD в исходный набор файлов словаря DSL, а также, начиная с Lingvo 9, словарей LUD в DSL. В компиляторах, входящих в официальный дистрибутив ABBYY Lingvo, при выборе LSD файла эта кнопка всегда недоступна.
- Переключатель **<abbr title="Выводить предупреждения">Output warnings</abbr>**. Влияет на содержимое отчёта об ошибках. Не влияет на появление во время компилирования диалоговых окон с предупреждениями (об отсутствии иконки, аннотации и т.п.).
- Переключатель **<abbr title="Автоматически добавлять разметку, необходимую для поиска по содержимому карточек словаря">Create dictionary ready for indexing</abbr>**:
  - Включает автоматическую разметку, при которой тело каждой словарной статьи заключается в тэги зоны индексирования переводов. Наличие зон индексирования необходимо для осуществления поиска слов по тексту словаря. Подробнее см. в разделе [Тэги поисковой обработки](TagSearch).
  - Для создания разметки компиляторы с 6.5 по ранние версии x5 использовали тэги `[trn]`. Это порождало конфликт вложенности одинаковых тэгов в случае если до начала компилирования словарь уже содержал `[trn]`, расставленные вручную. Во избежание подобных ситуаций в Lingvo 15.0.847.0 был введён в употребление специальный тэг автоматической разметки `[trn1]`, вследствие чего упомянутый конфликт более не возникает. Подробнее см. в главе [Тэг `[trn1]`](TagSearch#тэг-trn1trn1).
  - В связи с вышесказанным отметим, что замечание официального справочного руководства Lingvo x6 о неприменимости автоматической разметки к словарям с предварительно расставленными `[trn]` является устаревшим и относится к компиляторам ранних версий<a name="fntref1"></a><a href="#fnt1"><sup>[1]</sup></a>.
  - Автоматическую разметку следует отключать при компилировании вспомогательных словариков аббревиатур `*_abrv.dsl`. Подробнее см. в главе [Вспомогательный словарь аббревиатур](Structure#вспомогательный-словарь-аббревиатур).


## Командная строка

> [!NOTE]<br>
> 🥷 Недокументированная функция

Помимо стандартного способа через диалоговое окно, управление компилятором также осуществляется из командной строки. При этом дополнительно становится доступна функция пакетной (массовой) обработки словарей. Как известно, в своих первых версиях компилятор был только консольным. В Lingvo 6.0 ему на смену пришёл оконный. В Lingvo x5 оба интерфейса воссоединились. О «возвращении» консольного интерфейса стало известно из [сообщения](http://forum.lingvo.ru/actualthread.aspx?bid=2&tid=139095&pg=-1 "⚠️ недоступен: forum.lingvo.ru") службы тех-поддержки ABBYY на форуме Lingvo. В ответ на просьбы пользователей специалист службы описал параметры консольного режима в общих чертах и отметил, что они являются недокументированными и компания не гарантирует стабильность их работы.  

Ниже приведён список известных на сегодняшний день консольных параметров. Не все из них были перечислены в сообщении специалиста, о существовании некоторых пользователи узнавали самостоятельно.  

Общий синтаксис. Параметры состоят из _имени_ и _значения_. Перед _именем_ ставится знак дефиса `-`. Разделитель между _именем_ и _значением_ — знак равенства `=`. Некоторые _значения_ должны заключаться в двойные кавычки. В левой колонке списка приводится параметр со _значением_ по умолчанию, в правой перечисляются все возможные _значения_.  

### Список известных параметров:

<table>
<tr>
  <td><tt>-src="SrcPath"</tt></td>
  <td><b>Обязательный параметр</b>.<br><tt>SrcPath</tt> — имя исходного файла или папки для обработки.<br>При указании папки обрабатываются все содержащиеся в ней файлы DSL, но без рекурсии, т.е. содержимое подпапок не обрабатывается.</td>
</tr>
<tr>
  <td><tt>-action=lsd</tt></td>
  <td>Тип создаваемого словаря:<br><tt>lsd</tt> — нередактируемый словарь с форматированием (<i>по умолчанию</i>);<br><tt>lud</tt> — простой словарь типа слово-перевод. LUD может быть создан только в том случае, если исходным файлом является <tt>*.adc</tt> или <tt>*.lud</tt>, скомпилированный в одной из предыдущих версий Lingvo.</td>
</tr>
<tr>
  <td><tt>-encoding=u</tt></td>
  <td>Кодировка исходного текста:<br><tt>u</tt> — Unicode UTF-16 LE (<i>по умолчанию</i>);<br><tt>a</tt> — ANSI.</td>
</tr>
<tr>
  <td><tt>-dst="DstPath"</tt></td>
  <td><tt>DstPath</tt> — имя результирующего файла словаря или целевой папки.<br>По умолчанию создаётся из имени исходного файла путём замены расширения.<br>Если в параметре <tt>-src</tt> указана папка, то в параметре <tt>-dst</tt> тоже должна быть указана папка.</td>
</tr>
<tr>
  <td><tt>-dde=0</tt></td>
  <td>Создание файла отчёта <tt>*.dde</tt> об ошибках при компилировании:<br><tt>0</tt> — не создавать (<i>по умолчанию</i>);<br><tt>1</tt> — создавать.</td>
</tr>
<tr>
  <td><tt>-warnings=0</tt></td>
  <td>При создании файла отчёта <tt>*.dde</tt>:<br><tt>0</tt> — не выводить предупреждений (<i>по умолчанию</i>);<br><tt>1</tt> — выводить предупреждения.</td>
</tr>
<tr>
  <td><tt>-message=1</tt></td>
  <td>Диалоговое окно с сообщением об окончании компилирования:<br><tt>0</tt> — не показывать;<br><tt>1</tt> — показывать (<i>по умолчанию</i>).</td>
</tr>
<tr>
  <td><tt>-replace</tt></td>
  <td>Перезаписывать файлы без вопросов. Этот параметр употребляется без <i>значения</i>.</td>
</tr>
<tr>
  <td><tt>-index=0</tt></td>
  <td>Автоматическая разметка текста для индексирования:<br><tt>0</tt> — не выполнять (<i>по умолчанию</i>)<br><tt>1</tt> — выполнять.</td>
</tr>
<tr>
  <td><tt>-log=0</tt></td>
  <td>Служебные сообщения компилятора (об отсутствующих частях словаря и пр.):<br><tt>0</tt> — показывать в диалоговых окнах (<i>по умолчанию</i>);<br><tt>1</tt> — перенаправлять в файл отчёта <tt>*.log</tt> (т.н. тихий режим).</td>
</tr>
</table>

_Пример командной строки для DSL Compiler_:  

```
Dslcomp.exe -src="c:\MyDictionaries\New" -encoding=a -dst="c:\Destination\Result" -dde=1 -warnings=1 -message=0 -replace -index=1 -log=1
```


## Отчёт об ошибках

В процессе компилирования словаря производится проверка синтаксиса DSL и работоспособности словарных конструкций. Результаты проверки могут быть записаны в специальный файл отчёта. Запись отчёта включается в окне компилятора переключателем <abbr title="Создавать файл ошибок">Create error log file</abbr>. Отметим, что данный переключатель влияет только на создание отчёта. Синтаксическая проверка выполняется в любом случае, в независимости от его состояния.  

Отчёт создаётся в папке с исходными файлами. Файлу отчёта присваивается имя файла основного текста и расширение `*.dde`.  

Проблемы, выявленные при проверке делятся на два типа: _ошибки_ и _предупреждения_. Разница между ними заключается в том, что статьи с _ошибками_ исключаются из скомпилированного словаря, а статьи с _предупреждениями_ — нет.  

Вся отчётная информация в DDE заключается в тэги служебных комментариев `{{ }}`.  

В начало DDE помещается информация о выявленных проблемах. Для этого из исходного текста копируются проблемные статьи. Копируются полностью, от начала до конца. Отладочные сообщения помещаются внутри статей на проблемные строки, в конец строк. Каждое подобное сообщение содержит:  

1. Указание типа проблемы: _ошибка_ или _предупреждение_.
2. Краткое описание проблемы.
3. Указание исходного файла, в котором найдена проблема (полный путь, имя, расширение).
4. Указание номера строки, где найдена проблема (согласно счёту строк в исходном файле).

_Пример сообщения об ошибке — Запись в DDE_:  

```
number sign
	[m1]1) [trn]признак числа, знак "#"[/trn][/m]{{Error: Pre-processor command must be placed at the beginning of the line. (File: "C:\TestDir\TestDic.dsl", Line: 69351)}} 
	[m1]2) [trn]знак числа (плюс или минус)[/trn][/m]
```

_Пример сообщения о предупреждении — Запись в DDE_:  

```
accessible
	[m1]1) [trn]доступный; достижимый.[/trn][/m]
	[m1]2) [trn]общедоступный, понятный.[/trn][/m]
	[m1]3) [trn]поддающийся; податливый.[/trn] [p]Syn[/p]: [ref]pliant[/ref].[/m]{{Warning: Suspended reference "pliant". (File: "C:\TestDir\SubDir\TestDic.dsl", Line: 263)}} 
	[m1]4) [p]тех.[/p] [trn]удобный.[/trn][/m]
```

Далее выводится информация об общем количестве проблем отдельно по каждому типу:  

_Отчёт об общем количестве проблем — Запись в DDE_:  

```
{{Errors: 1. Warnings: 6.}}
```

Далее выводится список отсутствующих медиа-файлов. Медиа-файл попадает в список в том случае, когда ссылка на него содержится в тексте словаря, а сам файл отсутствует в папке словаря во время компилирования.  

_Отчёт об отсутствующих медиа-файлах — Запись в DDE_:  

```
C:\TestDir\TestPicture.jpg was not found.
C:\TestDir\TestSound.wav was not found.
```

В конце DDE помещается информация о количестве статей, <u>вошедших в скомпилированный LSD</u>, т.е. только тех, которые не содержат ошибок. Информация разбивается на две части: число _заголовков_ и число _тел_, т.о. если в словаре есть статьи с несколькими _заголовками_, то эти числа будут различаться. _Тела_ статей при этом именуются _карточками_:  

_Отчёт о количестве статей — Запись в DDE_:  

```
{{Number of headwords: 118647. Number of entries: 114843.}}
```

При подсчёте статей учитывается наличие [дочерних статей](TagStructure#команда-), которые в этом случае расцениваются как самостоятельные. Так, например, если словарь состоит из 2х статей и одна из них содержит 3 дочерние, то их общее количество в отчёте будет равным 5.  

Данные о количестве статей из этой части отчёта обычно используются в аннотациях.  

### Список известных ошибок

На сегодняшний день выявлено и воспроизведено 77 ошибок.  

<table>
<tr><th colspan=3>Сортировка по английскому описанию</th></tr>
<tr><td>1.</td><td>Closing quotation mark missing inside tag parameters string: "&hellip;".</td>	<td>Незакрытые кавычки в строке параметров тега: "&hellip;".</td></tr>
<tr><td>2.</td><td>Closing symbol ")" of optional headword part missing.</td>	<td>Отсутствует символ закрытия альтернативной части заголовка ")".</td></tr>
<tr><td>3.</td><td>Closing symbol "}" of non-sorted headword part missing.</td>	<td>Отсутствует символ закрытия несортируемой части заголовка "}".</td></tr>
<tr><td>4.</td><td>Closing tag "[/x]" without an opening one.</td>	<td>Закрывающий тег "[/x]" при отсутствии открывающего.</td></tr>
<tr><td>5.</td><td>Closing tag is missing.</td>	<td>Отсутствует закрывающий тег.</td></tr>
<tr><td>6.</td><td>Closing tag missing: "[/x]".</td>	<td>Отсутствует закрывающий тег: "[/x]".</td></tr>
<tr><td>7.</td><td>Code page "&hellip;" is not supported.</td>	<td>Кодовая страница "&hellip;" не поддерживается.</td></tr>
<tr><td>8.</td><td>Content language not specified.</td>	<td>Не указан язык перевода.</td></tr>
<tr><td>9.</td><td>Dictionary name &hellip; contains non-ASCII symbols.</td>	<td>Имя словаря "&hellip;" содержит символы, не входящие в набор ASCII.</td></tr>
<tr><td>10.</td><td>Dictionary name not specified.</td>	<td>Не указано имя словаря.</td></tr>
<tr><td>11.</td><td>Dictionary name too long: &hellip; .</td>	<td>Слишком длинное имя словаря: "&hellip;".</td></tr>
<tr><td>12.</td><td>Empty card.</td>	<td>Пустая статья.</td></tr>
<tr><td>13.</td><td>Empty entry headword.</td>	<td>Пустой заголовок карточки.</td></tr>
<tr><td>14.</td><td>Empty parameter for pre-processor keyword: "&hellip;".</td>	<td>Не указан параметр для директивы препроцессора: "&hellip;".</td></tr>
<tr><td>15.</td><td>Empty pre-processor line.</td>	<td>Пустая строка препроцессора.</td></tr>
<tr><td>16.</td><td>Empty sub-card.</td>	<td>Пустая подкарточка.</td></tr>
<tr><td>17.</td><td>Empty sub-heading.</td>	<td>Пустой подзаголовок.</td></tr>
<tr><td>18.</td><td>Empty tag parameter name: "&hellip;".</td>	<td>Не указано имя параметра тега: "&hellip;".</td></tr>
<tr><td>19.</td><td>Empty value of tag parameter: "&hellip;".</td>	<td>Не задано значение параметра тега: "&hellip;".</td></tr>
<tr><td>20.</td><td>Entry name &hellip; is too long.</td>	<td>Слишком длинное имя статьи &hellip;.</td></tr>
<tr><td>21.</td><td>File disk:\path\file.dsl already processed.</td>	<td>Файл "disk:\path\file.dsl" уже обработан.</td></tr>
<tr><td>22.</td><td>File disk:\path\file.dsl must be ANSI encoded.</td>	<td>Файл "disk:\path\file.dsl" должен быть в ANSI кодировке.</td></tr>
<tr><td>23.</td><td>File disk:\path\file.dsl must be Unicode encoded.</td>	<td>Файл "disk:\path\file.dsl" должен быть в Unicode кодировке.</td></tr>
<tr><td>24.</td><td>Headword "&hellip;" already processed.</td>	<td>Заголовок "&hellip;" уже обработан.</td></tr>
<tr><td>25.</td><td>Headword too long.</td>	<td>Слишком длинный заголовок.</td></tr>
<tr><td>26.</td><td>Incomplete sub-entry.</td>	<td>Подкарточка не окончена.</td></tr>
<tr><td>27.</td><td>Index language not specified.</td>	<td>Не указан исходный язык.</td></tr>
<tr><td>28.</td><td>Invalid format of tag parameters string: "&hellip;".</td>	<td>Неверный формат строки параметров тега: "&hellip;".</td></tr>
<tr><td>29.</td><td>Invalid number of parameters for the ref tag.</td>	<td>Неверное количество параметров для тега ref.</td></tr>
<tr><td>30.</td><td>Language "&hellip;" is not supported.</td>	<td>Язык "&hellip;" не поддерживается.</td></tr>
<tr><td>31.</td><td>Language identifier "&hellip;" is not a number.</td>	<td>Идентификатор языка "&hellip;" не является числом.</td></tr>
<tr><td>32.</td><td>Language identifier "&hellip;" is not supported.</td>	<td>Идентификатор языка "&hellip;" не поддерживается.</td></tr>
<tr><td>33.</td><td>Margin value cannot be more than 9.</td>	<td>Величина абзацного отступа не должна превышать 9.</td></tr>
<tr><td>34.</td><td>Name extension for tag "[x]" is illegal.</td>	<td>Использование расширения имени для тега "[x]" запрещено.</td></tr>
<tr><td>35.</td><td>Nested references to other cards not allowed.</td>	<td>Вложенная ссылка на карточку недопустима.</td></tr>
<tr><td>36.</td><td>No comment closing brackets.</td>	<td>Отсутствуют закрывающие комментарий скобки.</td></tr>
<tr><td>37.</td><td>No comment opening brackets.</td>	<td>Отсутствуют открывающие комментарий скобки.</td></tr>
<tr><td>38.</td><td>No tags allowed in multimedia zone.</td>	<td>Использование тегов внутри зоны мультимедиа запрещено.</td></tr>
<tr><td>39.</td><td>No tags allowed in references to cards.</td>	<td>Использование тегов внутри ссылки на карточку запрещено.</td></tr>
<tr><td>40.</td><td>No tags allowed in transcription zone.</td>	<td>Использование тегов внутри зоны транскрипции запрещено.</td></tr>
<tr><td>41.</td><td>No tags allowed in URL.</td>	<td>Использование тегов внутри URL запрещено.</td></tr>
<tr><td>42.</td><td>Only optional part in headword.</td>	<td>Заголовок целиком состоит из альтернативной части.</td></tr>
<tr><td>43.</td><td>Only preview tags may be placed inside multimedia tags.</td>	<td>Внутри мультимедиа тегов могут находиться только теги Preview.</td></tr>
<tr><td>44.</td><td>Open reference tag "<<" missing.</td>	<td>Отсутствует тег открытия ссылки "<<".</td></tr>
<tr><td>45.</td><td>Opening non-sorted headword part symbol "{" missing.</td>	<td>Отсутствует символ открытия несортируемой части заголовка "{".</td></tr>
<tr><td>46.</td><td>Opening symbol "(" of optional headword part missing.</td>	<td>Отсутствует символ открытия альтернативной части заголовка "(".</td></tr>
<tr><td>47.</td><td>Parameter for pre-processor keyword "&hellip;" must be in quotes.</td>	<td>Параметр для директивы препроцессора "&hellip;" должен быть заключен в кавычки.</td></tr>
<tr><td>48.</td><td>Pre-processor command must be placed at the beginning of the line.</td>	<td>Директива препроцессора должна начинаться с новой строки.</td></tr>
<tr><td>49.</td><td>Preview tags must be placed inside [s] or [video] tags.</td>	<td>Preview должен находиться внутри тега [s] или [video].</td></tr>
<tr><td>50.</td><td>Prohibited quotation marks in tag parameter: "&hellip;".</td>	<td>Недопустимое использование кавычек в параметре тега: "&hellip;".</td></tr>
<tr><td>51.</td><td>Prohibited sub-entry symbol "@".</td>	<td>Неправильное использование символа начала подкарточки "@".</td></tr>
<tr><td>52.</td><td>Prohibited symbol in tag name: "&hellip;".</td>	<td>Недопустимый символ в имени тега: "&hellip;".</td></tr>
<tr><td>53.</td><td>Prohibited symbol in tag parameter name: "&hellip;".</td>	<td>Недопустимый символ в имени параметра тега: "&hellip;".</td></tr>
<tr><td>54.</td><td>Prohibited symbol in tag parameter value: "&hellip;".</td>	<td>Недопустимый символ в значении параметра тега: "&hellip;".</td></tr>
<tr><td>55.</td><td>Redundant opening of non-sorted headword part.</td>	<td>Повторное открытие несортируемой части заголовка.</td></tr>
<tr><td>56.</td><td>Redundant opening of optional headword part.</td>	<td>Повторное открытие альтернативной части заголовка.</td></tr>
<tr><td>57.</td><td>Redundant opening tag "[x]"</td>	<td>Повторный открывающий тег "[x]".</td></tr>
<tr><td>58.</td><td>Repeated symbol "[" is not allowed.</td>	<td>Повторное использование символа начала имени тега "[" недопустимо.</td></tr>
<tr><td>59.</td><td>Tag "&hellip;" cannot be placed in non-indexed zone.</td>	<td>Тег "[x]" не может находиться внутри неиндексируемой зоны.</td></tr>
<tr><td>60.</td><td>Tag "&hellip;" may have only one parameter.</td>	<td>Тег "[x]" может иметь только один параметр.</td></tr>
<tr><td>61.</td><td>Tag "&hellip;" must have no parameters.</td>	<td>Тег "[x]" не должен иметь параметров.</td></tr>
<tr><td>62.</td><td>Tag "[!trs]" must be placed in indexed zones.</td>	<td>Тег "[!trs]" может находиться только внутри одной из зон индексации.</td></tr>
<tr><td>63.</td><td>Tag closing symbol "]" missing.</td>	<td>Отсутствует символ конца имени тега "]".</td></tr>
<tr><td>64.</td><td>Tag name is missing.</td>	<td>Не указано имя тега.</td></tr>
<tr><td>65.</td><td>Tag opening symbol "[" missing.</td>	<td>Отсутствует символ начала имени тега "[".</td></tr>
<tr><td>66.</td><td>Tag parameters missing: "&hellip;".</td>	<td>Отсутствуют параметры тега: "[x]".</td></tr>
<tr><td>67.</td><td>The symbol "[" is not allowed inside references.</td>	<td>Использование символа начала имени тега "[" недопустимо внутри ссылки.</td></tr>
<tr><td>68.</td><td>There is a tag inside preview tags.</td>	<td>Тег внутри тега Preview.</td></tr>
<tr><td>69.</td><td>There is no way to substitute an empty headword.</td>	<td>Невозможно подставить пустой заголовок.</td></tr>
<tr><td>70.</td><td>Unknown colour name: "&hellip;".</td>	<td>Неизвестное имя цвета: "&hellip;".</td></tr>
<tr><td>71.</td><td>Unknown parameter "&hellip;" of tag "&hellip;".</td>	<td>Неверное имя параметра "&hellip;" для тега "&hellip;".</td></tr>
<tr><td>72.</td><td>Unknown pre-processor keyword: "&hellip;".</td>	<td>Неизвестная директива препроцессора: "&hellip;".</td></tr>
<tr><td>73.</td><td>Unknown tag name: "&hellip;".</td>	<td>Неизвестное имя тега: "&hellip;".</td></tr>
<tr><td>74.</td><td>Word too long.</td>	<td>Слишком длинное слово.</td></tr>
<tr><td>75.</td><td>Wrong pre-processor line format.</td>	<td>Неверный формат строки препроцессора.</td></tr>
<tr><td>76.</td><td>You cannot refer to another card in tag name.</td>	<td>Ссылка на карточку недопустима внутри имени тега.</td></tr>
<tr><td>77.</td><td>You cannot use linefeed character in tag name.</td>	<td>Переход на новую строку недопустим внутри имени тега.</td></tr>
</table>

<br>

<table>
<tr><th colspan=3>Сортировка по русскому описанию</th></tr>
<tr><td>1.</td><td>Preview должен находиться внутри тега [s] или [video].</td>	<td>Preview tags must be placed inside [s] or [video] tags.</td></tr>
<tr><td>2.</td><td>Величина абзацного отступа не должна превышать 9.</td>	<td>Margin value cannot be more than 9.</td></tr>
<tr><td>3.</td><td>Вложенная ссылка на карточку недопустима.</td>	<td>Nested references to other cards not allowed.</td></tr>
<tr><td>4.</td><td>Внутри мультимедиа тегов могут находиться только теги Preview.</td>	<td>Only preview tags may be placed inside multimedia tags.</td></tr>
<tr><td>5.</td><td>Директива препроцессора должна начинаться с новой строки.</td>	<td>Pre-processor command must be placed at the beginning of the line.</td></tr>
<tr><td>6.</td><td>Заголовок "&hellip;" уже обработан.</td>	<td>Headword "&hellip;" already processed.</td></tr>
<tr><td>7.</td><td>Заголовок целиком состоит из альтернативной части.</td>	<td>Only optional part in headword.</td></tr>
<tr><td>8.</td><td>Закрывающий тег "[/x]" при отсутствии открывающего.</td>	<td>Closing tag "[/x]" without an opening one.</td></tr>
<tr><td>9.</td><td>Идентификатор языка "&hellip;" не поддерживается.</td>	<td>Language identifier "&hellip;" is not supported.</td></tr>
<tr><td>10.</td><td>Идентификатор языка "&hellip;" не является числом.</td>	<td>Language identifier "&hellip;" is not a number.</td></tr>
<tr><td>11.</td><td>Имя словаря "&hellip;" содержит символы, не входящие в набор ASCII.</td>	<td>Dictionary name &hellip; contains non-ASCII symbols.</td></tr>
<tr><td>12.</td><td>Использование расширения имени для тега "[x]" запрещено.</td>	<td>Name extension for tag "[x]" is illegal.</td></tr>
<tr><td>13.</td><td>Использование символа начала имени тега "[" недопустимо внутри ссылки.</td>	<td>The symbol "[" is not allowed inside references.</td></tr>
<tr><td>14.</td><td>Использование тегов внутри URL запрещено.</td>	<td>No tags allowed in URL.</td></tr>
<tr><td>15.</td><td>Использование тегов внутри зоны мультимедиа запрещено.</td>	<td>No tags allowed in multimedia zone.</td></tr>
<tr><td>16.</td><td>Использование тегов внутри зоны транскрипции запрещено.</td>	<td>No tags allowed in transcription zone.</td></tr>
<tr><td>17.</td><td>Использование тегов внутри ссылки на карточку запрещено.</td>	<td>No tags allowed in references to cards.</td></tr>
<tr><td>18.</td><td>Кодовая страница "&hellip;" не поддерживается.</td>	<td>Code page "&hellip;" is not supported.</td></tr>
<tr><td>19.</td><td>Не задано значение параметра тега: "&hellip;".</td>	<td>Empty value of tag parameter: "&hellip;".</td></tr>
<tr><td>20.</td><td>Не указан исходный язык.</td>	<td>Index language not specified.</td></tr>
<tr><td>21.</td><td>Не указан параметр для директивы препроцессора: "&hellip;".</td>	<td>Empty parameter for pre-processor keyword: "&hellip;".</td></tr>
<tr><td>22.</td><td>Не указан язык перевода.</td>	<td>Content language not specified.</td></tr>
<tr><td>23.</td><td>Не указано имя параметра тега: "&hellip;".</td>	<td>Empty tag parameter name: "&hellip;".</td></tr>
<tr><td>24.</td><td>Не указано имя словаря.</td>	<td>Dictionary name not specified.</td></tr>
<tr><td>25.</td><td>Не указано имя тега.</td>	<td>Tag name is missing.</td></tr>
<tr><td>26.</td><td>Неверное имя параметра "&hellip;" для тега "&hellip;".</td>	<td>Unknown parameter "&hellip;" of tag "&hellip;".</td></tr>
<tr><td>27.</td><td>Неверное количество параметров для тега ref.</td>	<td>Invalid number of parameters for the ref tag.</td></tr>
<tr><td>28.</td><td>Неверный формат строки параметров тега: "&hellip;".</td>	<td>Invalid format of tag parameters string: "&hellip;".</td></tr>
<tr><td>29.</td><td>Неверный формат строки препроцессора.</td>	<td>Wrong pre-processor line format.</td></tr>
<tr><td>30.</td><td>Невозможно подставить пустой заголовок.</td>	<td>There is no way to substitute an empty headword.</td></tr>
<tr><td>31.</td><td>Недопустимое использование кавычек в параметре тега: "&hellip;".</td>	<td>Prohibited quotation marks in tag parameter: "&hellip;".</td></tr>
<tr><td>32.</td><td>Недопустимый символ в значении параметра тега: "&hellip;".</td>	<td>Prohibited symbol in tag parameter value: "&hellip;".</td></tr>
<tr><td>33.</td><td>Недопустимый символ в имени параметра тега: "&hellip;".</td>	<td>Prohibited symbol in tag parameter name: "&hellip;".</td></tr>
<tr><td>34.</td><td>Недопустимый символ в имени тега: "&hellip;".</td>	<td>Prohibited symbol in tag name: "&hellip;".</td></tr>
<tr><td>35.</td><td>Незакрытые кавычки в строке параметров тега: "&hellip;".</td>	<td>Closing quotation mark missing inside tag parameters string: "&hellip;".</td></tr>
<tr><td>36.</td><td>Неизвестная директива препроцессора: "&hellip;".</td>	<td>Unknown pre-processor keyword: "&hellip;".</td></tr>
<tr><td>37.</td><td>Неизвестное имя тега: "&hellip;".</td>	<td>Unknown tag name: "&hellip;".</td></tr>
<tr><td>38.</td><td>Неизвестное имя цвета: "&hellip;".</td>	<td>Unknown colour name: "&hellip;".</td></tr>
<tr><td>39.</td><td>Неправильное использование символа начала подкарточки "@".</td>	<td>Prohibited sub-entry symbol "@".</td></tr>
<tr><td>40.</td><td>Отсутствует закрывающий тег.</td>	<td>Closing tag is missing.</td></tr>
<tr><td>41.</td><td>Отсутствует закрывающий тег: "[/x]".</td>	<td>Closing tag missing: "[/x]".</td></tr>
<tr><td>42.</td><td>Отсутствует символ закрытия альтернативной части заголовка ")".</td>	<td>Closing symbol ")" of optional headword part missing.</td></tr>
<tr><td>43.</td><td>Отсутствует символ закрытия несортируемой части заголовка "}".</td>	<td>Closing symbol "}" of non-sorted headword part missing.</td></tr>
<tr><td>44.</td><td>Отсутствует символ конца имени тега "]".</td>	<td>Tag closing symbol "]" missing.</td></tr>
<tr><td>45.</td><td>Отсутствует символ начала имени тега "[".</td>	<td>Tag opening symbol "[" missing.</td></tr>
<tr><td>46.</td><td>Отсутствует символ открытия альтернативной части заголовка "(".</td>	<td>Opening symbol "(" of optional headword part missing.</td></tr>
<tr><td>47.</td><td>Отсутствует символ открытия несортируемой части заголовка "{".</td>	<td>Opening non-sorted headword part symbol "{" missing.</td></tr>
<tr><td>48.</td><td>Отсутствует тег открытия ссылки "<<".</td>	<td>Open reference tag "<<" missing.</td></tr>
<tr><td>49.</td><td>Отсутствуют закрывающие комментарий скобки.</td>	<td>No comment closing brackets.</td></tr>
<tr><td>50.</td><td>Отсутствуют открывающие комментарий скобки.</td>	<td>No comment opening brackets.</td></tr>
<tr><td>51.</td><td>Отсутствуют параметры тега: "[x]".</td>	<td>Tag parameters missing: "&hellip;".</td></tr>
<tr><td>52.</td><td>Параметр для директивы препроцессора "&hellip;" должен быть заключен в кавычки.</td>	<td>Parameter for pre-processor keyword "&hellip;" must be in quotes.</td></tr>
<tr><td>53.</td><td>Переход на новую строку недопустим внутри имени тега.</td>	<td>You cannot use linefeed character in tag name.</td></tr>
<tr><td>54.</td><td>Повторное использование символа начала имени тега "[" недопустимо.</td>	<td>Repeated symbol "[" is not allowed.</td></tr>
<tr><td>55.</td><td>Повторное открытие альтернативной части заголовка.</td>	<td>Redundant opening of optional headword part.</td></tr>
<tr><td>56.</td><td>Повторное открытие несортируемой части заголовка.</td>	<td>Redundant opening of non-sorted headword part.</td></tr>
<tr><td>57.</td><td>Повторный открывающий тег "[x]".</td>	<td>Redundant opening tag "[x]"</td></tr>
<tr><td>58.</td><td>Подкарточка не окончена.</td>	<td>Incomplete sub-entry.</td></tr>
<tr><td>59.</td><td>Пустая подкарточка.</td>	<td>Empty sub-card.</td></tr>
<tr><td>60.</td><td>Пустая статья.</td>	<td>Empty card.</td></tr>
<tr><td>61.</td><td>Пустая строка препроцессора.</td>	<td>Empty pre-processor line.</td></tr>
<tr><td>62.</td><td>Пустой заголовок карточки.</td>	<td>Empty entry headword.</td></tr>
<tr><td>63.</td><td>Пустой подзаголовок.</td>	<td>Empty sub-heading.</td></tr>
<tr><td>64.</td><td>Слишком длинное имя словаря: "&hellip;".</td>	<td>Dictionary name too long: &hellip; .</td></tr>
<tr><td>65.</td><td>Слишком длинное имя статьи &hellip;.</td>	<td>Entry name &hellip; is too long.</td></tr>
<tr><td>66.</td><td>Слишком длинное слово.</td>	<td>Word too long.</td></tr>
<tr><td>67.</td><td>Слишком длинный заголовок.</td>	<td>Headword too long.</td></tr>
<tr><td>68.</td><td>Ссылка на карточку недопустима внутри имени тега.</td>	<td>You cannot refer to another card in tag name.</td></tr>
<tr><td>69.</td><td>Тег "[!trs]" может находиться только внутри одной из зон индексации.</td>	<td>Tag "[!trs]" must be placed in indexed zones.</td></tr>
<tr><td>70.</td><td>Тег "[x]" может иметь только один параметр.</td>	<td>Tag "&hellip;" may have only one parameter.</td></tr>
<tr><td>71.</td><td>Тег "[x]" не должен иметь параметров.</td>	<td>Tag "&hellip;" must have no parameters.</td></tr>
<tr><td>72.</td><td>Тег "[x]" не может находиться внутри неиндексируемой зоны.</td>	<td>Tag "&hellip;" cannot be placed in non-indexed zone.</td></tr>
<tr><td>73.</td><td>Тег внутри тега Preview.</td>	<td>There is a tag inside preview tags.</td></tr>
<tr><td>74.</td><td>Файл "disk:\path\file.dsl" должен быть в ANSI кодировке.</td>	<td>File disk:\path\file.dsl must be ANSI encoded.</td></tr>
<tr><td>75.</td><td>Файл "disk:\path\file.dsl" должен быть в Unicode кодировке.</td>	<td>File disk:\path\file.dsl must be Unicode encoded.</td></tr>
<tr><td>76.</td><td>Файл "disk:\path\file.dsl" уже обработан.</td>	<td>File disk:\path\file.dsl already processed.</td></tr>
<tr><td>77.</td><td>Язык "&hellip;" не поддерживается.</td>	<td>Language "&hellip;" is not supported.</td></tr>
</table>

### Список известных предупреждений

На сегодняшний день выявлено и воспроизведено 10 предупреждений.  

<table>
<tr><th colspan=3>Сортировка по английскому описанию</th></tr>
<tr><td>1.</td><td>Contents language redefinition. New language is ignored. Old language "&hellip;" is used.</td><td>Повторное определение языка перевода. Новый язык игнорируется.<br>Будет использован старый язык "&hellip;".</td></tr>
<tr><td>2.</td><td>Dictionary name redefinition. New name is ignored. Old name "&hellip;" is used.</td><td>Повторное определение имени словаря. Новое имя игнорируется.<br>Будет использовано старое имя "&hellip;".</td></tr>
<tr><td>3.</td><td>Empty non-sorted headword part.</td><td>Пустая несортируемая часть заголовка.</td></tr>
<tr><td>4.</td><td>Headword "&hellip;" already processed: "disk:\path\file.dsl", line 1. This entry is ignored.</td><td>Заголовок "&hellip;" уже обработан: "disk:\path\file.dsl", строка 1.<br>Данная карточка будет игнорирована.</td></tr>
<tr><td>5.</td><td>Index language redefinition. New language is ignored. Old language "&hellip;" is used.</td><td>Повторное определение исходного языка. Новый язык игнорируется.<br>Будет использован старый язык "&hellip;".</td></tr>
<tr><td>6.</td><td>Source code page redefinition. New code page is ignored. Old code page "&hellip;" is used.</td><td>Повторное определение кодовой страницы исходных файлов. Новая кодовая страница игнорируется.<br>Будет использована старая кодовая страница "&hellip;".</td></tr>
<tr><td>7.</td><td>Suspended reference "&hellip;".</td><td>Подвешенная ссылка "&hellip;".</td></tr>
<tr><td>8.</td><td>Symbol "\" before line feed has no effect and is ignored.</td><td>Символ "\" в конце строки не имеет силы и игнорируется.</td></tr>
<tr><td>9.</td><td>The headword contains characters not supported by the current language.</td><td>В заголовке присутствуют символы, не поддерживаемые в данном языке.</td></tr>
<tr><td>10.</td><td>The image you selected for the dictionary icon has invalid dimensions.<br>Allowed dimensions: 14 x 21 pixels.</td><td>Изображение для значка словаря имеет неправильные размеры.<br>Правильные размеры изображения: 14 х 21 пикселов.</td></tr>
</table>

<br>

<table>
<tr><th colspan=3>Сортировка по русскому описанию</th></tr>
<tr><td>1.</td><td>В заголовке присутствуют символы, не поддерживаемые в данном языке.</td><td>The headword contains characters not supported by the current language.</td></tr>
<tr><td>2.</td><td>Заголовок "&hellip;" уже обработан: "disk:\path\file.dsl", строка 1.<br>Данная карточка будет игнорирована.</td><td>Headword "&hellip;" already processed: "disk:\path\file.dsl", line 1. This entry is ignored.</td></tr>
<tr><td>3.</td><td>Изображение для значка словаря имеет неправильные размеры.<br>Правильные размеры изображения: 14 х 21 пикселов.</td><td>The image you selected for the dictionary icon has invalid dimensions.<br>Allowed dimensions: 14 x 21 pixels.</td></tr>
<tr><td>4.</td><td>Повторное определение имени словаря. Новое имя игнорируется.<br>Будет использовано старое имя "&hellip;".</td><td>Dictionary name redefinition. New name is ignored. Old name "&hellip;" is used.</td></tr>
<tr><td>5.</td><td>Повторное определение исходного языка. Новый язык игнорируется.<br>Будет использован старый язык "&hellip;".</td><td>Index language redefinition. New language is ignored. Old language "&hellip;" is used.</td></tr>
<tr><td>6.</td><td>Повторное определение кодовой страницы исходных файлов. Новая кодовая страница игнорируется.<br>Будет использована старая кодовая страница "&hellip;".</td><td>Source code page redefinition. New code page is ignored. Old code page "&hellip;" is used.</td></tr>
<tr><td>7.</td><td>Повторное определение языка перевода. Новый язык игнорируется.<br>Будет использован старый язык "&hellip;".</td><td>Contents language redefinition. New language is ignored. Old language "&hellip;" is used.</td></tr>
<tr><td>8.</td><td>Подвешенная ссылка "&hellip;".</td><td>Suspended reference "&hellip;".</td></tr>
<tr><td>9.</td><td>Пустая несортируемая часть заголовка.</td><td>Empty non-sorted headword part.</td></tr>
<tr><td>10.</td><td>Символ "\" в конце строки не имеет силы и игнорируется.</td><td>Symbol "\" before line feed has no effect and is ignored.</td></tr>
</table>

---

<sub><a name="fnt1"></a><a href="#fntref1">[1]</a>: _См. раздел документации Приложение → Диалоговое окно DSL Compiler. Цитата: «При компиляции словаря, в котором были проставлены тэги `[trn]` и `[/trn]` данную опцию отмечать не следует. В противном случае словарь компилироваться не будет»._</sub>  
