# EventPass для Android

EventPass помогает организаторам проводить мероприятия, а участникам — регистрироваться и предъявлять QR-билет на входе. Один человек может организовать своё событие, записаться на другое и помочь волонтёром на третьем. Права назначаются отдельно для каждого мероприятия.

Это Android-клиент на Kotlin и Jetpack Compose. Сервер хранит данные о событиях, выдаёт билеты и проверяет права доступа. Исходный код [бэкенда и веб-приложения](https://github.com/EgorDikanskiy/eventpass) доступен в отдельном репозитории. Макеты интерфейса собраны в [Figma](https://www.figma.com/design/i2NNhWGwunnvhZZX3GPuSR/Untitled?node-id=0-1).

## Как проходит мероприятие

1. **Организатор** создаёт черновик, добавляет обложку, программу и вопросы анкеты. После публикации он делится ссылкой и назначает волонтёров.
2. **Участник** вводит ссылку в приложении, знакомится с программой и заполняет анкету. После регистрации получает QR-билет. В разделе «Мои билеты» можно открыть билет, сохранить его в PDF или отменить участие.
3. **Волонтёр** сканирует QR-код камерой или вводит номер билета вручную. Сервер проверяет билет и фиксирует проход. В приложении доступна история проверок.
4. **Организатор** отслеживает явку, ищет участников по почте или номеру билета, смотрит ответы на вопросы и выгружает отчёт в XLSX.

## Скриншоты

Фотопрогулка «Свет и цвет» в сборке `remoteDebug` с локальным сервером и тестовыми аккаунтами. Снимки сделаны на эмуляторе Pixel 7 с Android 13. На экранах организатора видны три регистрации из 40 возможных. Снимки билета сделаны после регистрации ещё одного участника.

<table>
  <tr>
    <td align="center"><a href="screenshots/event.png"><img src="screenshots/event.png" width="260" alt="Фотопрогулка с обложкой, программой и количеством свободных мест"></a><br>Страница мероприятия</td>
    <td align="center"><a href="screenshots/tickets.png"><img src="screenshots/tickets.png" width="260" alt="Текущие билеты участника"></a><br>Мои билеты</td>
    <td align="center"><a href="screenshots/qr-ticket.png"><img src="screenshots/qr-ticket.png" width="260" alt="QR-билет с номером и кнопкой сохранения PDF"></a><br>QR-билет</td>
  </tr>
  <tr>
    <td align="center"><a href="screenshots/events.png"><img src="screenshots/events.png" width="260" alt="Мероприятия организатора и действия с событием"></a><br>Мои мероприятия</td>
    <td align="center"><a href="screenshots/attendance.png"><img src="screenshots/attendance.png" width="260" alt="Счётчики явки и список участников"></a><br>Явка</td>
    <td align="center"><a href="screenshots/analytics.png"><img src="screenshots/analytics.png" width="260" alt="Распределение ответов на вопрос анкеты о выборе камеры"></a><br>Аналитика анкеты</td>
  </tr>
</table>

## Другие возможности

- **Аккаунт** — регистрация, вход, восстановление пароля, подтверждение почты, редактирование профиля и удаление аккаунта.
- **Навигация** — вкладки «Билеты», «Мероприятия» и «Профиль» сохраняют свои экраны при переключении. Данные можно обновить жестом вниз.
- **Билеты из PDF** — в `remoteDebug` можно импортировать сторонний билет и хранить его на устройстве. PDFBox извлекает текст, Tesseract распознаёт текст на изображениях, ZXing ищет QR-коды и штрихкоды. Перед сохранением пользователь проверяет распознанные поля. [Подробности и ограничения импорта](docs/architecture/aip004-ticketvault.md).

## Архитектура

Приложение использует MVVM и однонаправленное обновление интерфейса. Compose-экран получает состояние из ViewModel и передаёт ей действия пользователя. ViewModel обращается к интерфейсам репозиториев, а Hilt подключает нужную реализацию для выбранного варианта сборки.

```mermaid
flowchart TD
    UI[Compose и навигация] --> VM[ViewModel и UiState]
    VM --> Ports[Интерфейсы репозиториев в core domain]
    Remote[data remote] -. реализует .-> Ports
    Fake[data fake] -. реализует .-> Ports
    Remote --> API[HTTPS API EventPass]
    Remote --> Local[data local и Room]
    UI --> DS[core designsystem]
    UI --> Platform[core platform]
    Platform --> Device[Камера, QR, системные файлы]
```

| Модуль | Ответственность |
| --- | --- |
| `app` | Activity, навигация, экраны, ViewModel и сборка зависимостей |
| `core:domain` | Предметные модели, контракты репозиториев и правила приложения |
| `core:designsystem` | Тема, цвета, типографика и общие Compose-компоненты |
| `core:platform` | CameraX, кодирование QR, системные ссылки, файлы и платформенные адаптеры |
| `data:remote` | HTTP, серверные модели, сессия и реализации репозиториев для API |
| `data:local` | Room-хранилище черновиков и локальных команд синхронизации |
| `data:fake` | Данные и реализации репозиториев демонстрационной сборки |

Три корневых стека сохраняют состояние вкладок «Билеты», «Мероприятия» и «Профиль». Права и окончательный результат регистрации или проверки билета определяет сервер. Смена аккаунта очищает приватное состояние, а ответы завершившихся запросов проверяются на принадлежность текущей сессии. Гостевой QR-билет доступен в пределах текущего сценария регистрации.

[Подробная архитектура](docs/02-architecture.md) · [Навигация](docs/03-navigation.md) · [Ответственность компонентов](docs/architecture/responsibilities.md) · [Инженерные соглашения](docs/14-engineering-rules.md)

## Технологии

- Kotlin 2.4.21, Jetpack Compose и Material 3.
- MVVM, Hilt 2.60.1, Navigation 3.
- Coroutines, Flow, Kotlin Serialization и OkHttp.
- Room 2.8.5 для локальных черновиков.
- CameraX и ZXing для работы с кодами.
- PDFBox Android и tess-two для экспериментального импорта PDF.
- Gradle Wrapper 9.5.0, Android Gradle Plugin 9.3.3, JDK 21.

Минимальная версия — **Android 9 / API 28**, compile и target SDK — **37**. Точные версии зависимостей закреплены в [каталоге Gradle](gradle/libs.versions.toml).

## Запуск

Установите Android Studio, JDK 21 и Android SDK 37. Откройте корень репозитория как Gradle-проект и настройте путь к SDK через Android Studio или `local.properties`.

```powershell
.\gradlew.bat :app:assembleRemoteDebug
.\gradlew.bat :app:installRemoteDebug
```

APK появляется в `app/build/outputs/apk/remote/debug/`. Для запуска без сервера выберите вариант `demoDebug` в Android Studio или соберите его отдельно.

```powershell
.\gradlew.bat :app:assembleDemoDebug
.\gradlew.bat :app:installDemoDebug
```

| Вариант | Назначение |
| --- | --- |
| `remoteDebug` | Работа с API и экспериментальный импорт PDF |
| `demoDebug` | Локальные сценарии и демонстрационные данные |
| `remoteRelease` | Оптимизация R8 и уменьшение ресурсов, сборка без подписи |

Для production-поставки потребуется настроить собственную release-подпись. `demoRelease` отключён.

По умолчанию клиент в варианте remote обращается к `https://eventpass.dikanskii.ru/api/`. Для своего сервера передайте базовый HTTPS-адрес со слешем в конце. Стандартная сборка требует HTTPS. Для снимков выше использовалась отдельная отладочная сборка с доступом к локальному HTTP-серверу через adb reverse.

```powershell
.\gradlew.bat :app:assembleRemoteDebug -Peventpass.apiBaseUrl=https://example.org/api/
```

## Проверки

```powershell
.\gradlew.bat :core:domain:test :data:fake:test
.\gradlew.bat :app:testRemoteDebugUnitTest :data:remote:testDebugUnitTest
.\gradlew.bat :app:lintRemoteDebug :app:verifyDemoIsolation
python scripts/verify-architecture-docs.py
```

Проверки staging и живого API включаются отдельно и используют синтетические данные. Подробные команды, результаты и ограничения приведены в [матрице M09](docs/validation/t10-m09-final-validation.md).

## Текущий срез

Последняя описанная сборка — **0.10.21-instant-navigation-remote, code38**. Она включает заставку запуска, скелетоны загрузки, мгновенную смену корневых вкладок и согласованную смену шапки при входе в PDF. Для code38 на Android 9 прошли три адресные UI-проверки навигации, установка и запуск подтверждены на Redmi. Общая приёмка релизной поставки и результаты прежних сборок учитываются отдельно в [плане](docs/06-delivery-plan.md).

Android App Links отложены. Текущие правовые материалы находятся в состоянии проектов для согласования оператором. Ограничения API и интеграции перечислены в [требованиях backend](docs/32-backend-final-requirements.md) и [плане миграции](docs/34-api-migration-plan.md).

## Документация

- [Карта документации](docs/00-documentation-map.md).
- [Архитектура и связи модулей](docs/02-architecture.md).
- [Продуктовые решения](docs/08-decisions.md).
- [План разработки и проверенные сборки](docs/06-delivery-plan.md).
- [API и принятые изменения backend](docs/34-api-migration-plan.md).
- [Импорт сторонних PDF-билетов](docs/architecture/aip004-ticketvault.md).
