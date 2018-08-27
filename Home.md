## Anatomy of a Play application
This application is built on the Play web application framework.  Play provides clear mechanisms for implementing a RESTful
web tier, on top of a reactive-streams based non-blocking IO layer.

Starting with the request, `POST http://localhost:9000/api/translate`: this is mapped in the file `conf/routes` to the
controller component reposnsible for handling the call:
```
POST /api/translate controllers.ApiController(apiKey: String)
```
Note that the package `controllers` and class name `ApiController` are merely conventions, the developer is free to choose 
names that reflect the purpose of the interface.

The controller itself implements the `AbstractController`, wired-up with any components or services it needs, here, the
Akka `ActorSystem` (used for asynchronous process), the `TranslationService` that will be used to implement the interface,
and a bag of controller utilities, such as body parsers (including, Json parser) and i18n resources.
```scala
class ApiController @Inject()(implicit system: ActorSystem,
        translationService: TranslationService,
        components: ControllerComponents) extends AbstractController(components)
```

In this class is the method to handle the REST request. `Action` is a builder that constructs the logic to handle the request,
parsing the POST'd body into Json and invoking the user's handling code (supplied with the `request` object by the body parser:

```scala
def translate(apiKey: String): Action[JsValue] = Action.async(parse.json) { request =>
    ...
}
```
This method uses the `async` method of the Action builder, specifying that the action should return a `Future` that
asynchronously resolves to the calls result.

The body of the action in this example first checks that the provided API key is valid (a simple literal value in this
sample code), and then validates & converts the Json request body into the apporiate domain object.  This serves two 
purposes: check that the provided request is a valid one (and guarding against certain attacks, such as SQL injection),
and introducing meaningful domain terminology.  From here on, the `TranslationRequest` represents the work to be done, 
freeing the code that will actually do the translation from knowing anythiong about Json or the nature of the REST call:
the same object could have alternatively been constructed from query parameters.
```scala
 apiKey match {
  case key if key.trim == expectKey =>
    request.body.validate[TranslationRequest]
```
The knowledge of how to convert the Json object to the domain object has been provided by the `import conversions.Converters._` statement at the top of the class: this wild-card import brings the set of *implicit* converter methods into scope (see [Implicits](Implicits) for more information about how this magic works.  

Once the request is validated, it is handed-off to the service reponsible for managing translations, `TranslationService`,
which had been injected into the controller when the system was started, by the Guice dependancy injection framework
```scala
   translationService.translate(translationRequest) map {
     case Some(response) =>
       Ok(Json.toJson(response))
     case None =>
       NotFound
   }
```
The `translate` method itself is asynchronous and returns the result of carrying out the request as a 
`Future[Option[TranslationResponse]]`, meaning that to return the appropriate HTTP response, this result value must be
mapped-over (effectively, given a call-back to invoke when the future has completed and the result is available) and 
matched to see if a result was in fact created (`Some`), or `None`.  If a result was returned, it is rendered as Json,
and provided as the body of an Ok (200) result.
