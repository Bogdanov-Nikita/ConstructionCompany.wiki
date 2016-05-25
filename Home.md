Задание
=======

1.  Постановка задачи

    -   Описание назначения проектируемой системы

    -   Функциональные требования (текстовое описание Участников и
        их Интересов)

    -   Описание бизнес-процессов (этапы, Участники)

2.  Разработка вариантов использования (обобщенная диаграмма(ы)
    прецедентов для всех ролей)

3.  Подробное описание всех вариантов использования (текстовое описание
    с альтернативами)

4.  Разработка статической объектной модели предметной области
    (диаграмма классов)

5.  Разработка динамической объектной модели предметной области
    (диаграмма последовательности)

6.  Проектирование слоя бизнес-логики (выбор архитектурного шаблона
    уровня бизнес-логики)

7.  Реализация слоя бизнес-логики (Java, NetBeans), unit-тестирование
    (JUnit), вместо слоя хранения - шаблон “Репозиторий”

8.  Проектирование слоя источников данных (выбор архитектурного шаблона
    уровня доступа к данным: DB + внешний сервис)

9.  Реализация слоя источников данных (JavaDB, NetBeans),
    unit-тестирование

10. Проектирование сервисного слоя и слоя представления: GUI (Swing),
    внешний сервис

11. Реализация слоев представления, сервисного слоя, unit-тестирование
    сервисного слоя

12. Комплексное тестирование системы

13. Пояснительная записка (включает все разделы, указанные выше, а
    также выводы)

Решение
=======

Постановка задачи
-----------------

Заказ услуг по строительным работам. Создание и управления заказами на
строительные работы, а так же учёт требуемых ресурсов на складе.

Роли
----

-   Клиент

    1.  Заказывает работу.

    2.  Принимает результат.

    3.  Оплачивает работу.

-   Менеджер

    1.  Составляет смету + смету доработок (на основе списка доработок
        от Прораба).

    2.  Ведёт учёт ресурсов со склада.(дозаказывает по мере надобности).

    3.  Ведёт учёт бюджета компании.

    4.  Принимает оплату от клиента.

-   Прораб

    1.  Получает список работ.

    2.  Выполняет работу.

    3.  Составляет список доработок.

    4.  Отдаёт работу на приём Клиенту.

Подробное описание вариантов использования
------------------------------------------

1.  Процесс оформления заказа. прописываются все требуемые ресурсы и
    услуги оказываемые прорабом. Если ресурсов на складе не хватает то
    происходит дополнительный заказ ресурсов.

2.  Процесс сдачи/приёма работы.

    2 Варианта:

    -   Первый. Успешная сдача объекта клиент принимает работу прораба и
        получает смету (составленную менеджером) со списком
        проведённых работ.

    -   Второй. В случае если клиент требует доработки, прораб
        составляет список требуемых работ и(или) ресурсов), а менеджер
        составляет смету доработок,после чего клиент оплачивает 85% от
        текущего заказа без сметы доработок. а дальше выполняются
        действия как в первом варианте или повторные доработки.

3.  Процесс оплаты счёта. 2 варианта действий, клиент может оплатить:

    -   наличными или

    -   по безналичному расчёту.

Use - case диаграмма
--------------------

