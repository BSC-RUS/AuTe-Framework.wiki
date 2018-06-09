[Руководство пользователя](https://github.com/BSC-RUS/AuTe-Framework/blob/master/blob/BSCRUS%20-%20AuTe%20Framework_UserGuide%20-%20(09%2006%202018)%20-%20RU.pdf)

### Общая картина работы ПО в среде CI/CD:
![architecture](https://github.com/BSC-RUS/AuTe-Framework/blob/master/blob/AuTeF-architecture.png?raw=true)

**Jenkins + Wiremock + GIT + Spring Boot**
* Поддержка различных механизмов интеграции тестируемого приложения (MQ, JDBC, REST, SOAP)
* Возможность разделения тестов на проекты
* Логическая группировка тестов
* Структурированный текстовый формат тестов с последующим (ручным) сохранением в GIT
* Возможность настроить целевое (тестируемое) окружение
* Простой и понятный UI для работы с тестами и заглушками
* Поиск по существующим тестам