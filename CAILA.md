# CAILA & NLU

На предыдущих шагах мы узнали, как выглядят сценарии в JAICF и как написать базовый сценарий c интентами.

## Подключение

Все активаторы подключаются в бота через BotEngine. Для того, чтобы подключить `CailaIntentActivator` в свой проект,
добавьте его в массив активаторов.

```kotlin
val nluSettings = CailaNLUSettings(
    accessToken = "Your access token from JAICP",
    confidenceThreshold = 0.2
)

val telephonyCallScenario = BotEngine(
    TelephonyBotScenario,
    activators = arrayOf(
        CailaIntentActivator.Factory(nluSettings),
        RegexActivator
    ),
    conversationLoggers = arrayOf(
        JaicpConversationLogger(accessToken),
        Slf4jConversationLogger()
    )
)
```

> CailaIntentActivator уже подключен в данном темплейте. Но вы можете разделять классификаторы,
> использовать несколько проектов CAILA в одном боте.

## Интенты, сущности и слоты

**Intent** - намерение - это распознанное намерение пользователя. В нашем случае мы можем определить интент в CAILA, или
в другой NLU системе. Мы можем дать ему имя и обращаться к нему из сценария.

> [Подробнее об интентах в CAILA](https://help.just-ai.com/#/docs/ru/platform_ux/nlu_core_caila/intents)

JAICF абстрагирован от конкретной NLU системы и предоставляет разработчикам унифицированный механизм написания сценариев
с любым NLU движком, даже с самописным - например, с самописной моделью, обернутой в HTTP-сервис.

Посмотрим на данные, которые мы можем получить при попадании в стейт с помощью CAILA-активатора.

```kotlin
state("launch") {
    activators {
        intent("Hello")
    }

    action {
        // Здесь лежат найденные слоты
        val slots = activator.caila?.slots

        // Здесь лежат найденные сущности
        val entities = activator.caila?.entities

        // Здесь лежит ответ
        activator.caila?.topIntent?.answer?.let {
            reactions.say(it)
        }

        // Здесь лежат другие найденные интенты 
        val variants = activator.caila?.result?.inference?.variants

        // Здесь лежит разметка фразы.
        val markup = activator.caila?.result?.markup
    }
}
```

## Слот-филлинг

Слот филлинг работает в JAICF боте нативно. Для него не требуется подключать какие-либо другие зависимости, необходимая
логика уже вшита в логику `CailaIntentActivator`.

Документация Кайлы по слот-филлингу доступна [здесь](https://help.just-ai.com/#/docs/ru/NLU_core/slot_filling).