![](https://github.com/Bogdanov-Nikita/ConstructionCompany/blob/master/images/uml_use_case.png)

Статическая модель предметной области (uml диаграмма классов)
-------------------------------------------------------------

![](https://github.com/Bogdanov-Nikita/ConstructionCompany/blob/master/images/uml_class_diagram.png)

Диаграмма последовательностей
-----------------------------

![](https://github.com/Bogdanov-Nikita/ConstructionCompany/blob/master/images/getimage.png)

Слой бизнес-логики
------------------

В качестве типового решения бизнес-логики была выбрана:\
Модель предметной области(Domain Model). Классы бизнес логики
соответствуют uml диаграмме (рис.2).

![](https://github.com/Bogdanov-Nikita/ConstructionCompany/blob/master/images/bisnesslogic.png)


**Сущности объекты с которыми работают роли:**

-   [Order](https://github.com/Bogdanov-Nikita/ConstructionCompany/blob/master/src/businesslogic/Order.java) - Заказ

-   [Estimate](https://github.com/Bogdanov-Nikita/ConstructionCompany/blob/master/src/businesslogic/Estimate.java) - Смета в заказе

-   [Storage](https://github.com/Bogdanov-Nikita/ConstructionCompany/blob/master/src/businesslogic/Storage.java) - Склад содержащий список с ресурсами.

-   [Work](https://github.com/Bogdanov-Nikita/ConstructionCompany/blob/master/src/businesslogic/Work.java) - Работы содержащие список ресурсов

-   [Resource](https://github.com/Bogdanov-Nikita/ConstructionCompany/blob/master/src/businesslogic/Resource.java) - Ресурсы.

**Роли:**

-   [Role](https://github.com/Bogdanov-Nikita/ConstructionCompany/blob/master/src/businesslogic/Role.java) - абстрактное представление роли.

-   [Manager](https://github.com/Bogdanov-Nikita/ConstructionCompany/blob/master/src/businesslogic/Manager.java) - Роль менеджера.

-   [Client](https://github.com/Bogdanov-Nikita/ConstructionCompany/blob/master/src/businesslogic/Client.java) - Роль заказчика

-   [Master](https://github.com/Bogdanov-Nikita/ConstructionCompany/blob/master/src/businesslogic/Master.java) - Роль прораба

Единственный элемент являющийся вспомогательным ErrorMsg - Содержит код
ошибки и сообщение об ошибке создан специально для обработки ошибок от
склада для роли менеджера.

**покрытие unit-тестирования (JUnit) бизнес логики:**

![](https://github.com/Bogdanov-Nikita/ConstructionCompany/blob/master/images/busnesslogicJUintTest.png)

Слой источников данных
----------------------

В качестве решения типового решения источников данных выбран:\
Преобразователь данных **(Data Mapper)**, также дополнительно для
облегчения работы были упрощенна работа с SQL - выражениями по средством
добавления паттерна строитель для построения SQL - запросов.(класс
QueryBilder),а так - же отделения работы с базой данных в класс
DatabaseManager.

Для каждого объекта создан свой Mapper с соответствующей приставкой в
названии (пример OrderMapper для объекта Order из слоя бизнес логики)
некоторые используют внутри Mapper’ы если объекты составные.\
В качестве хранилища данных выбрана СУБД Firebird.

![](https://github.com/Bogdanov-Nikita/ConstructionCompany/blob/master/images/databaseMapper.png)

**Представление таблиц данных в БД.**

Таблицы:

-   StorageInformation - информация о складе.

-   Storage - информация о ресурсах на складе и их количество. [StorageMapper](https://github.com/Bogdanov-Nikita/ConstructionCompany/blob/master/src/database/StorageMapper.java)

-   Resource - информация о ресурсе.

-   Work - информация о работе.[WorkMapper](https://github.com/Bogdanov-Nikita/ConstructionCompany/blob/master/src/database/WorkMapper.java)

-   WorksAndResource - информация о ресурсах и их количестве нужном
    для работы.

-   Estimate - информация о списке смет для заказов.[EstimateMapper](https://github.com/Bogdanov-Nikita/ConstructionCompany/blob/master/src/database/EstimateMapper.java)

-   EstimateWorks - информация о списке работ для смет.

-   Order - информация о заказе.[OrderMapper](https://github.com/Bogdanov-Nikita/ConstructionCompany/blob/master/src/database/OrderMapper.java)

-   Manager - информация о менеджерах.[ManagerMapper](https://github.com/Bogdanov-Nikita/ConstructionCompany/blob/master/src/database/ManagerMapper.java)

-   Master - информация о прорабах.[MasterMapper](https://github.com/Bogdanov-Nikita/ConstructionCompany/blob/master/src/database/MasterMapper.java)

-   Client - информация о заказчиках.[Client Mapper](https://github.com/Bogdanov-Nikita/ConstructionCompany/blob/master/src/database/ClientMapper.java)

Дополнительно созданы View для упрощения запросов к данным сущностей
бизнес логики распределённым между несколькими таблицами (склады,
работы, сметы):

-   StorageView

-   WorkView

-   EstimateView

![](https://github.com/Bogdanov-Nikita/ConstructionCompany/blob/master/images/database.png)

**покрытие unit-тестирования (JUnit) слоя источников данных:**

![](https://github.com/Bogdanov-Nikita/ConstructionCompany/blob/master/images/databaseJUnitTest.png)

Не протестированными остались классы содержащие только статические имена
полей таблиц и названий таблиц в базе данных, а также метод saveArray
для нескольких классов, но был позже протестирован при сборке проекта с
GUI.

Сервисный слой и слой представления
-----------------------------------

Графика была создана при помощи визуального редактора в NetBeans.
Сервисный слой расположен в классе **[BuisnessService](https://github.com/Bogdanov-Nikita/ConstructionCompany/blob/master/src/service/BuisnessService.java)**.

Авторизация роли в системе находится в классе:
[Authorization](https://github.com/Bogdanov-Nikita/ConstructionCompany/blob/master/src/service/Authorization.java)

Сервис предоставляющий данные клиента по логину в классе:
[WebService](https://github.com/Bogdanov-Nikita/ConstructionCompany/blob/master/src/service/WebService.java)

Пример:
данные для получения данных нужно написать get запрос на порт 8080 с указанием логина как пути.

Пример результата запроса **`localhost:8080/tester3`** по умолчанию в формате HTML:

![](https://github.com/Bogdanov-Nikita/ConstructionCompany/blob/master/images/html.png)

Также можно получить данные виде json дописать после логина **`&json`**.

Пример для запроса **`localhost:8080/tester3&json`**:

![](https://github.com/Bogdanov-Nikita/ConstructionCompany/blob/master/images/json.png)


Сервис дополняющий данные в графе адреса используя открытый источник из OpenStreetMap:
[OpenStreetMapAddressVerificator](https://github.com/Bogdanov-Nikita/ConstructionCompany/blob/master/src/service/OpenStreetMapAddressVerificator.java)

![Окно авторизации](https://github.com/Bogdanov-Nikita/ConstructionCompany/blob/master/images/auth.png)

![Графическое представление для роли Менеджера](https://github.com/Bogdanov-Nikita/ConstructionCompany/blob/master/images/ManagerView.png)

![Графическое представление для роли Прораба](https://github.com/Bogdanov-Nikita/ConstructionCompany/blob/master/images/MasterView.png)

![Графическое представление для роли Заказчика](https://github.com/Bogdanov-Nikita/ConstructionCompany/blob/master/images/ClientView.png)

Тестирование графики проводилось полностью при сборке работы всего
проекта.

**Тестовое покрытие конфигурационного файла:**

![](https://github.com/Bogdanov-Nikita/ConstructionCompany/blob/master/images/configJUnitTest.png)

Заключение
==========

Расслоение системы на слои: бизнес логики, источников данных, сервисы и GUI, значительно уменьшает затраты на понимание, модификацию и дальнейшее развитие системы.

Для слоя бизнес логики был выбран типовой шаблон: Модели предметной области (Domain Model). 
Так как преимущества данного шаблона в масштабируемости системы и уменьшение сложности алгоритмов способствует пониманию бизнес логики данной системы.

Для слоя хранения был выбран шаблон: Преобразователь данных (Data Mapper).
Так как таким образом сложность связей между объектами переносится на слой хранения и не оказывает влияния на поведение бизнес логики, что является наиболее оптимальным решением при использовании модели предметной области, а так же позволяет менять схему базы данных и объектная модель независимо друг от друга.

Данная работа моделирует пример проектирование архитектуры
информационной системы для бизнес процессов на примере строительной
организации.