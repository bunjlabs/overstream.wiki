**StoreKeeper** is a [Redux](https://github.com/reduxjs/redux) like state container.

StoreKeeper can create **Store** that keeps state and subscribers.

```groovy
class CountState {
    int count
}

class PlusOne implements Action {
}

def countStore = StoreKeeper.storeBuilder(CountState.class)
        .withInitial(new CountState(count: 0))
        .withReducer({ action, state ->
            if(action instanceof PlusOne) {
                return new CountState(count: state.count + 1)
            }
            return state
        })
        .persistence(1)
        .build()

dev subscription = countStore.subscribe({ state ->
    // State changed
})

countStore.dispatch(new PlusOne())

subscription.unsubscribe()
```