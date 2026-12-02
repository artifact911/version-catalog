# Version Catalog

Централизованный Gradle Version Catalog для Kotlin- и Spring
Boot-проектов.

Репозиторий хранит единый файл `gradle/libs.versions.toml`, публикует
его в GitHub Packages как Maven-артефакт и позволяет подключать каталог
к другим Gradle-проектам. Благодаря этому версии библиотек и
Gradle-плагинов поддерживаются в одном месте.

## Содержание

-   [Что находится в репозитории](#что-находится-в-репозитории)
-   [Как работает публикация](#как-работает-публикация)
-   [Подготовка GitHub Token](#подготовка-github-token)
-   [Подключение каталога в другом
    проекте](#подключение-каталога-в-другом-проекте)
-   [Как добавлять библиотеки и
    плагины](#как-добавлять-библиотеки-и-плагины)
-   [Как обновлять каталог](#как-обновлять-каталог)
-   [Решение возможных проблем](#решение-возможных-проблем)
-   [План развития и первый релиз](#план-развития-и-первый-релиз)

## Что находится в репозитории

Основные файлы:

``` text
version-catalog/
├── .github/
│   └── workflows/
│       └── publish.yml
├── gradle/
│   └── libs.versions.toml
├── gradle.properties
├── build.gradle
├── settings.gradle
└── gradlew
```

Назначение файлов:

-   `gradle/libs.versions.toml` --- единый источник версий, библиотек,
    bundles и плагинов.
-   `build.gradle` --- конфигурация Gradle Version Catalog Plugin и
    публикации Maven-артефакта.
-   `.github/workflows/publish.yml` --- GitHub Actions workflow, который
    публикует каталог в GitHub Packages.
-   `gradle.properties` --- параметры координат публикации (например,
    `githubOwner` и `githubRepo`). Секреты и токены в этот файл
    репозитория добавлять нельзя.

Каталог публикуется с координатами:

``` text
com.artifact:version-catalog:1.0.0-SNAPSHOT
```

Это Gradle Version Catalog, а не обычный JAR. При публикации Gradle
создаёт Maven-артефакт `.toml`, POM, Gradle Module Metadata и метаданные
SNAPSHOT.

## Как работает публикация

Текущий workflow запускается:

-   при push в ветку `master`;
-   вручную через `workflow_dispatch`.

Workflow использует `GITHUB_TOKEN` с разрешением `packages: write` и
выполняет задачу:

``` bash
./gradlew publishCatalogPublicationToGitHubPackagesRepository
```

Таким образом, после изменения `gradle/libs.versions.toml` достаточно
отправить commit в `master`. После успешного завершения GitHub Actions
новая SNAPSHOT-публикация будет доступна потребителям.

Проверить результат можно в репозитории GitHub:

1.  Открыть вкладку **Actions** и убедиться, что workflow завершился
    успешно.
2.  Открыть **Packages** и проверить пакет `version-catalog`.
3.  При необходимости проверить опубликованную версию и её содержимое.

Важно: зелёный статус Actions подтверждает успешное выполнение workflow.
При изменении каталога следует также проверить, что workflow запускался
уже после нужного commit.

## Подготовка GitHub Token

Для скачивания Maven-пакета из GitHub Packages с локальной машины
настройте Personal Access Token (classic). Для чтения пакета достаточно
scope `read:packages`.

1.  Откройте GitHub → **Settings** → **Developer settings** → **Personal
    access tokens** → **Tokens (classic)**.
2.  Создайте токен, например с названием `version-catalog-read`.
3.  Выберите scope `read:packages`.
4.  Сгенерируйте токен и скопируйте его. GitHub показывает значение
    токена только при создании.
5.  Не отправляйте токен в чат, не добавляйте его в Git и не храните в
    `gradle.properties` репозитория.

На macOS сохраните credentials в глобальном Gradle-файле:

``` bash
mkdir -p ~/.gradle
nano ~/.gradle/gradle.properties
```

Добавьте:

``` properties
gpr.user=YOUR_GITHUB_USERNAME
gpr.key=YOUR_GITHUB_TOKEN
```

Сохраните файл в nano: `Ctrl + O`, затем `Enter`, затем `Ctrl + X`.

Файл `~/.gradle/gradle.properties` находится вне репозитория и может
использоваться несколькими локальными Gradle-проектами. Не выводите его
содержимое в публичные логи и не отправляйте кому-либо: там находится
секретный токен.

GitHub Actions использует отдельный встроенный `GITHUB_TOKEN` с
`packages: write`; локальный PAT для публикации из Actions не требуется.

## Подключение каталога в другом проекте

### 1. Добавить GitHub Packages в `settings.gradle`

В `settings.gradle` потребляющего проекта добавьте Maven-репозиторий и
импорт Version Catalog:

``` groovy
dependencyResolutionManagement {
    repositories {
        mavenCentral()

        maven {
            name = 'GitHubPackages'
            url = uri('https://maven.pkg.github.com/artifact911/version-catalog')

            credentials {
                username = providers.gradleProperty('gpr.user').orNull
                password = providers.gradleProperty('gpr.key').orNull
            }
        }
    }

    versionCatalogs {
        create('libs') {
            from('com.artifact:version-catalog:1.0.0-SNAPSHOT')
        }
    }
}
```

Замените `artifact911`, если владелец репозитория другой.

Если в проекте уже есть `dependencyResolutionManagement`, `repositories`
или `versionCatalogs`, не создавайте второй одноимённый блок. Аккуратно
добавьте настройки в существующий блок и сохраните остальные настройки
`settings.gradle` (например, `rootProject.name` и `pluginManagement`).

Если в проекте уже есть локальный `gradle/libs.versions.toml`, он также
создаёт каталог с именем `libs`. Необходимо устранить конфликт:
использовать один источник каталога `libs` либо выбрать другое имя для
импортируемого каталога.

### 2. Использовать aliases в `build.gradle`

Пример:

``` groovy
plugins {
    alias(libs.plugins.kotlin.jvm)
    alias(libs.plugins.kotlin.spring)
    alias(libs.plugins.spring.boot)
}

dependencies {
    implementation platform(libs.spring.boot.dependencies)

    implementation libs.spring.boot.starter.web
    implementation libs.spring.boot.starter.security
    implementation libs.kotlin.reflect
    implementation libs.jackson.module.kotlin

    testImplementation libs.spring.boot.starter.test
}
```

Версии библиотек и плагинов берутся из Version Catalog. Если для
библиотеки подключён Spring Boot BOM через
`platform(libs.spring.boot.dependencies)`, версии зависимостей, которыми
управляет этот BOM, можно не указывать в TOML. Сам BOM должен быть
подключён в конфигурации зависимостей проекта.

Плагины подключаются через `plugins { alias(...) }`, а обычные
библиотеки --- через `dependencies { ... }`.

## Как добавлять библиотеки и плагины

Все изменения выполняются в `gradle/libs.versions.toml`.

### 1. Добавить или обновить версию

В секции `[versions]`:

``` toml
[versions]
kotlin = "2.4.21"
spring-boot = "4.1.3"
```

Версии указываются в одном месте и затем переиспользуются через
`version.ref`.

### 2. Добавить библиотеку

Если библиотека должна иметь собственную версию:

``` toml
[libraries]
some-library = { module = "com.example:some-library", version = "1.2.3" }
```

Предпочтительнее вынести версию в `[versions]`:

``` toml
[versions]
some-library = "1.2.3"

[libraries]
some-library = { module = "com.example:some-library", version.ref = "some-library" }
```

Если версией управляет подключённый BOM, версию в alias можно не
указывать:

``` toml
[libraries]
spring-boot-starter-security = { module = "org.springframework.boot:spring-boot-starter-security" }
```

Потребитель должен подключить соответствующий BOM, например:

``` groovy
dependencies {
    implementation platform(libs.spring.boot.dependencies)
    implementation libs.spring.boot.starter.security
}
```

Не добавляйте версию без необходимости, если библиотекой уже управляет
используемый BOM: явная версия может переопределить согласованный набор
версий BOM.

### 3. Добавить Gradle plugin

В секцию `[plugins]`:

``` toml
[plugins]
some-plugin = { id = "com.example.some-plugin", version = "1.2.3" }
```

Или через общий номер версии:

``` toml
[versions]
some-plugin = "1.2.3"

[plugins]
some-plugin = { id = "com.example.some-plugin", version.ref = "some-plugin" }
```

Использование в `build.gradle`:

``` groovy
plugins {
    alias(libs.plugins.some.plugin)
}
```

### 4. Добавить bundle

Bundle объединяет несколько aliases библиотек:

``` toml
[bundles]
some-stack = ["some-library", "another-library"]
```

Использование:

``` groovy
dependencies {
    implementation libs.bundles.some.stack
}
```

Каждый alias, указанный в bundle, обязательно должен существовать в
`[libraries]`. Не оставляйте ссылки на удалённые или переименованные
aliases.

### Правила именования и проверки

-   Используйте понятные, последовательные kebab-case aliases.
-   Не объявляйте один alias дважды в одной секции.
-   При переименовании или удалении библиотеки проверьте все bundles и
    потребляющие проекты.
-   Не добавляйте в каталог транзитивные зависимости без необходимости:
    обычно достаточно starter или основной библиотеки.
-   Перед публикацией проверьте TOML локальной генерацией и публикацией
    в локальный Maven-репозиторий.

## Как обновлять каталог

Текущий рабочий режим --- SNAPSHOT:

``` text
1.0.0-SNAPSHOT
```

Обычный цикл изменения:

1.  Изменить `gradle/libs.versions.toml`.
2.  Локально проверить каталог.
3.  Создать commit и отправить его в `master`.
4.  Дождаться успешного GitHub Actions.
5.  Обновить каталог в потребляющем проекте.

Локальная проверка в репозитории `version-catalog`:

``` bash
./gradlew clean generateCatalogAsToml
./gradlew publishCatalogPublicationToLocalRepoRepository
```

Локальный Maven-артефакт можно проверить в `build/repo`.

После публикации в GitHub Packages потребляющий проект может запросить
обновление SNAPSHOT:

``` bash
./gradlew help --refresh-dependencies
```

Затем выполнить сборку:

``` bash
./gradlew clean build
```

Для SNAPSHOT важно помнить: координаты остаются `1.0.0-SNAPSHOT`, но
Maven-репозиторий хранит timestamped snapshot-файлы и метаданные. Gradle
кэширует зависимости, поэтому после новой публикации при необходимости
используйте `--refresh-dependencies`.

## Решение возможных проблем

### `No such property: spring for ... KotlinPluginAccessors`

Пример ошибки:

``` text
No such property: spring for class:
LibrariesForLibs$KotlinPluginAccessors
```

Обычно это означает, что импортированный каталог не содержит alias
`kotlin-spring`, хотя `build.gradle` уже обращается к
`libs.plugins.kotlin.spring`.

Проверьте:

1.  Есть ли `kotlin-spring` в `[plugins]` исходного
    `gradle/libs.versions.toml`.
2.  Был ли этот commit отправлен в `master`.
3.  Завершился ли GitHub Actions успешно после этого commit.
4.  Использует ли потребитель актуальную публикацию.

Проверить скачанный TOML можно так:

``` bash
find ~/.gradle/caches/modules-2/files-2.1/com.artifact/version-catalog \
  -type f -name '*.toml' \
  -exec grep -H 'kotlin-spring' {} \;
```

Если команда ничего не выводит, посмотрите содержимое найденного
TOML-файла. Возможно, Gradle скачал старое содержимое SNAPSHOT.

После успешной публикации обновите зависимости именно в нужном Gradle
build:

``` bash
./gradlew help --refresh-dependencies
```

Затем выполните Sync Gradle Changes в IntelliJ IDEA.

### Команда выполнена не в том Gradle-проекте

В монорепозитории или репозитории с вложенными Gradle-проектами важно
понимать, какой build запускается.

Проверьте текущую директорию:

``` bash
pwd
```

Если вы находитесь в корне `keycloak-runner`, а нужный проект ---
`admins-api`, запускайте команду с указанием каталога:

``` bash
./gradlew -p admins-api help --refresh-dependencies
```

Либо перейдите в сам проект:

``` bash
cd admins-api
./gradlew help --refresh-dependencies
```

Запуск команды в родительском проекте не заменяет проверку вложенного
независимого Gradle build с собственным `settings.gradle`.

### GitHub Packages не скачивает пакет

Проверьте:

-   правильность URL
    `https://maven.pkg.github.com/artifact911/version-catalog`;
-   правильность координат
    `com.artifact:version-catalog:1.0.0-SNAPSHOT`;
-   наличие `gpr.user` и `gpr.key` в `~/.gradle/gradle.properties`;
-   что токен --- Personal Access Token (classic) со scope
    `read:packages`;
-   что у пользователя есть доступ к пакету.

Не публикуйте токен в логах и не добавляйте его в Git.

### GitHub Actions завершился с ошибкой

Откройте **Actions** в репозитории, выберите неуспешный запуск и
посмотрите лог шага `Publish SNAPSHOT`.

Для публикации workflow должен иметь права:

``` yaml
permissions:
  contents: read
  packages: write
```

Публикация выполняется встроенным `GITHUB_TOKEN`, переданным в Gradle
через переменные окружения `GITHUB_ACTOR` и `GITHUB_TOKEN`.

### Локальная публикация не содержит ожидаемый alias

Сначала проверьте исходный `gradle/libs.versions.toml`, затем выполните:

``` bash
./gradlew clean generateCatalogAsToml
```

Сгенерированный файл находится в:

``` text
build/version-catalog/libs.versions.toml
```

После этого выполните:

``` bash
./gradlew publishCatalogPublicationToLocalRepoRepository
```

И проверьте опубликованный локальный TOML в `build/repo`.

### Полезные команды Gradle

``` bash
# Остановить Gradle Daemons
./gradlew --stop

# Проверить конфигурацию проекта
./gradlew help

# Обновить SNAPSHOT и другие зависимости
./gradlew help --refresh-dependencies

# Посмотреть зависимости
./gradlew dependencies

# Собрать проект
./gradlew clean build
```

Не удаляйте весь `~/.gradle/caches` без необходимости. Сначала
проверьте, какой Gradle build запускается и какой TOML фактически
скачан.

## План развития и первый релиз

Пока каталог развивается, используется `1.0.0-SNAPSHOT`. Это позволяет
добавлять aliases и исправлять состав каталога без создания нового
релизного номера на каждое изменение.

Предлагаемый план:

1.  **Завершить базовый набор.** Добавить используемые в проектах Spring
    Boot, Kotlin, Coroutines, Security, Jackson, тестовые библиотеки и
    необходимые Gradle plugins.
2.  **Проверить на реальных проектах.** Подключить каталог минимум к
    нескольким проектам и убедиться, что плагины, BOM, библиотеки и
    тесты разрешаются корректно.
3.  **Устранить дублирование.** Проверить, что версии не объявлены
    одновременно в каталоге и в build-файлах потребителей без
    необходимости.
4.  **Зафиксировать состав первого релиза.** Убедиться, что aliases
    имеют понятные имена, bundles корректны, а README и примеры
    актуальны.
5.  **Опубликовать `1.0.0`.** Изменить версию публикации с
    `1.0.0-SNAPSHOT` на `1.0.0`, отправить изменения и опубликовать
    стабильный артефакт.
6.  **Перевести потребителей на релиз.** В `settings.gradle` проектов
    заменить `1.0.0-SNAPSHOT` на `1.0.0`.

### Предлагаемая схема версионирования

Использовать SemVer-подобный подход:

-   `1.0.0` --- первый стабильный релиз.
-   `1.0.1` --- исправление или небольшое изменение без несовместимого
    изменения существующих aliases.
-   `1.1.0` --- добавление новых библиотек, plugins или bundles без
    намеренного нарушения совместимости.
-   `2.0.0` --- удаление или переименование aliases, изменение их смысла
    либо другие несовместимые изменения.

Изменение версии самой библиотеки обычно не требует повышения
major-версии каталога. Например, обновление Spring Boot или Kotlin можно
выпускать как новую minor-версию каталога, если существующие aliases и
способ их использования остаются совместимыми.

### Флоу первого релиза

1.  Продолжать работу в `1.0.0-SNAPSHOT`.
2.  Проверить каталог локально и на тестовых проектах.
3.  Подготовить commit с финальным составом каталога.
4.  Изменить `version` в `build.gradle` репозитория `version-catalog` на
    `1.0.0`.
5.  Отправить изменения в `master` и дождаться успешной публикации
    GitHub Actions.
6.  Создать Git tag `v1.0.0` для фиксации исходного состояния релиза.
7.  Проверить пакет `com.artifact:version-catalog:1.0.0` в GitHub
    Packages.
8.  Переключить потребляющие проекты на `1.0.0`.

Текущий workflow публикует при push в `master`, а не по Git tag. Поэтому
на первом этапе изменение `version` и push в `master` запускают
публикацию. Сам tag служит меткой исходного кода релиза. В дальнейшем
можно изменить workflow так, чтобы SNAPSHOT публиковался при push в
`master`, а релизные версии --- только при push тегов `v*`.

### Как выпускать последующие версии

Для обычного обновления каталога:

1.  Изменить версии или aliases в `libs.versions.toml`.
2.  Проверить изменения на тестовом проекте.
3.  Увеличить версию каталога, например с `1.0.0` до `1.1.0`.
4.  Опубликовать новую версию.
5.  Обновить версию каталога в потребляющих проектах.

Потребитель сам выбирает, когда переходить на новую версию. Это
позволяет не обновлять все проекты одновременно.

Для крупных несовместимых изменений следует выпускать новую major-версию
и по возможности некоторое время поддерживать предыдущую линию.

------------------------------------------------------------------------

## Принципы использования

-   `libs.versions.toml` --- единственный источник централизованных
    версий и aliases.
-   Не хранить токены и другие секреты в репозитории.
-   Перед использованием новой SNAPSHOT-публикации проверять успешный
    GitHub Actions.
-   Для управляемых BOM зависимостей не дублировать версии без
    необходимости.
-   Проверять изменения каталога на тестовом проекте до обновления
    остальных сервисов.
-   Релизные версии считать неизменяемыми: для исправления публиковать
    новую версию, а не перезаписывать существующий релиз.
