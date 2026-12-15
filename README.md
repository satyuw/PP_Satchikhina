ФондСкважин — учет и мониторинг фонда скважин



Описание проекта



ФондСкважин — веб-приложение для учета, мониторинга и отчётности по фонду скважин. Сайт предоставляет страницу входа, кабинеты оператора и инженера, реестр скважин, мониторинг состояния, заявки, отчёты, управление пользователями и журнал действий.



Основные возможности



Просмотр реестра скважин с фильтрацией, сортировкой и пагинацией.

Смена статуса скважины с указанием причины.

Добавление новой скважины с валидацией.

Мониторинг состояния выбранной скважины.

Создание и контроль заявок.

Архив отчётов с поиском и фильтром по формату.

Управление пользователями: добавление, редактирование, удаление, включение и отключение доступа.

Журнал действий с фильтрами и экспортом в CSV.

Авторизация пользователей с разделением ролей: оператор и инженер.



Используемые технологии



HTML5 — структура веб-страниц.

CSS3 — оформление и стилизация страниц.

JavaScript — интерактивность и обработка действий пользователя.

LocalStorage — локальное хранение данных в браузере.



Структура проекта



PP_Satchikhina/

├── FOND_SKVAZHIN/

│   ├── index.html

│   ├── operator_dashboard.html

│   ├── operator_reestr.html

│   ├── operator_monitoring.html

│   ├── operator_requests.html

│   ├── operator_reports.html

│   ├── engineer_dashboard.html

│   ├── engineer_wells.html

│   ├── engineer_users.html

│   ├── engineer_reports.html

│   └── engineer_log.html

├── docs/

│   ├── login.png

│   ├── operator_dashboard.png

│   ├── operator_reestr.png

│   ├── operator_monitoring.png

│   ├── operator_requests.png

│   ├── operator_reports.png

│   ├── engineer_dashboard.png

│   ├── engineer_wells.png

│   ├── engineer_users.png

│   ├── engineer_reports.png

│   ├── engineer_log.png

│   ├── Требования.docx

│   └── fond-skv.uml

└── README.md



Интерфейс веб-приложения



Страница входа



![Страница входа](docs/login.png)



Главная страница оператора



![Главная страница оператора](docs/operator_dashboard.png)



Реестр скважин



![Реестр скважин](docs/operator_reestr.png)



Мониторинг



![Мониторинг](docs/operator_monitoring.png)



Заявки



![Заявки](docs/operator_requests.png)



Отчёты



![Отчёты](docs/operator_reports.png)



Аналитика инженера



![Аналитика инженера](docs/engineer_dashboard.png)



Скважины инженера



![Скважины инженера](docs/engineer_wells.png)



Пользователи



![Пользователи](docs/engineer_users.png)



Отчёты инженера



![Отчёты инженера](docs/engineer_reports.png)



Журнал действий



![Журнал действий](docs/engineer_log.png)



Документация



В папке docs размещены:



Требования.docx — требования к веб-приложению.

fond-skv.uml — исходный файл UML-диаграмм.

Скриншоты веб-приложения.



Статус разработки



В работе



Инструкция по запуску (Setup Guide)



1. Скачать или скопировать репозиторий на компьютер.

2. Открыть папку FOND_SKVAZHIN.

3. Запустить файл index.html в современном веб-браузере.

4. Для перехода к другим разделам использовать навигацию сайта.

5. Войти в систему:

&#x20;  Оператор: operator@well.ru / 12345

&#x20;  Инженер: engineer@well.ru / 12345

