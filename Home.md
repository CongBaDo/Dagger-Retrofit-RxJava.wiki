Welcome to the Dagger-Retrofit-RxJava wiki!
Reference link: [https://proandroiddev.com/mvp-architecture-with-kotlin-dagger-2-retrofit-rxandroid-and-databinding-17bffe27393d](https://proandroiddev.com/mvp-architecture-with-kotlin-dagger-2-retrofit-rxandroid-and-databinding-17bffe27393d)

All the ui of our project will be based on base interfaces for views and presenters. So we will add a base package to the root package of the project.

**BaseView**
BaseView will be our view interface which must be implemented by all views of the application.

It will only provide a getContext() method in order the presenter to have access to the Context.


I prefer not to provide Singleton Context from AppInjector for two reasons :
1/ @Singleton means static reference to the Context (Why Having Global Static References to Application Contexts is Probably not the Best Idea)
2/ Having a component based on the Application class will force you to get the component from the application to the view, then from the view to the presenter.
BasePresenter
For now, we will define a base presenter on three characteristics:

The base presenter is associated to a view extendingBaseView , this view will be a property of the class and set in the constructor
The constructor method of the base presenter will perform the dependency injection
The base presenter will provide two optional methods, onViewCreated() and onViewDestroyed() that the view may call if needed
Because calling non final methods in the constructor is not safe, we will have to develop the finalinject() method in this class. We will see later how to do this.


BaseActivity
Now that base view and presenter are define, let us define a base Activity. Each Activity must implement BaseView and be associated to a BasePresenter. Each implementations of the BaseActivity will have to instantiate its BasePresenter.

Because it is possible to do it, we will also override getContext() method in order not to have to do it in each Activity.

So, when it comes to code, BaseActivity looks like this:
`/**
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
}`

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