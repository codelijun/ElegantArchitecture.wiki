# 一种在android中实现MVP模式的新思路


今天我想分享我在Android上实现MVP模式的方法。如果你对MVP模式还不熟悉或者你不清楚为什么要在Android应用中使用MVP模式，我建议你先阅读一下[这个](https://github.com/googlesamples/android-architecture/tree/todo-mvp)。

## 使用Activity和Fragment作为视图层(View)真的合适么?

目前很多使用了MVP模式的android 项目,基本上都是将activity和fragment作为视图层来进行处理的.而presenters通常是通过继承自被视图层实例化或者注入的对象来得到的. 诚然,我同意说,这种方式可以节省掉很多让人厌烦的"import android.."语句, 并且将presenters从activity的生命周期中分割出来以后, 项目后续的维护会变得简便很多.这种思路是正确的， 但是,从另一个角度来说, activity 有一个很复杂的生命周期(fragment的生命周期可能会更复杂), 而这些生命周期很有可能对你项目的业务逻辑有非常重大的影响. Activity 可以获取上下文环境和多种android系统服务. Activity中发送Intent，启动Service和执行FragmentTransisitons等。而这些特性在我看来绝不应该是视图层应该涉及的领域(视图的功能就是现实数据和从用户那里获取输入数据，在理想的情况下，视图应该避免业务逻辑).

基于上述的原因，我对目前的主流做法并不赞同，所以我在尝试使用Activity和Fragment作为Presenters。

## 使用Activity和Fragment作为presenters的步骤

### 1. 去除所有的view

将Activity和Fragment作为presenter最大的困难就是如何将关于UI的逻辑抽取出来.我的解决方案是: 让需要作为presenter的activity 或者 fragment来继承一个抽象的类(或者叫"基类"), 这样关于View 各种组件的初始化以及逻辑,都可以在继承了抽象类的方法中进行操作，而当继承了该抽象类的class需要对某些组件进行操作的时候，只需要调用继承自抽象类的方法，就可以了。

那么抽象类怎么获取到的view组件呢？在抽象类里面会有一个实例化的接口，这个接口里面的init()方法就会对view进行实例化，这个接口如下：

    interface IDelegate {  
        fun onCreateView(layoutInflater: LayoutInflater, container: ViewGroup?, savedInstanceState: Bundle?)  
        fun getRootView(): View?  
        fun onDestroyView()  
    }
正如你所见，IDelegate定义了一个通用的初始化例程，我可以通过它来实现一个容器视图，它也有一个方法来获得一个View的实例，每一个presenter将会和它自己的IDelegate关联，这个presenter将会继承这个接口（直接或者间接的去继承一个来自IDelegate的接口）

### 2. 创建一个presenter基类 (Activity)
有了IDelegate接口，我们可以通过构建一系列的class来操纵很多不同的view组件，这些class 使用Vu接口来初始化View组件，并通过继承的方式给子类以操纵view组件的方法，以此来达到将ui 逻辑剥离出activity的目的。在下面的代码中，你可以看到，我覆写了activity的onCreate()、onCreateView()、onDestroy() 、 onDestroyView()，通过对这些方法的覆写，就可以对IDelegate的实例化和销毁进行精确的控制（mDelegate.onCreateView()就是实例化一个view组件）。onBindData()和onDestroyView()是控制view生命周期的两个方法。通过对actiivty中相关方法的覆写达到控制组件的生命周期的目的（具体看下面的代码，你就明白了），这样做的好处就是无论是activity还是fragment，其用与控制view组件创建和销毁的语句是一样的（尽量避免定义多余的函数）。这样的话，二者之间的切换也会减少一定的阻力（也许你今天的需求是用fragment实现的，但是第二天发现使用fragment会有一个惊天bug，本人就遇到过）。

    abstract class BasePresenterActivity<T : IDelegate> : AppCompatActivity() {
        
        protected var mDelegate: T? = null

        override fun onCreate(savedInstanceState: Bundle?) {
            super.onCreate(savedInstanceState)
            try {
                mDelegate = getDelegateClass().newInstance()
                mDelegate?.onCreateView(layoutInflater, null, savedInstanceState)
                setContentView(mDelegate?.getRootView())
                onBindData()
            } catch (e: Exception) {
                e.printStackTrace();
            }
        }

        override fun onDestroy() {
            mDelegate?.onDestroyView()
            mDelegate = null
            super.onDestroy()
        }

        abstract fun getDelegateClass(): Class<T>
        abstract fun onBindData()
    }

### 3. 创建一个基本的presenter(Fragment)

    abstract class BasePresenterFragment<T extends IDelegate> extends Fragment {

        protected var mDelegate: T? = null

        override fun onCreateView(inflater: LayoutInflater, container: ViewGroup?, savedInstanceState: Bundle?): View? {
            try {
                mDelegate = getDelegateClass().newInstance();
                mDelegate?.onCreateView(inflater, container, savedInstanceState)
                onBindData();
            } catch (e: Exception) {
                e.printStackTrace();
            }
            return mDelegate?.getView();
        }

        override fun onDestroyView() {
            mDelegate?.onDestroyView()
            mDelegate = null
            super.onDestroyView();
        }

        abstract fun getDelegateClass(): Class<T>
        abstract fun onBindData()
    }

### 4. 一个简单的例子

如前文所述，我们已经确定了一个框架，现在就来写一个简单的例子来进一步的说明。 为了避免篇幅过长，我就写一个“hello world”的例子。首先要有一个实现IDelegate接口的类：

    class HelloWordView : IDelegate {

        private var mContainerView: View? = null
        private var mContextView: TextView? = null
        private var mReloadCallback: IReloadCallback? = null

        override fun onCreateView(
            layoutInflater: LayoutInflater, container: ViewGroup?,
            savedInstanceState: Bundle?
        ) {
            mContainerView = layoutInflater.inflate(R.layout.activity_mpv_plus, container)
            mContextView = mContainerView?.findViewById(R.id.text_view)
            mContainerView?.setOnClickListener {
                mReloadCallback?.onReload()
            }
        }

        override fun getRootView(): View? {
            return mContainerView
        }

        fun setRemoteData(content: CharSequence) {
            mContextView?.text = content
        }

        fun setReloadCallback(reloadCallback: IReloadCallback?) {
            mReloadCallback = reloadCallback
        }

        override fun onDestroyView() {
            mContainerView?.setOnClickListener(null)
        }
    }

下一步，创建一个presenter来操作这个TextView

    class MVPActivity : BasePresenterActivity<HelloWordView>() {

        override fun getDelegateClass(): Class<HelloWordView> {
            return HelloWordView::class.java
        }

        override fun onBindData() {
            mDelegate?.setRemoteData("I am a first title!")
            mDelegate?.setReloadCallback(object : IReloadCallback {
                override fun onReload() {
                    mDelegate?.setRemoteData("I am a second title!")
                }
            })
        }

        override fun onDestroyView() {
            mDelegate?.setReloadCallback(null)
        }
    }

OK,这样就大功告成了！！是不是很简便！

### 等等...耦合警告!

你可能注意到我的HelloWordView类直接实现了IDelegate接口，我的Presenter的getDelegateClass方法直接引用了实现类。传统的MVP模式中，Presenter是要通过接口与他们的View解耦合的。因此，你也可以这么做。避免直接实现IDelegate接口，我们可以创建一个扩展了IDelegate的IHelloView接口，然后使用这个接口作为Presenter的泛型类型。

## 总结和一个demo
我在这篇文章里介绍了一个实现MVP的方法。我非常期待其他android开发者对我的这套方法的反馈。我切实的想知道我的方法是否可行？与此同时，我在github上面有一个demo项目，感兴趣的人可以去看一下[DEMO](https://github.com/codelijun/ElegantArchitecture/tree/master/mvpplus)。


**原文链接：** https://github.com/hehonghui/android-tech-frontier/tree/master/androidweekly/一种在android中实现MVP模式的新思路