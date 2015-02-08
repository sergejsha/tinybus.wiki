If you started to use `TinyBus` with `AndroidAnnotations` you will notice that exported annotated method do not get called by `TinBus`. This is because `TinyBus` by design doesn't scan method inheritance to find all subscribers to ensure high runtime performance. To overcome this restriction you should use inner event handler class as shown in the example below.

```java
@EActivity
public class MainActivity extends Activity {
    private TinyBus mBus;

    // this is our inner class with callback methods
    private Object mEventHandlers = new Object() {

        @Subscribe
        public void onShakeEvent(ShakeEvent event) {
            // device has been shaken
        }

        // add more subscribers, producers etc. in here
    };

    ...

    @Override
    protected void onStart() {
        super.onStart();
        mBus.register(mEventHandlers);
    }

    @Override
    protected void onStop() {
        mBus.unregister(mEventHandlers);
        super.onStop();
    }

   ...
}
```
