# Фреймворк, синтаксис и сборка

JAICF:

- Just AI Conversational Framework
- фреймворк на основе Kotlin для создания диалоговых приложений
- JAICF не является службой NLU, это диалоговый менеджер!
- мощный DSL для построения диалогов
- open-source, Apache 2.0

# 1.1 JAICF in dialog systems development

Текст от пользователя→ **NLU (модуль понимания смысла текста) →***какое-то внутреннее представление этого знания, о чем текст* → **DM (диалоговый менеджер) →** *какое-то внутреннее представление о том, как дальше продолжать диалог на основе сказанного + какие-то дополнительные действия* →**NLG (модуль генерации текста)** → *генерируем ответ, чаще всего достаем готовый из базы ответов, так как современные системы генерации текста не всегда отвечают требованиям проекта* → Отдаем текст обратно пользователю

 

Вот такой путь проходит наш текст в диалоговой системе. Если положить эту схему на экосистему продуктов Just AI, то **Aimylogic** и **JAICP** покрывают полностью этот цикл, **CAILA** отвечает за NLU, а **JAICF** за DM и NLG (в некотором смысле).

Оговорка насчет NLG - чаще всего в реальных проектах этот модуль сливается с DM, поэтому в дальнейшем он будет опущен и как бы "слит" с DM.

Итак, **JAICF** - это инструмент для управления разговором.. Рассмотрим, что именно он может делать:

- осуществлять переход между состояниями (стейтами)
- обрабатывать и учитывать контекст
- обрабатывать и ловить непонимания и залипания в одном состоянии
- дополнительную логику перед или после запроса пользователя
- сохранять и работать с пользовательской информацией
- ...

Но это не все, что умеет JAICF. Также в его функциональность входят такие вещи, как: подключение к разных каналам и создание канало-зависимого сценария (к примеру, сценарии для Telegram и Google Assistant будут отличаться в силу специфики этих каналов). Также, JAICF умеет подключать к себе NLU-модули (CAILA, Rasa, Dialogflow и ваши самописные). Ещё есть работа с БД для сохранения сессионных и клиентских данных, работа с телефонией, возможность бесшовной интеграции в мобильные приложения (здесь привет Aimybox). В общем, в JAICF есть всё, что нужно.

Ещё одним преимуществом работы на JAICF является его кодовая база - написан он на Kotlin, open source. Также немаловажным является удобство написания сценариев и их отладки в IDE Intellij IDEA, с её многочисленными хоткеями и внутренними инструментами.

Что касается деплоя готового приложения, здесь также к услугам любые хостинги (к примеру, Heroku) и JAICP Cloud, который, помимо хостинга, имеет встроенную платформу аналитики, чтобы всегда держать руку на пульсе и сразу понимать, что идет в вашем боте хорошо, а что нет.

Здесь, наверное, встает вопрос - а в чем же преимущество JAICF относительно JAICP, где все в одном месте? Сравнительная таблица ниже именно об этом.

