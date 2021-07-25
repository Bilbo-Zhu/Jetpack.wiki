Welcome to the Jetpack wiki!
**LifeCycle**

* **LifeCycle是什么**：是一个类，用于存储有关组件（如 Activity 或 Fragment）的生命周期状态的信息，并允许其他对象观察此状态。

* **LifeCycle可以跟踪哪些生命周期变化**：
`
public enum Event {
        /**
         * Constant for onCreate event of the {@link LifecycleOwner}.
         */
        ON_CREATE,
        /**
         * Constant for onStart event of the {@link LifecycleOwner}.
         */
        ON_START,
        /**
         * Constant for onResume event of the {@link LifecycleOwner}.
         */
        ON_RESUME,
        /**
         * Constant for onPause event of the {@link LifecycleOwner}.
         */
        ON_PAUSE,
        /**
         * Constant for onStop event of the {@link LifecycleOwner}.
         */
        ON_STOP,
        /**
         * Constant for onDestroy event of the {@link LifecycleOwner}.
         */
        ON_DESTROY,
        /**
         * An {@link Event Event} constant that can be used to match all events.
         */
        ON_ANY
    }
`

Reference: 
1）. [Jetpack官方中文文档](https://developer.android.com/topic/libraries/architecture/lifecycle?hl=zh-cn)
2）. [使用LifeCycle解耦页面与组件](https://juejin.cn/post/6987586341684920328)


