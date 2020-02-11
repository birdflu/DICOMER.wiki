[TOC]

### Введение

Думаю, что это будет некий документ со ссылками, который можно будет прочесть, вникнуть в задачу и поставить её более конкретно, скорее всего в процессе детализации автоматом родится и схема хранения DICOM изображений. 

### Перевод терминов

> studies - исследования
>
> series - серии в исследовании
>
> instances - экземпляры в серии
>
> rendered study/series... - визуализированное представление исследования, серии...
>
> built-in data - встроенные данные
>
> set of representations - множество представлений (данных исследования)
>
> payload - тело запроса, содержимое (полезное содержимое, смысловой контент запроса, например само изображение). Сообщения запроса и ответа могут иметь тела сообщений. Тело (если таковое имеется) HTTP-сообщения используется для передачи полезных данных (payload) сообщения. Тело сообщения идентично payload , если не было применено кодирование содержимого, как описано в [RFC7230](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/chapter_2.html#biblio_RFC_7230) [Section 3.3.1](http://tools.ietf.org/html/rfc7230#section-3.3.1).  Эта часть стандарта использует термин "payload" для обозначения тела сообщения до того, как к нему было применено какое-либо кодирование содержимого.

### Краткие обозначения

([Библиотека понятий DICOM](https://www.dicomlibrary.com/dicom/sop/))

> Information Object Definition (IOD) - определение информационного объекта). Примеры объектов это КТ снимки, МРТ снимки, а также листы ожидания, распечатки запросов, и т.п.
>
> DICOM Service Elements (DIMSE). Примеры сервисных элементов: Store, Get, Find, Move, и т.д.,
>
> DIMSE Service Group -  группы служб (сервисов)
>
> SOP - Service-Object Pair (SOP) . Класс, который определяется через объединение IOD и DIMSE. Определение класса SOP содержит правила и семантику, которые могут ограничить использование сервисов в DIMSE Service Group или атрибутов IOD.  Примеры: SOP UID = "1.2.840.10008.5.1.4.1.1.2", SOP name = "CT Image Storage".

### PACS-сервер

#### PACS-система

**PACS **[wiki](https://ru.wikipedia.org/wiki/PACS) ([англ.](https://ru.wikipedia.org/wiki/Английский_язык) ***P**icture **A**rchiving and **C**ommunication **S**ystem*) — системы передачи и [архивации](https://ru.wikipedia.org/wiki/Архив) [DICOM](https://ru.wikipedia.org/wiki/DICOM) изображений, предполагают создание специальных удалённых архивов на [DICOM Server](https://ru.wikipedia.org/wiki/PACS#DICOM_Server)-ах, где весьма объемный архив может длительное время существовать в  «горячем» виде и быть быстро доступным для поиска и просмотра  интересующей информации по [DICOM](https://ru.wikipedia.org/wiki/DICOM) сети.

Архитектура PACS представляет медицинскую информационную систему, построенную по технологии DICOM [Клиент-сервер](https://ru.wikipedia.org/wiki/Клиент-сервер) ([Client/Server](https://en.wikipedia.org/wiki/Client-server)), базирующуюся на стандарте [DICOM](https://ru.wikipedia.org/wiki/DICOM) и состоящую из взаимосвязанных компонентов:

- медицинского DICOM оборудования **DICOM Client** — *Service Class User (**SCU**)*,
- одного (обязательно) или нескольких **DICOM Server**-ов — *Service Class Provider (**SCP**)*,
- одной или несколько **Рабочих Диагностических DICOM Станций** — *Service Class User (**SCU**)*,
- одного или нескольких **DICOM Print**-еров (не обязательно) — *Print Management Service Class*

которые в совокупности составляют основу *Радиологической Информационной Системы* **[RIS](https://en.wikipedia.org/wiki/Radiology_Information_System)** (**R**adiology **I**nformation **S**ystem), являющуюся частью  *Клинической Информационной Системы* **[HIS](https://en.wikipedia.org/wiki/Hospital_information_system)** (**H**ospital **I**nformation **S**ystem).

#### Задачи PACS-системы

В любом диагностическом центре есть диагностическое оборудование: МРТ-,  КТ-томографы, УЗИ-станции или ЭКГ-аппараты (любое из этих устройств в  терминах протокола DICOM называется Modality) и ПО для диагностики. Получив изображения на томографе, необходимо отправить их на станцию  диагностики. Очевидно, что для этого необходимо некое интегрирующее  звено, которое собирает изображения с томографов, УЗИ-станций,  ЭКГ-аппаратов, умеет производить по ним поиск и передавать изображения  по сети. Таким звеном и являются PACS-сервера (взято c [habr](https://habr.com/ru/post/193134/)):

![img](https://habrastorage.org/storage3/d5e/06f/470/d5e06f47032144c9530aa97848bff4da.jpg)



Для взаимодействия разнокачественного медицинского  оборудования необходим единый протокол. И как раз таким протоколом  выступает [DICOM](http://medical.nema.org/) (*Digital Imaging and Communications in Medicine*), который за последние 20 лет был серьёзно усовершенствован, что  позволило легко интегрировать медицинское оборудование в общую  информационную систему. Практически все производители медицинского  оборудования следуют этому протоколу. 

#### PACS-сервер (DICOM-сервер)

**DICOM Server** — *DICOM Сервер* представляет собой программно-аппаратный комплекс.

*DICOM Сервер* обеспечивает сохранение информации о  пациенте, его исследованиях, DICOM сериях и изображениях, находящихся в  этих DICOM сериях (файлах).

Сервер обрабатывает запросы от *DICOM Клиент*-ов, поступивших по [DICOM Протокол](https://ru.wikipedia.org/wiki/DICOM#DICOM_Network_Protocol)-у, и отправляет результаты обработки запросившему их *DICOM Клиент*-у по тому же протоколу.

Работа *DICOM Сервер*-а начинается с разбора DICOM команд и  DICOM файлов на компоненты, значимые описания компонентов которых  сохраняются в Базе Данных.

По запросу *DICOM Клиент*-а *DICOM Сервер* пересылает ему DICOM файлы, используя для этого *DICOM Протокол*.

далее под PACS-сервером я буду понимать именно  DICOM Сервер.

Любое взаимодействие рабочих станций с PACS-системой является  клиент-серверным, поэтому все операции также реализованы в двух вариантах — клиентском и серверном. Однако для облачного хранения (которое мы подразумеваем) помимо клиент-серверного протокола предлагается [DICOMweb™](#DICOMweb) - DICOM стандарт для web-based медицинских изображений, что по сути нам и надо. 

#### Основные команды, которые должен поддерживать PACS-сервер

**C-ECHO** – команда, позволяющая узнать доступность клиента в сети, т.е. проверяет наличие DICOM-соединения между двумя DICOM-устройствами.

**C-FIND** — команда, позволяющая производить поиск DICOM-элементов или DICOM-файлов пациентов на разных уровнях. То есть фактически существует четыре вида команды  С-FIND: C-FIND на уровне PATIENT, на уровне STUDY, на уровне SERIES и на уровне IMAGE. 

**С-GET**– команда, позволяющая скачивать считывает DICOM-элементы пациентов с выбранного DICOM-устройства. Умеет загружать изображения без установления  нового соединения и, следовательно, без необходимости поднимать сервер  на клиентской стороне

**С-STORE** — команда, позволяющая сохранять DICOM-элементы или DICOM-файлы на выбранном DICOM-устройстве (PACS-сервере) в формате DCM. 

**С-MOVE** — команда, позволяющая скопировать (перенести) DICOM-элементы или DICOM-файлы пациентов с одного DICOM-устройства на другое. Команда передаётся вызывающей  станцией (source) на PACS и в ней указывается, на какую станцию  (destination) необходимо загрузить изображения. В частном случае, если  source=destination, то происходит просто скачивание файлов. 

Команда C-MOVE является более универсальной по сравнению с командой  С-GET, позволяющей только скачивать изображения. С-MOVE умеет скачивать  изображения не только на свою станцию, но и на любую другую. В команде  указывается AETitle станции, на которую требуется загрузить изображения. AETitle – это имя клиента, обычно большими буквами (например,  CLIENT_SCU). Оно устанавливается при запуске dicom-listener'а (сервера).

![img](https://habrastorage.org/storage3/987/198/0e4/9871980e47c0b42776b3dbe639c3cc87.jpg)


То есть клиент, инициализирующий команду С-MOVE на PACS-сервер, должен у себя запустить мини-PACS, позволяющий принимать только команду С-STORE. А PACS-сервер в свою очередь должен при команде С-MOVE установить новое соединение с клиентом, поднять изображения из хранилища и выполнить для каждого из низ клиентскую версию команды С-STORE обратно на клиент.  Кстати, только команда С-MOVE позволяет передавать как сжатые  изображения (JPEG), так и несжатые за счёт установления нового  соединения.

Существуют ещё операции с префиксом **'N-'(N-CREATE,  N-SET, N-GET** и др.), которые выполняются в рамках какой-то более общей  операции (выставляют статусы, информируют о начале исследования и др.), а также операция **SET**, которая устанавливает DICOM-элементы на выбранном DICOM-устройстве.

#### Обзор PACs-серверов (в процессе написания)

Основной упор на opensource решения. 



|                                                              |                                                              |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| [Orthanc](http://www.orthanc-server.com/)                    | Orthanc aims at providing a simple, yet powerful standalone DICOM server. Orthanc can turn any computer running Windows or Linux into a DICOM store (in other words, a mini-PACS system). Its architecture is lightweight, meaning that no complex database administration is required, nor the installation of third-party dependencies. Похоже в России через https://qnap.ru/solutions/medicine можно купить его прямо на железке с вендорской поддержкой |
| [DCMTK - DICOM Toolkit](http://www.dcmtk.org/)               | DCMTK is a collection of libraries and applications implementing large  parts the DICOM standard. It includes software for examining,  constructing and converting DICOM image files, handling offline media,  sending and receiving images over a network connection, as well as  demonstrative image storage and worklist servers. DCMTK is is written in a mixture of ANSI C and C++. |
| [ClearCanvas](http://www.clearcanvas.ca/)                    | ClearCanvas Workstation is our friendly, integrated RIS Client and DICOM PACS viewer. Because it is built on top of our highly extensible  application framework, we expect that it will be appropriate not just  for radiologists and clinicians, but also researchers who want to build  new, cutting edge tools that can be easily "tried out" in a clinical  environment. Like our other creations, ClearCanvas Worksation is free  and open source. |
| [DICoogle](http://www.dicoogle.com/)                         | Dicoogle PACS is a distributed medical image system          |
| [MRIdb](https://www.imperial.ac.uk/bioinformatics-data-science-group/resources/software/mridb/) | MRIdb is an end-to-end data management system for MRI, combining the  DCM4CHEE DICOM server with a bespoke front-end packaged into an easily  deployable virtual machine. It interfaces directly with MRI scanners and handles image storage, retrieval and export. It provides role-based  access control, patient-study assignment, and extensive auditing. MRIdb  is the result of an ongoing collaboration between the BSS and the  Imaging Sciences Department of Imperial College. |
| [Dcm4che](http://www.dcm4che.org/) и [DCM4CHEE-2.x](https://dcm4che.atlassian.net/wiki/spaces/ee2/pages/2556058/System+Overview) | dcm4che is a collection of open source applications and utilities for the  healthcare enterprise. These applications have been developed in the  Java programming language for performance and portability, supporting  deployment on JDK 1.4 and up. |
| [*Инобитек* **DICOM**-Сервер](https://inobitec.com/downloads/dicomserver/) | Программный DICOM-Сервер (PACS) предназначен для архивирования, передачи и оперативного доступа к изображениям (исследованиям), полученным с  различного DICOM-оборудования, установленного в учреждении. |
| [1C](https://solutions.1c.ru/catalog/clinic/dicom)           | Прикладные решения «1С:Медицина. Поликлиника» и «1С:Медицина. Больница»  поддерживают возможность информационного взаимодействия с одним или несколькими PACS и с неограниченным числом медицинских приборов. Предусмотрен вариант  функционирования без PACS. |

#### Обзор архитектур PACs-серверов  (в процессе написания)

##### Обзор архитектуры [DCM4CHEE-2.x](https://dcm4che.atlassian.net/wiki/spaces/ee2/pages/2556058/System+Overview)

Разработан на Java и использует дополнительно подключаемые библиотеки C/C++ для сжатия данных.

Может быть развёрнут на Windows, различных Linux, OSX, Sun Solaris, IBM AIX.

Файлы хранит в файловой системе и использует РСУБД для хранения информации из заголовков DICOM, индексной информации для определения местоположения объектов в файловой системе и других соответствующих системных и клинических данных. Для развертывания с системой поддерживаются PostgreSQL, MySQL, Oracle, SQL Server, DB2, Firebird, HSQL.

Архитектура системы:

![dcm4chee](img/dcm4chee.jpg)

##### Обзор архитектуры Инобитек DICOM-Сервер (в процессе написания)

Файлы хранит в файловой системе и использует РСУБД для хранения информации из заголовков DICOM: PostgreSQL, MySQL, Oracle.

...







### DICOMweb

DICOMweb™ - это стандарт DICOM для веб-медицинской визуализации. Стандарт представляет собой набор RESTful сервисов, позволяющий веб-разработчикам работать с DICOM-изображениями с помощью согласованных со стандартом наборов инструментов.

#### Общие аспекты веб-сервисов DICOM

Детали и требования, общие для всех веб-служб, определены в [Chapter 8](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/chapter_8.html) стандарта.

Каждая транзакция это пара запрос/ответ. 

![img](img/PS3.18_8.1-1.svg)

Существует два основных типа веб-сервисов DICOM: URI и RESTful. Это различие основано на типе протокола веб-службы, используемого для указания ресурсов и транзакций.

URI Web Service извлекает представления своих ресурсов, которые являются составными экземплярами SOP (Instance). URI Web Service определяет две транзакции, которые извлекают экземпляры в разных media types.	Функциональные возможности транзакций веб-службы URI аналогичны, но более ограничены, чем транзакции Studies Web Service из RESTful Web Service.

RESTful Web Service определяет набор ресурсов и транзакции, которые могут быть применены к этим ресурсам
Основные службы RESTful Web это:

|                                  |                                                              |
| -------------------------------- | ------------------------------------------------------------ |
| Studies Web Service              | позволяет приложению управлять исследованиями, хранящимися на исходном сервере. |
| Worklist Web Service             | позволяет приложению управлять рабочим списком, содержащим рабочие элементы, хранящиеся на исходном сервере. |
| Non-Patient Instance Web Service | позволяет приложению управлять экземплярами, не относящимися к данным пациента, например цветовыми палитрами, хранящимися на исходном сервере. |

##### Синтаксис запроса

Запрос имеет следующий синтаксис:

```
method SP target-uri SP version CRLF
*(header-field CRLF)
CRLF
[payload]
```

Где 

|                                                              |                                                              |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| method = "CONNECT" / "DELETE" / "GET" / "HEAD" / "OPTIONS" / "POST" / "PUT" | Каждая транзакция определяет метод, который она использует.  |
| `SP= %x20`                                                   | The US-ASCII Space character                                 |
| `target-uri = "/" {/resource} {?parameters*}`                | Каждая транзакция определяет шаблон URI, см. [Section 8.1.1.2](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/chapter_8.html#sect_8.1.1.2). |
| `version = ("HTTP" / "HTTPS") "/" ("1.1" / "2")`             | Версия HTTP протокола: "HTTP/1.1", "HTTP/2", "HTTPS/1.1", или "HTTPS/2". |
| `CRLF = %x0D.0A`                                             | Код US-ASCII возврата каретки (%x0D) и перевода строки (%x0A). |
| `*(header-field CRLF)`                                       | Ноль или более полей заголовка, за каждым из которых следует разделитель CRLF. |
| `[payload] = *OCTET / multipart-payload`                     | Необязательный payload содержащий ноль или несколько 8-битных октетов. |

##### Синтаксис ответа

Ответ имеет следующий синтаксис

```
versionSP status-codeSP reason-phrase CRLF
*(header-field CRLF)
CRLF
[payload]
```

где

|                                        |                                                              |
| -------------------------------------- | ------------------------------------------------------------ |
| `status-code = 3DIGIT`                 | Трехзначный код, определяющий статус ответа.                 |
| `reason-phrase = *(HTAB / SP / VCHAR)` | Человеко-читаемый комментарий, соответствующая статусу. Реализация комментария может определять свои собственные фразы. см. [[RFC7230\]](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/chapter_2.html#biblio_RFC_7230) |

Подробности здесь: [Общие аспекты DICOM WS](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/chapter_8.html)

#### Информационная модель DICOM

DICOM-файл — объектно-ориентированный файл с теговой организацией,  информационная модель стандарта DICOM для DICOM-файла  четырёхступенчатая (см. [инфомодель](#приложение 2. информационная модель dicom)):

пациент (*patient*) →

   исследование (*study*) → 

​      серия (*series*) →

​         изображение (кадр или серия кадров, *image*).

Файловый уровень стандарта DICOM 3.0 редакции 2008 года описывает:

- атрибуты и демографические данные пациента;
- модель и фирму производителя аппарата, на котором проводилось обследование;
- атрибуты медицинского учреждения, где было проведено обследование;
- атрибуты персонала, проводившего обследование пациента;
- вид обследования и время его проведения;
- условия и параметры проведения исследования пациента;
- параметры изображения или серии изображений, записанных в DICOM-файле;
- уникальные ключи идентификации *Unique Identifier* (*UID*) групп данных, описанных в DICOM-файле.
- изображение, серию или набор серий, полученных при обследовании пациента.
- представление, в первую очередь, PDF-документов в DICOM-файле.
- представление DICOM-записи на оптические носители, включая DVD-формат.
- DICOM-протокол для передачи и приёма по TCP/IP.

#### Search (QIDO-RS)

Стандарт на поиск DICOM объектов [DICOM PS3.18 10.6](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/sect_10.6.html)

![img](img/QIDORS.png)

Запрос на основе идентификатора для объектов DICOM (QIDO) позволяет искать исследования, серии и экземпляры по идентификатору пациента (patient ID) и получать их уникальные идентификаторы для дальнейшего использования (т. е. для получения их визуализированных представлений).

##### Синтаксис Search-запроса

Пример синтаксиса Search-запроса:

```
GET SP "/" {/resource} {?search*} SP version CRLF
Accept: 1#search-media-type CRLF
*(header-field CRLF)
CRLF
```

 Где

```
search-media-type =multipart/related; type="application/dicom+xml"/ dicom-json
```

##### Типы Search-запросов:

| Verb | Path                                            | Description                     |
| ---- | ----------------------------------------------- | ------------------------------- |
| GET  | {s}/studies?…                                   | Запрос для исследований         |
| GET  | {s}/studies/{study}/series?…                    | Запрос для серий в исследовании |
| GET  | {s}/studies/{study}/series/{series}/instances?… | Запрос для экземпляров в сериях |

##### Возможные вариации запроса

| Resource                  | URI Template                                         | Native | Proxy | Query Type   |
| ------------------------- | ---------------------------------------------------- | ------ | ----- | ------------ |
| All Studies               | /studies{?search*}                                   | M      | M     | hierarchical |
| Study's Series            | /studies/{study}/series{?search*}                    | M      | M     | hierarchical |
| Study's Instances         | /studies/{study}/instances{?search*}                 | M      | O     | relational   |
| All Series                | /series{?parameter*}                                 | M      | O     | relational   |
| Study's Series' Instances | /studies/{study}/series/{series}/instances{?search*} | M      | M     | hierarchical |
| All Instances             | /instances{?search*}                                 | M      | O     | relational   |

где M (Mandatory) - обязательный, O (Optional) - необязательный

подробнее здесь: http://dicom.nema.org/medical/dicom/current/output/chtml/part18/sect_10.6.html

запрос может быть иерархический, когда идём начиная с верхнего уровня в информационной модели запроса/извлечения и продолжая до тех пор, пока не будет достигнут уровень, указанный в запросе C-FIND, ниже по ссылке описывается как надо делать этот иерархический спуск

либо

запрос может быть реляционный, когда можно использовать любую комбинацию ключей на любом уровне иерархии. Уникальный ключевой атрибут, связанный с уровнем запроса / извлечения, должен содержаться в запросе C-FIND и может указывать совпадение одного значения, универсальное совпадение значений или список совпадений UID. Это, видимо, что-то вроде сквозного фильтра, который матчит по полям, игнорируя иерархию.

Что такое C-FIND?

Как я понял, в стандарте есть понятие прикладного уровня обращения к БД снимков. И семантически описание извлечение данных происходит не в терминах SQL, например, а в виде базовых информационных запросов к экземплярам составных объектов с использованием небольшого набора общих ключевых атрибутов. Таких семантических операций по-сути три:   C-FIND,    C-MOVE,    C-GET. Первая находит ищет по параметрам и по сути возвращает системные идентификаторы, соответствующие данным. Причем их природа (этих кусков данных) может быть различна.  Трудно привести пока пример, но видимо это что-то из серии найти снимки и недавнего МРТ головы этого пациента и плюс УЗИ шеи двухлетней давности. Дальше эти идентификаторы передаются на шаг MOVE, который бегает по различным сервисам(?) и эти куски собирает и потом, если куски собраны успешно, то можно, оценив результат C-MOVE , уже запросить итоговую выборку с помощью C-GET.

подробности здесь http://dicom.nema.org/medical/dicom/current/output/chtml/part04/chapter_C.html.

```
/studies?PatientID=11235813
/studies?PatientID=11235813&StudyDate=20130509
/studies?00100010=SMITH*&00101002.00100020=11235813&limit=25
/studies?00100010=SMITH*&OtherPatientIDsSequence.00100020=11235813
/studies?PatientID=11235813&includefield=00081048,00081049,00081060
/studies?PatientID=11235813&includefield=00081048&includefield=00081049&includefield=00081060
/studies?PatientID=11235813&StudyDate=20130509-20130510
/studies?StudyInstanceUID=1.2.392.200036.9116.2.2.2.2162893313.1029997326.94587,1.2.392.200036.9116.2.2.2.2162893313.1029997326.94583
/studies?00230010=AcmeCompany&includefield=00231002&includefield=00231003
/studies?00230010=AcmeCompany&00231001=001239&includefield=00231002&includefield=00231003
```

Значения в скобочках - это теги из словаря - классификатора, в частности по ним и происходит поиск.   Они собраны в словаре в некоторую понятную иерархию: http://dicom.nema.org/medical/dicom/current/output/chtml/part18/sect_10.6.html#table_10.6.1-5

| IE Level | Attribute Name      | Tag         |
| -------- | ------------------- | ----------- |
| Study    | Study Date          | (0008,0020) |
|          | Study Time          | (0008,0030) |
|          | Accession Number    | (0008,0050) |
|          | ...                 |             |
| Series   | Modality            | (0008,0060) |
|          | Series Instance UID | (0020,000E) |
|          | ...                 |             |
|          | Study Instance UID  | (0020,000D) |
| Instance | Instance Number     | (0020,0013) |

#### Retrieve (WADO-RS)

Стандарт на извлечение DICOM объектов [DICOM PS3.18 10.4](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/sect_10.4.html)

Стандарт на извлечение отдельных DICOM экземпляров [DICOM PS3.18 9](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/chapter_9.html)



![WADORS](img/WADORS.png)

##### Извлечение DICOM объектов

Позволяет получать конкретные исследования, серии и экземпляры по ссылкам. Этот запрос может возвращать экземпляры DICOM как в бинарном виде, так и в виде, более удобном для отображения.

##### Синтаксис Retrive-запроса
```
GET SP "/" {/resource} {?parameter*} SP versionCRLF
Accept: 1#media-type CRLF
*(header-fieldCRLF)
CRLF
```

Где parameter - один из параметров, перечисленных ниже в таблице

| Key        | Resource Category | Usage      | Section       |                                                              |
| ---------- | ----------------- | ---------- | ------------- | ------------------------------------------------------------ |
|            |                   | User Agent | Origin Server |                                                              |
| accept     | All               | O          | M             | [Section 8.3.3.1](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/sect_8.3.3.html#sect_8.3.3.1) |
| charset    | Text              | O          | M             | [Section 8.3.3.2](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/sect_8.3.3.2.html) |
| annotation | Rendered          | O          | M             | [Section 8.3.5.1.1](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/sect_8.3.5.html#sect_8.3.5.1.1) |
| quality    | Rendered          | O          | M             | [Section 8.3.5.1.2](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/sect_8.3.5.html#sect_8.3.5.1.2) |
| viewport   | Rendered          | O          | M             | [Section 8.3.5.1.3](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/sect_8.3.5.html#sect_8.3.5.1.3) |
|            | Thumbnail         | O          | O             |                                                              |
| window     | Rendered          | O          | M             | [Section 8.3.5.1.4](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/sect_8.3.5.html#sect_8.3.5.1.4) |
| iccprofile | Rendered          | O          | O             | [Section 8.3.5.1.5](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/sect_8.3.5.html#sect_8.3.5.1.5) |

например параметр **accept** имеет следующий синтаксис:

```
accept      = accept-name "=" 1#(media-type [weight])
accept-name = %s"accept"
```

##### Типы Retrive-запросов


| Verb | Path                                                         | Description                                            |
| ---- | ------------------------------------------------------------ | ------------------------------------------------------ |
| GET  | {s}/studies/{study}                                          | Получить все исследование целиком                      |
| GET  | {s}/studies/{study}/rendered                                 | Получить визуализированное  представление исследования |
| GET  | {s}/studies/{study}/series/{series}                          | Извлечение всей серии целиком                          |
| GET  | {s}/studies/{study}/series/{series}/rendered                 | Получить визуализированное  представление серии        |
| GET  | {s}/studies/{study}/series/{series}/metadata                 | Получить метаданные серии                              |
| GET  | {s}/studies/{study}/series/{series}/instances/{instance}     | Получить экземпляр                                     |
| GET  | {s}/studies/{study}/series/{series}/instances/{instance}/rendered | Получить визуализированное  представление экземпляра   |
| GET  | {s}/studies/{study}/series/{series}/instances/{instance}/metadata | Получить метаданные экземпляра                         |
| GET  | {s}/studies/{study}/series/{series}/instances/{instance}/frames/{frames} | Получить фреймы экземпляра                             |
| GET  | {s}/{bulkdataURIReference}                                   | Массовое/пакетное извлечение данных                    |

Для понимания сложности синтаксиса и семантики работы с DICOM данными, немного пробегусь по синтаксису вглубь.

Синтаксис этих параметров определён в соответствии с тем., как они определяются в стандарте для URI (см [RFC3986](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/chapter_2.html#biblio_RFC_3986) [Section 3.4](http://tools.ietf.org/html/rfc3986#section-3.4)), 

Параметры запроса имеют следующий синтаксис:

```
query-parameters = "?" parameter [*("&" parameter) ]
```

Каждый параметр после первого отделяется от следующего символом"&". Каждый параметр имеет следующий синтаксис:

```
parameter = qp-name 
          / qp-name "=" 1#qp-value
          / qp-name "=" 1#attribute
          / attribute 
          / attribute "=" 1#qp-value
```

Возьмем первый элемент  qp-name. Элемент чувствителен к регистру и начинается с буквенного или подчеркивающего символа, за которым следует ноль или более буквенно-цифровых или подчеркивающих символов"_":

```
qp-name = %s 1*(ALPHA / "_") *(ALPHA / DIGIT / "_")
```

qp-name может сопровождаться разделенным запятыми списком из одного или более qp-values, или из одного или нескольких attribute. К каждому из этих элементов тоже предъявляются свои требования по синтаксису и семантике.

qp-value чувствительно к регистру, оно состоит из qp-символов, где qp-char-это набор разрешенных символов из  [RFC3986](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/chapter_2.html#biblio_RFC_3986), за вычетом символов равенства ( " = "), амперсанда ( " & " ) и запятой (","), например:

```
qp-value   = %s DQ 1*qp-char DQ
```

где qp-char - это одно из значений unreserved / pct-encoded / qp-special, а, например, 

```
qp-special = "!" / "$" / "'" / "(" / ")" / "*" / "+" / ";" /":" / "@" / "/" / "?"
```

Каждый attribute является либо простым атрибутом, либо атрибутом-последовательностью:

```
attribute = simple-attribute / sequence-attribute
```

A simple-attribute is a single Data Element Tag or Keyword 

simple-attribute это простые элементы keyword или tag, которые не помечены как последовательность значением SQ: например,в [примере данных](#приложение 1. пример данных) 

`(0008, 1050) Performing Physician's Name         PN: 'Ivanova E.N.'`

tag = "(0008, 1050)", keyword = "Performing Physician's Name", пометка "PN"

все возможные элементы перечислены в классификаторе [Реестр DICOM Data Elements”](http://dicom.nema.org/medical/dicom/current/output/chtml/part06/chapter_6.html#table_6-1)) 

Синтаксис  simple-attribute:

```
simple-attribute = keyword / tag
keyword          = %s DQ 1*ALPHA *(ALPHA / DIGIT) DQ
tag              = 8HEXDIG
```

sequence-attribute - это два или более атрибута, разделенных символом точки ("."), все, кроме последнего атрибута, должны иметь метку SQ, а последний атрибут не должен иметь метку SQ.

Примеры валидных параметров:

```
0020000D
StudyInstanceUID
00101002.00100020
OtherPatientIDsSequence.PatientID
00101002.00100024.00400032
OtherPatientIDsSequence.IssuerOfPatientIDQualifiersSequence.UniversalEntityID
```



Итак, выше был разобрана часть синтаксиса {?parameter*} из [примера синтаксиса Retrive-запроса](#cинтаксис retrive-запроса)  

[Сводка по синтаксису элементов](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/sect_8.3.html#table_8.3.1-1)

###### Параметры визуализации Retrive-запроса

| **Key**    | **Value**               | **Description**                                              |
| ---------- | ----------------------- | ------------------------------------------------------------ |
| annotation | “patient” / “technique” | Добавить встроенные демографические данные / детали процедуры |
| quality    | {n}                     | Качество изображения (коэффициент потерь)                    |
| viewport   | vw,vh / sx,sy,sw,sh     | Ширина и высота, или обрезка изображения                     |
| window     | centre,width,shape      | Центр диапазона градации серого цвета на изображении         |

###### Допустимые форматы

Single Frame Image : image/jpeg, image/gif, image/png, image/jp2.

Multi-frame Image: image/gif

Video: video/mpeg, video/mp4, video/H265

Text: text/html, text/plain, text/xml, text/rtf, application/pdf

##### Извлечение отдельных DICOM экземпляров

Служба  WADO-URI позволяет приложению извлекать экземпляры с помощью HTTP,  для этого сервер и приложение должны поддерживать параметры запроса, указанные в таблицах ниже.

###### Обязательные параметры запроса экземпляра

| Name        | Values | Usage      | Section       |                                                              |
| ----------- | ------ | ---------- | ------------- | ------------------------------------------------------------ |
|             |        | User Agent | Origin Server |                                                              |
| requestType | "WADO" | M          | M             | requestType = %s"requestType=" token token       = "WADO"                                                                                   [Section 9.1.2.1.1](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/chapter_9.html#sect_9.1.2.1.1) |
| studyUID    | uid    | M          | M             | study = %s"studyUID=" uid                                                                                           [Section 9.1.2.1.3](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/chapter_9.html#sect_9.1.2.1.3) |
| seriesUID   | uid    | M          | M             | series = %s"seriesUID=" uid                                                                       [Section 9.1.2.1.3](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/chapter_9.html#sect_9.1.2.1.3) |
| objectUID   | uid    | M          | M             | instance = %s"objectUID=" uid                                                                           [Section 9.1.2.1.4](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/chapter_9.html#sect_9.1.2.1.4) |

###### Необязательные параметры запроса экземпляра

| Key         | Values     | Usage      | Section       |                                                              |
| ----------- | ---------- | ---------- | ------------- | ------------------------------------------------------------ |
|             |            | User Agent | Origin Server |                                                              |
| contentType | media-type | O          | O             | accept      = accept-name "=" 1#(media-type [weight]) accept-name = %s"accept"                                                                                                  [Section 8.3.3.1](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/sect_8.3.3.html#sect_8.3.3.1) |
| charset     | token      | O          | O             | character-set = "charset" "=" 1#(charset [weight])                                                                                              [Section 8.3.3.2](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/sect_8.3.3.2.html) |



#### Store (STOW-RS)

Стандарт на хранение DICOM объектов [DICOM PS3.18 10.5](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/sect_10.5.html)

![STOWRS](img/STOWRS.png)

Эта транзакция использует метод POST для хранения представлений исследований, серий и экземпляров, содержащихся в payload запроса.

##### Типы Store-запросов

| Verb | Path                | Description                                                  |
| ---- | ------------------- | ------------------------------------------------------------ |
| POST | {s}/studies         | Сохраняет набор представлений, которые могут иметь различные uid экземпляров исследования. |
| POST | {s}/studies/{study} | Сохраняет набор представлений, принадлежащих одному и тому же исследованию, то есть каждое представление должно иметь один и тот же UID экземпляра исследования. |

При создании контента потребуется предоставить уникальные идентификаторы для полей study, series и SOP UID экземпляра. Дополнительную информацию об уникальных идентификаторах можно найти в разделе 9 и приложении в к [PS 3.5](http://dicom.nema.org/medical/dicom/current/output/html/part05.html). Чтобы сгенерировать UID с помощью стандартной генерации UUID, нужно следовать описанным [здесь](http://www.itu.int/ITU-T/asn1/uuid.html),  правилам генерации OID.

При загрузке содержимого необходимо указать класс SOP, который указывает на тип содержимого, внедренного в экземпляр DICOM. Например, класс изображений JPEG с потерей качества использует идентификатор “1.2.840.10008.1.2.4.50”. Другие типы определены в приложении A к [PS 3.6](http://dicom.nema.org/medical/dicom/current/output/html/part06.html).

##### Синтаксис Store-запросов

Запрос имеет следующий синтаксис:

```
POST SP "/" {/resource} SP version CRLF
Accept: 1#media-type CRLF
Content-Type: dicom-media-type CRLF
(Content-Length: uint / Content-Encoding: encoding) CRLF
*(header-field CRLF)
CRLF
payload
```

Store-транзакция не имеет параметров запроса (Query Parameters)

Поля заголовка (требования к заголовкам [Section 8.4](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/sect_8.4.html)):

| Name             | Values     | Usage      | Description   |                                                              |
| ---------------- | ---------- | ---------- | ------------- | ------------------------------------------------------------ |
|                  |            | User Agent | Origin Server |                                                              |
| Content-Type     | media-type | M| M| DICOM Media Type указывается, если есть  payload             |
| Content-Length   | uint       | C| M| Должен присутствовать, если кодирование не применялось к payload |
| Content-Encoding | encoding   | C| M| Должен присутствовать, если к payload применено кодирование |

##### Содержимое (payload)

Сообщения запроса и ответа могут иметь тела сообщений. Тело (если таковое имеется) HTTP-сообщения используется для передачи полезных данных (payload) сообщения. Тело сообщения идентично payload , если не было применено кодирование содержимого, как описано в [RFC7230](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/chapter_2.html#biblio_RFC_7230) [Section 3.3.1](http://tools.ietf.org/html/rfc7230#section-3.3.1).  Эта часть стандарта использует термин "payload" для обозначения тела сообщения до того, как к нему было применено какое-либо кодирование содержимого.

Содержимое должно присутствовать и содержать одно или несколько представлений, указанных в поле заголовка Content-Type.

Содержимое может иметь экземпляры из нескольких исследований, если UID экземпляра исследования не указан в целевом URI.

Payload должен содержать либо [PS3.10](http://dicom.nema.org/medical/dicom/current/output/chtml/part10/PS3.10.html) SOP экземпляры, либо метаданные, сопровождаемые пакетными (bulkdata) данными. [Здесь](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/sect_8.6.html#figure_8.6-1) показано соответствие между определением информационного объекта и составным  payload.

Сообщение может содержать или не содержать payload. Payload может быть пустым, то есть его длина равна нулю. Если сообщение не содержит payload, то оно не должно содержать полей заголовка Content-Encoding или Content-Length. Если сообщение содержит payload, к которой было применено кодирование, то сообщение должно иметь поле Content-Encoding. Если сообщение содержит payload, к которому не было применено кодирование, то сообщение должно иметь поле Content-Length.

Любое сообщение, содержащее payload, должно иметь соответствующее представление содержимого (Content Representation) [RFC7231](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/chapter_2.html#biblio_RFC_7231) [Section 3.1](http://tools.ietf.org/html/rfc7231#section-3.1) и поля заголовка payload (Payload Header Fields) [RFC7231](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/chapter_2.html#biblio_RFC_7231) [Section 3.3](http://tools.ietf.org/html/rfc7231#section-3.3). Любое сообщение с payload должно иметь поле заголовка Content-Type, которое определяет media type представления, содержащегося в payload. Media type определяет, является ли payload одинарным или составным (см. [Section 8.7](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/sect_8.7.html)). Любое сообщение с payload должно содержать поле Content-Location. См. [RFC7231](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/chapter_2.html#biblio_RFC_7231)[Section 3.1.2.2](http://tools.ietf.org/html/rfc7231#section-3.1.2.2).

###### Простой payload

Payload, состоящий из одной части, содержит одно представление данных, которое описывается полями заголовка представления Content Representation Header Fields (см. [Section 8.4.3](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/sect_8.4.3.html)), содержащимися в заголовке сообщения. Сообщение с простым payload должно иметь поле Content-Type с media-type этой единственной части.

###### Составной payload

Сообщение с составным payload содержит одно или несколько частей данных. Media type корневого элемента (см. [RFC2387](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/chapter_2.html#biblio_RFC_2387)) может быть задан полем заголовка Content-Type сообщения.

Каждая часть в составных полезных данных должна начинаться со строки-разделителя, за которой следует поле Content-Type. Ниже приведен пример шаблона составного запроса либо ответа, содержащего составной payload:

```
request-line / response-line
Content-Type: multipart-media-type CRLF
Content-Location: "/" {/url} CRLF
*(header-field CRLF)
CRLF
multipart-payload
```

Поле Content-Type header должно иметь multipart media-type. Например:

```
Content-Type: multipart/related; type=DQ root-media-type DQ; boundary="---boundary---"
```

Где

|                      |                                                              |
| -------------------- | ------------------------------------------------------------ |
| multipart-media-type | media type [RFC2387](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/chapter_2.html#biblio_RFC_2387). |
| root-media-type| media type корня, обычно первой части в payload |
| boundary| задает строку-разделитель, которая служит границей между частями сообщения. |

Каждая часть в составном payload должна начинаться с поля Boundary, за которым следует поле Content-Type. Могут присутствовать и другие поля, такие как Content-Location, и либо поле Content-Length, либо поле Content-Encoding, необязательно сопровождаемое другими полями заголовка.

Если payload содержит метаданные (см. [Section 8.7.3.3.1](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/sect_8.7.3.3.html#sect_8.7.3.3.1)) и Bulkdata (см. [Section 8.7.3.3.2](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/sect_8.7.3.3.2.html)), то все части Metadata-сообщения, ссылающиеся на часть Bulkdata, должны предшествовать указанной части Bulkdata.

###### Синтаксис составного payload:

```
multipart-payload = 1*(DASH boundary CRLF part CRLF) DASH boundary DASH
```

Где:

```
DASH         = "--"
boundary     = 0*69(bchar / SP) bchar
bchar        = DIGIT / ALPHA / "'" / "(" / ")" / "+" / "_"   ; The legal boundary characters
             / "," / "-" / "." / "/" / ":" / "=" / "?"
part         = Content-Type: media-type CRLF
               Content-Location: url CRLF
               (Content-Length: uint CRLF / Content-Encoding: encoding CRLF)
               [Content-Description: text CRLF]
               *(header-field CRLF)
               CRLF
               part-payload
part-payload = *OCTET
```

В примере ниже, строка-разделитель "++++", и payload содержит три части: 

```
--++++CRLF
Content-Type: media-type CRLF
Content-Location: url CRLF
(Content-Length: uint CRLF / Content-Encoding: encoding CRLF)
[Content-Description: {description} CRLF]
CRLF
payload CRLF
--++++CRLF
Content-Type: media-type CRLF
. . .
payload CRLF
--++++CRLF
Content-Type: media-type CRLF
. . .
payload CRLF
--++++--
```

Запросы метаданных кодируются как XML-сообщения, JSON- сообщения, а запросы с Bulkdata либо как сжатые либо как несжатые пиксельные данные.

XML-сообщения должны соответствовать собственной модели DICOM, определенной в [PS3.19](http://dicom.nema.org/medical/dicom/current/output/chtml/part19/PS3.19.html), в соотношении одна часть сообщения на один XML-объект, все JSON- сообщения кодируются в виде массива объектов модели DICOM JSON, определенных в [Annex F](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/chapter_F.html)  в одной части сообщения. 

Bulkdata (за исключением элемента Encapsulated Document (0042,0011)) и несжатые пиксельные данные кодируются в формате Little-Endian с использованием типа носителя application/octet-stream в соотношении одна часть сообщения на каждый элемент Bulkdata. Сжатые пиксельные данные должны быть закодированы одним из двух способов: однокадровые пиксельные данные, закодированные с использованием однокадрового media type (одна часть сообщения) либо многокадровые или видеопиксельные данные, закодированные с использованием многокадрового media type (несколько кадров в одной части сообщения). Несжатые данные Bulkdata должны быть закодированы как application / octet-stream. Элемент Encapsulated Document (0042,0011) кодируется посредством media-type из словаря MIME Type Encapsulated Document  (0042,0012) Attribute в соотношении одно сообщение на каждый элемент.

#### Manage worklist items (UPS-RS)

Стандарт на ведение реестра элементов [DICOM PS3.18 11](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/chapter_11.html)

В стандарте описаны требования к Unified Procedure Step (UPS), который позволяет клиентам управлять рабочими процессами (Workitems). Сервис, который управляет списками Worklists  называется  Worklist Service. Каждый Workitem представляет собой шаг рабочей процедуры. Стандарт также описывает, как работают уведомления (включая подписки).
![UPSRS](img/UPSRS.png)

##### Типы UPS-RS-запросов:

| Verb   | Path                                                         | Description                            |
| ------ | ------------------------------------------------------------ | -------------------------------------- |
| POST   | {s}/workitems{?AffectedSOPInstanceUID}                       | Создать элемент рабочего процесса (РП) |
| POST   | {s}/workitems/{instance}{?transaction}                       | Обновить элемент РП                    |
| GET    | {s}/workitems{?query*}                                       | Поиск элементов РП                     |
| GET    | {s}/workitems/{instance}                                     | Получение элементов РП                 |
| PUT    | {s}/workitems/{instance}/state                               | Изменить состояние элемента РП         |
| POST   | {s}/workitems/{instance}/cancelrequest                       | Отменить элемент РП                    |
| OST    | {s}/workitems/{instance}/subscribers/{AETitle}{?deletionlock} | Создать подписку на уведомления        |
| POST   | {s}/workitems/1.2.840.10008.5.1.4.34.5/                      | Приостановить подписку на уведомления  |
| DELETE | {s}/workitems/{instance}/subscribers/{AETitle}               | Удалить подписку на уведомления        |
| GET    | {s}/subscribers/{AETitle}                                    | Открыть канал подписки                 |
| N/A    | N/A                                                          | Послать отчет о событии                |

Сервис определяет следующие три ресурса:

|              |                                                              |
| ------------ | ------------------------------------------------------------ |
| worklist     | Коллекция Workitem-ов                                        |
| workitem     | Подмножество данных, содержащих Attributes определенные [здесь](http://dicom.nema.org/medical/dicom/current/output/chtml/part04/sect_CC.2.5.html#sect_CC.2.5.1.3). |
| subscription | Ресурс, который определяет подписчика Subscriber, кому следует отправлять уведомления об изменениях состояния ресурса. |

В Worklist Service, Workitem идентифицируется по Workitem UID,  который соответствует Affected SOP Instance UID и Requested SOP  Instance UID отраженным в [PS3.4](http://dicom.nema.org/medical/dicom/current/output/chtml/part04/PS3.4.html) UPS Service.

В определениях ресурсов повсеместно используются следующие переменные шаблона URI [Chapter 11](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/chapter_11.html).

|            |                                               |
| ---------- | --------------------------------------------- |
| {workitem} | Workitem UID.                                 |
| {aetitle}  | The Application Entity Title of a Subscriber. |

##### Шаблоны URI

Шаблоны URI определяются в таблице ниже

| Resource                       | URI Template                                                | Description                                                  |
| ------------------------------ | ----------------------------------------------------------- | ------------------------------------------------------------ |
| Worklist                       | /                                                           | Баовый URI сервиса Worklist Service.  Worklist содержит и управляет коллекцией Workitems в соотношении один Worklist на сервис. |
| All Workitems                  | /workitems                                                  | Вся коллекция рабочих элементов в Worklist.                  |
| Workitem                       | /workitems/{workitem}                                       | Простой Workitem.                                            |
| Workitem State                 | /workitems/{workitem}/state                                 | Используется для изменения состояния Workitem.               |
| Workitem Request Cancellation  | /workitems/{workitem}/cancelrequest                         | используется для отмены Workitem.                            |
| Workitem Subscription          | /workitems/{workitem}/subscribers/{aetitle}                 | Подписка на Workitem.                                        |
| Worklist Subscription          | /workitems/1.2.840.10008.5.1.4.34.5/subscribers/{aetitle}   | Подписка на Worklist                                         |
| Filtered Worklist Subscription | /workitems/1.2.840.10008.5.1.4.34.5.1/subscribers/{aetitle} |                                                              |

Экземпляры UPS могут использоваться для представления различных запланированных задач, таких как обработка изображений, контроль качества, компьютерная обработка изображений , интерпретация, транскрипция, проверка отчета или печать.

Экземпляр UPS может содержать сведения о запрошенной задаче, например, когда она должна быть выполнена, или коды Workitem, описывающие запрошенные действия. UPS может также содержать сведения о вводимой информации, необходимой исполнителю для выполнения задачи, и выводимой исполнителем информации, например: текущие изображения, предыдущие изображения, отчеты, видео.

#### Capabilities

Стандарт на возможности (?) [DICOM PS3.18 8.9](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/sect_8.9.html)

По сути, это о том, как вызвать man по системе.

![CAPABILITIES](img/CAPABILITIES.png)

##### Типы Capability-запроса

| Verb    | Path      | Description                       |
| ------- | --------- | --------------------------------- |
| OPTIONS | {s}/(any) | Получить обслуживание cabailities |

Эта транзакция извлекает описание возможностей (см. [Annex H](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/chapter_H.html)), которое представляет собой машиночитаемое описание сервисов, реализуемых исходным сервером. Все услуги RESTful, определенные настоящей частью стандарта, должны осуществлять данную транзакцию.

##### Синтаксис Capability-запроса

Capability-запрос имеет следующий синтаксис:

```
OPTIONS SP / SP version CRLF
Accept: 1#media-type CRLF
*(header-field CRLF)
CRLF
```

Capabilities-описание представляет собой документ на языке Web Application Description Language ([WADL](https://www.w3.org/Submission/wadl/)). Информация о том, какие именно элементы должны поддерживаться этой транзакцией, приведены в [таблице H-1](http://dicom.nema.org/medical/dicom/current/output/chtml/part18/chapter_H.html#table_H-1).

### Искусственный интеллект (ИИ) и DICOM

> ключевые слова: Artificial Intelligence (AI)
>
> 

На любом веб-сайте производителя DICOM, включая поставщиков алгоритмов ИИ, должно быть опубликовано заявление о соответствии DICOM, описывающее типы объектов, которые он создает, и то, как он взаимодействует с ними в экосистеме

книжка Artificial Intelligence in Medical Imaging
https://link.springer.com/book/10.1007%2F978-3-319-94878-2#toc

TODO

### Разметка изображений для автоматизированного анализа... 

https://qiicr.gitbooks.io/dicom4qi/content/index.html

TODO



### Приложение 1. Пример данных

```
(0008, 0005) Specific Character Set              CS: 'ISO_IR 100'
(0008, 0008) Image Type                          CS: ['DERIVED', 'PRIMARY', 'AXIAL', 'CT_SOM5 MPR']
(0008, 0016) SOP Class UID                       UI: CT Image Storage
(0008, 0018) SOP Instance UID                    UI: 1.3.12.2.1107.5.1.4.59574.30000020010906365700600020656
(0008, 0020) Study Date                          DA: '20200109'
(0008, 0021) Series Date                         DA: '20200109'
(0008, 0022) Acquisition Date                    DA: '20200109'
(0008, 0023) Content Date                        DA: '20200109'
(0008, 0030) Study Time                          TM: '111357.988000'
(0008, 0031) Series Time                         TM: '130051.335000'
(0008, 0032) Acquisition Time                    TM: '111709.524986'
(0008, 0033) Content Time                        TM: '111709.524986'
(0008, 0050) Accession Number                    SH: ''
(0008, 0060) Modality                            CS: 'CT'
(0008, 0070) Manufacturer                        LO: 'SIEMENS'
(0008, 0080) Institution Name                    LO: 'Clinika'
(0008, 0081) Institution Address                 ST: 'Volgogradskiy\r\nMoscow/3791ae/\r\nDistrict\r\nRU'
(0008, 0090) Referring Physician's Name          PN: ''
(0008, 1010) Station Name                        SH: 'CTAWP00000'
(0008, 1030) Study Description                   LO: 'Abdomen^Thor_AbdMultiPhase (Adult)'
(0008, 103e) Series Description                  LO: 'ThorRoutine  1.5  MPR  cor'
(0008, 1050) Performing Physician's Name         PN: 'Ivanova E.N.'
(0008, 1070) Operators' Name                     PN: 'PETROVA A.YU.'
(0008, 1090) Manufacturer's Model Name           LO: 'SOMATOM Perspective'
(0008, 1140)  Referenced Image Sequence   1 item(s) ----
   (0008, 1150) Referenced SOP Class UID            UI: CT Image Storage

   (0008, 1155) Referenced SOP Instance UID         UI: 1.3.12.2.1107.5.1.4.59574.30000020010906365700600020602

(0008, 2112)  Source Image Sequence   1 item(s) ----
   (0008, 1150) Referenced SOP Class UID            UI: 1.3.12.2.1107.5.9.1
   (0008, 1155) Referenced SOP Instance UID         UI: 1.3.12.2.1107.5.1.4.59574.30000020010904503663600002891
```

### Приложение 2. Информационная модель DICOM

![DICOM_InfoModel](img/DICOM_InfoModel.png)