![JAICP vs JAICF](https://github.com/Denire/jaicf-template-for-jaicp-developers/raw/master/static/JAICF%20Comparison.png)

# 1.2 Синтаксис

Синтаксис написания сценариев очень похож на JAICP DSL, а в некоторых случаях совпадает.

```kotlin
val mainScenario = Scenario {

    handle<ActionErrorHook> {
        reactions.say("Got ya!")
    }

    state("start") {
        activators {
            regex("/start")
            intent("Start")
        }
        action {
            reactions.say("Hello!")
        }
    }

    state("end") {
        activators {
            regex("/end")
        }

        action {
            reactions.sayRandom(
                "Game over!",
                "Doesn't matter if you win or not, that was great!"
            )
        }
    }
}
```

*State* (стейт), как и в JAICP DSL, состоит из блока активатора (некоторое событие по которому управление диалогом переходит в этот стейт) и блока действия (чтобы как раз сделать то, что нам надо сделать в этом состоянии). Все реакции в JAICF собраны в интерфейсе *reactions -* текстовые ответы, картинки, кнопки и остальное... 

Основные элементы JAICP DSL и их аналоги в JAICF описаны в табличке ниже.

![JAICP DSL - JAICF (3).png](%D0%A4%D1%80%D0%B5%D0%B8%CC%86%D0%BC%D0%B2%D0%BE%D1%80%D0%BA,%20%D1%81%D0%B8%D0%BD%D1%82%D0%B0%D0%BA%D1%81%D0%B8%D1%81%20%D0%B8%20%D1%81%D0%B1%D0%BE%D1%80%D0%BA%D0%B0%20320aaec4cba84a94a62cc4ea1c4a0b48/JAICP_DSL_-_JAICF_(3).png)

Таким образом мы пишем сценарии. Но сценарий - это не бот. Если в JAICP процесс формирования бота происходит незаметно для пользователя, то в JAICF это делается руками. 

```kotlin
val templateBot = BotEngine(
    scenario = mainScenario,
    conversationLoggers = arrayOf(
        Slf4jConversationLogger()
    ),
    activators = arrayOf(
        RegexActivator
    )
)
```

Держа в уме схему диалоговых систем, собираем нашего бота из NLU-части (пока что эту роль будет играть у нас регулярные выражения), непосредственно сценария (mainScenario), ну и для удобства отладки укажем нужные нам логгеры. И этот бот мы уже можем запускать. 

# 1.3 Пару слов о сборке...

Отходя от специфики диалоговых систем, подойдем к специфике java/kotlin проектов. Так как наш проект в некотором смысле - это набор файлов, нам нужен какой-нибудь инструмент, который разберется в этих файлах и превратит его во что-то запускаемое.

$sum(file_1, file_2, ..., file_n) = MAGIC(file_1, file_2, ..., file_n) = application$

То есть, нужно какое-то преобразование всех наших файлов, которое сделает из него приложение. Здесь в дело вступает Gradle - система сборки.

$sum(file_1, file_2, ..., file_n) = GRADLE(file_1, file_2, ..., file_n) = application$

### Пару слов о gradle

Здесь не будет какого-нибудь полного курса про возможности gradle. В свою очередь, мы расскажем только тот минимум, который поможет вам разбираться в происходящем. 

*Пример файла build.gradle.kts*

```kotlin
plugins {
    application
    kotlin("jvm") version "1.4.21"
    id("com.justai.jaicf.jaicp-build-plugin") version "0.1.1"
}

group = "com.justai.jaicf"
version = "1.0.0"

val jaicf = "1.1.3"
val logback = "1.2.3"

// Main class to run application on heroku. Either JaicpPollerKt, or JaicpServerKt. Will propagate to .jar main class.
application {
    mainClassName = "com.justai.jaicf.template.connections.JaicpServerKt"
}

repositories {
    mavenLocal()
    mavenCentral()
    jcenter()
    maven("https://jitpack.io")
}

dependencies {
    implementation(kotlin("stdlib-jdk8"))
    implementation("ch.qos.logback:logback-classic:$logback")
    implementation("com.just-ai.jaicf:core:$jaicf")
    implementation("com.just-ai.jaicf:jaicp:$jaicf")
    implementation("com.just-ai.jaicf:caila:$jaicf")
}

tasks {
    compileKotlin {
        kotlinOptions.jvmTarget = "1.8"
    }
    compileTestKotlin {
        kotlinOptions.jvmTarget = "1.8"
    }
}

tasks.create("stage") {
    dependsOn("shadowJar")
}

tasks.withType<com.justai.jaicf.plugins.jaicp.build.JaicpBuild> {
    mainClassName.set(application.mainClassName)
}
```

Разберем по кусочкам этот файл, расскажем, какие кусочки самые важные и как их можно модифицировать.

1. **Зависимости**

```kotlin
val jaicf = "1.1.3"
val logback = "1.2.3"

dependencies {
    implementation(kotlin("stdlib-jdk8"))
    implementation("ch.qos.logback:logback-classic:$logback")
    implementation("com.just-ai.jaicf:core:$jaicf")
    implementation("com.just-ai.jaicf:jaicp:$jaicf")
    implementation("com.just-ai.jaicf:caila:$jaicf")
}
```

Здесь можно указывать как новые библиотеки, так и обновлять версии старых. К примеру, часто нужны дополнительные библиотеки для сериализации, работы с yaml-файлами, создания http-сервисов. 

1. **Точки** **входа**

```kotlin
application {
    mainClassName = "com.justai.jaicf.template.connections.JaicpServerKt"
}

tasks.withType<com.justai.jaicf.plugins.jaicp.build.JaicpBuild> {
    mainClassName.set(application.mainClassName)
}
```

Так как у нас всё ещё весь проект является набором файлов, нам важно для инструмента сборки указать, какой же файл у нас будет главным, от которого у нас и будет начинаться исполнение нашего приложения.

В первом случае мы указываем входной файл для деплоя на внешних сервисах, во втором - в облаке JAICP с использованием специального плагина JAICp Build.

# 1.4 Полезные материалы

[GitHub - just-ai/jaicf-kotlin: Kotlin framework for conversational voice assistants and chatbots development](https://github.com/just-ai/jaicf-kotlin)

Страничка на GitHub

[Join jaicf on Slack](https://join.slack.com/t/jaicf/shared_invite/zt-duq07hx2-w_c71O8BnKDCIqhSXflRjA)

Сообщество разработчиков JAICF

[Issues · just-ai/jaicf-kotlin](https://github.com/just-ai/jaicf-kotlin/issues)

Если вы нашли ошибку, обязательно закидывайте issue! Также мы будем рады pull request'ам!

[jaicf-kotlin/examples at master · just-ai/jaicf-kotlin](https://github.com/just-ai/jaicf-kotlin/tree/master/examples)

Здесь можно посмотреть на реализации некоторых проектов

[Quick Start · just-ai/jaicf-kotlin Wiki](https://github.com/just-ai/jaicf-kotlin/wiki/Quick-Start)

Тьюториал, чтобы сесть и сделать!

[Практическое задание 1](https://www.notion.so/1-31ee8126a5d849878afcb4e5df5b13d2)

[Практическое задание 2](https://www.notion.so/2-06b1dea48d65437cb34dac9189e0436f)