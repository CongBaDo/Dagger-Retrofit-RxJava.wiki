Welcome to the Dagger-Retrofit-RxJava wiki!

Reference link: [https://proandroiddev.com/mvp-architecture-with-kotlin-dagger-2-retrofit-rxandroid-and-databinding-17bffe27393d](https://proandroiddev.com/mvp-architecture-with-kotlin-dagger-2-retrofit-rxandroid-and-databinding-17bffe27393d)

All the ui of our project will be based on base interfaces for views and presenters. So we will add a base package to the root package of the project.

**BaseView**

BaseView will be our view interface which must be implemented by all views of the application.

It will only provide a getContext() method in order the presenter to have access to the Context.


I prefer not to provide Singleton Context from AppInjector for two reasons :
1/ @Singleton means static reference to the Context (Why Having Global Static References to Application Contexts is Probably not the Best Idea)
2/ Having a component based on the Application class will force you to get the component from the application to the view, then from the view to the presenter.

**BasePresenter**

For now, we will define a base presenter on three characteristics:

The base presenter is associated to a view extendingBaseView , this view will be a property of the class and set in the constructor
The constructor method of the base presenter will perform the dependency injection
The base presenter will provide two optional methods, onViewCreated() and onViewDestroyed() that the view may call if needed
Because calling non final methods in the constructor is not safe, we will have to develop the finalinject() method in this class. We will see later how to do this.


**BaseActivity**

Now that base view and presenter are define, let us define a base Activity. Each Activity must implement BaseView and be associated to a BasePresenter. Each implementations of the BaseActivity will have to instantiate its BasePresenter.

Because it is possible to do it, we will also override getContext() method in order not to have to do it in each Activity.

So, when it comes to code, BaseActivity looks like this:

`
/**
 * Activity all Activity classes of rosso must extend. It provides required methods and presenter
 * instantiation and calls.
 * @param P the type of the presenter the Activity is based on
 */

abstract class BaseActivity<P : BasePresenter<BaseView>> : BaseView, AppCompatActivity() {
    protected lateinit var presenter: P
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        presenter = instantiatePresenter()
    }

    /**
     * Instantiates the presenter the Activity is based on.
     */
    protected abstract fun instantiatePresenter(): P

    override fun getContext(): Context {
        return this
    }
}
`


The onViewCreated() and onViewDestroyed() methods of the presenter are not called here because as their names suggest, they are supposed to be called at the end of view creation and destruction. That is why we will call them in final classes.
**Model**

Now that we have created base presenter and views, let us focus on the model. All is just about defining Post object as it is in the JSONPlaceholder API.

We will simply add a model package to the root package of the application in order to host the Post class:
`/**
 * Class which provides a model for post
 * @constructor Sets all properties of the post
 * @property userId the unique identifier of the author of the post
 * @property id the unique identifier of the post
 * @property title the title of the post
 * @property body the content of the post
 */
data class Post(val userId: Int, val id: Int, val title: String, val body: String)`

**Retrofit**

Now that model is done, we will have to retrieve a list of Post from the JSONPlaceholder API. Because we will use Retrofit to do so, we will add it to dependencies of the module’s build.gradle file.

We will also add Retrofit’s adapters and converters as we will use RxJava to subscribe to API calls and Moshi to parse JSON files.
`dependencies {
    // ...

    //Retrofit 2
    implementation "com.squareup.retrofit2:retrofit:2.3.0"
    implementation "com.squareup.retrofit2:adapter-rxjava2:2.3.0"
    implementation "com.squareup.retrofit2:converter-moshi:2.3.0"
}`

Let us create now a package named network in which we will place the interface PostApi in charge of retrieving posts.
`/**
 * The interface which provides methods to get result of webservices
 */
interface PostApi {
    /**
     * Get the list of the pots from the API
     */
    @GET("/posts")
    fun getPosts(): Observable<List<Post>>
}`

We will take the opportunity to create a Kotlin file named Constants.kt in a package named utils to define some constants. We will start with the base url of the JSONPlaceholder API:
`/** The base URL of the API */
const val BASE_URL: String = "https://jsonplaceholder.typicode.com"`
That’s it. We will instantiate Retrofit in the next part about Dagger 2.
Now, let us take advantage of dependency injection to let the context and Retrofit services to be injected in the presenter.

We will start by adding Dagger 2 libary dependency in the build.gradle file of the module. As Dagger 2 includes an annotation processor, we will also have to apply kotlin-apt plugin to the module:
`apply plugin: 'com.android.application'
apply plugin: 'kotlin-android'
apply plugin: 'kotlin-kapt'
apply plugin: 'kotlin-android-extensions'
 
// ...
 
dependencies {
    // ...
 
    // Dagger 2
    implementation "com.google.dagger:dagger:2.14.1"
    kapt "com.google.dagger:dagger-compiler:2.14.1"
    compileOnly "org.glassfish:javax.annotation:3.1.1"
}`

**Injecting Context**

We will have to create a module to inject the Context in the presenter. We will name this module ContextModule and will place it in a package module which is placed in a package named injection which has to be added to the root package of your application.

We will take the opportunity to also let ContextModule provide the Application instance.

Please! Please! Please! When you are dealing with Context in a module, please forget that @Singleton does exist. Just let it leave your brain for a second.
`/**
 * Module which provides all required dependencies about Context
 */
@Module
// Safe here as we are dealing with a Dagger 2 module
@Suppress("unused")
object ContextModule {
    /**
     * Provides the Context
     * @param baseView the BaseView used to provides the context
     * @return the Context to be provided
     */
    @Provides
    @JvmStatic
    internal fun provideContext(baseView: BaseView): Context {
        return baseView.getContext()
    }

    /**
     * Provides the Application Context
     * @param context Context in which the application is running
     * @return the Application Context to be provided
     */
    @Provides
    @JvmStatic
    internal fun provideApplication(context: Context): Application {
        return context.applicationContext as Application
    }
}`

**Injecting Retrofit**

We just have to create a NetworkModule class in order to provide Retrofit services. No need to add any property to the class as the network dependencies can be instantiated from scratch.

We will also make the module and provider methods Singleton as they are not associated to any Context:
`/**
 * Module which provides all required dependencies about network
 */
@Module
// Safe here as we are dealing with a Dagger 2 module
@Suppress("unused")
object NetworkModule {
    /**
     * Provides the Post service implementation.
     * @param retrofit the Retrofit object used to instantiate the service
     * @return the Post service implementation.
     */
    @Provides
    @Reusable
    @JvmStatic
    internal fun providePostApi(retrofit: Retrofit): PostApi {
        return retrofit.create(PostApi::class.java)
    }

    /**
     * Provides the Retrofit object.
     * @return the Retrofit object
     */
    @Provides
    @Reusable
    @JvmStatic
    internal fun provideRetrofitInterface(): Retrofit {
        return Retrofit.Builder()
                .baseUrl(BASE_URL)
                .addConverterFactory(MoshiConverterFactory.create())
                .addCallAdapterFactory(RxJava2CallAdapterFactory.createWithScheduler(Schedulers.io()))
                .build()
    }
}`
Now that the modules are developed we can go further to the development of the application itself.

**Post MVP**

We will add a package ui to the root package of the application, and will add a post package to the ui one in order to add views and presenters related to posts in it.

**PostView**

The post view will provide three errors:

updatePosts(posts: List<Post>) which will update the list of posts displayed in the view
showError(error: String) which will display an error message
showLoading() which will display a ProgressBar
hideLoading() which will hide the ProgressBar
So the code of the interface is:
`/**
 * Interface providing required method for a view displaying posts
 */
interface PostView : BaseView {
    /**
     * Updates the previous posts by the specified ones
     * @param posts the list of posts that will replace existing ones
     */
    fun updatePosts(posts: List<Post>)

    /**
     * Displays an error in the view
     * @param error the error to display in the view
     */
    fun showError(error: String)

    /**
     * Displays an error in the view
     * @param errorResId the resource id of the error to display in the view
     */
    fun showError(@StringRes errorResId: Int){
        this.showError(getContext().getString(errorResId))
    }

    /**
     * Displays the loading indicator of the view
     */
    fun showLoading()

    /**
     * Hides the loading indicator of the view
     */
    fun hideLoading()
}`
**Presenter Component and Injection**
In order to be able to inject the required dependencies to the PostPresenter, we will have to define a PresenterInjector interface in order to provide method to inject it. To be able to do so, first thing we have to do is to create an empty PostPresenter:
`class PostPresenter(postView: PostView) : BasePresenter<PostView>(postView) {
    override fun onViewCreated() {
        TODO("not implemented") //To change body of created functions use File | Settings | File Templates.
    }
 
    override fun onViewDestroyed() {
        TODO("not implemented") //To change body of created functions use File | Settings | File Templates.
    }
}`
Let us now add a package named component to the injection package. Once done add a PresenterInjector class which will allow us to inject dependencies from NetworkModule and ContextModule to the PostPresenter we just created:


`**
 * Component providing inject() methods for presenters.
 */
@Singleton
@Component(modules = [(ContextModule::class), (NetworkModule::class)])
interface PresenterInjector {
    /**
     * Injects required dependencies into the specified PostPresenter.
     * @param postPresenter PostPresenter in which to inject the dependencies
     */
    fun inject(postPresenter: PostPresenter)

    @Component.Builder
    interface Builder {
        fun build(): PresenterInjector

        fun networkModule(networkModule: NetworkModule): Builder
        fun contextModule(contextModule: ContextModule): Builder

        @BindsInstance
        fun baseView(baseView: BaseView): Builder
    }
}`
Now build the project in order to be able to be able to add PresenterInjector as member of the BasePresenter and perform the dependency injection in the inject() method:

`/**
 * ...
 * @property injector The injector used to inject required dependencies
 * ...
 */
abstract class BasePresenter<out V : BaseView>(protected val view: V) {
    /**
     * The inhector used to inject required dependencies
     */
    private val injector: PresenterInjector = DaggerPresenterInjector
        .builder()
        .baseView(view)
        .contextModule(ContextModule)
        .networkModule(NetworkModule)
        .build()

    // ...

    /**
     * Injects the required dependencies
     */
    private fun inject() {
        when (this) {
            is PostPresenter -> injector.inject(this)
        }
    }
}`

**PostPresenter**

Because one of the role of PostPresenter is to subscribe to API call events, we will have to add dependencies to RxJava and RxAndroid libraries in the build.gradle file of the module:

`dependencies {
    //...
 
    //Rx
    implementation "io.reactivex.rxjava2:rxjava:2.1.9"
    implementation "io.reactivex.rxjava2:rxandroid:2.0.2"
}`

What the PostPresenter will have to do is:

Right after the view is created, call the JSONPlaceholder API to retrieve the Posts
Right after the call is made, show the ProgressBar on the view
When the API call ends, hide the loader
If retrieving the posts from the API has been made without any problem, update the retrieved posts in the view
If retrieving the posts from the API has failed, show the error in the view
So the final code of PostPresenter is:
`/**
 * The Presenter that will present the Post view.
 * @param postView the Post view to be presented by the presenter
 * @property postApi the API interface implementation
 * @property context the context in which the application is running
 * @property subscription the subscription to the API call
 */
class PostPresenter(postView: PostView) : BasePresenter<PostView>(postView) {
    @Inject
    lateinit var postApi: PostApi

    private var subscription: Disposable? = null

    override fun onViewCreated() {
        loadPosts()
    }

    /**
     * Loads the posts from the API and presents them in the view when retrieved, or showss error if
     * any.
     */
    fun loadPosts() {
        view.showLoading()
        subscription = postApi
                .getPosts()
                .observeOn(AndroidSchedulers.mainThread())
                .subscribeOn(Schedulers.io())
                .doOnTerminate { view.hideLoading() }
                .subscribe(
                        { postList -> view.updatePosts(postList) },
                        { view.showError(R.string.unknown_error) }
                )
    }

    override fun onViewDestroyed() {
        subscription?.dispose()
    }
}`