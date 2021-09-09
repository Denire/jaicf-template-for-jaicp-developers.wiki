# CAILA & NLU

На предыдущих шагах мы узнали, как выглядят сценарии в JAICF и как написать базовый сценарий c интентами.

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

## Работа с CAILA в JAICF