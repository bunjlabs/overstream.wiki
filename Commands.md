**Commands** is a basic command manager (obviously). You can register and execute named commands that can triggers some events and change internal server state.

```groovy
Commands.builder("print").command({ params ->
    return params.text ?: ""
}).build()

def result = Commands.executeFlat("print text='Hello world!'")
```