### Architecture & Design Questions

#### 1. How did you structure your project and why?
* Project is structured as features. Where each feature has the following:
    * Model - To convert pure classes to/from json.
    * Api - For calling external HTTP RESTFul apis.
    * Dao (Data Access Object) - For storing and retrieving data in a database.
    * Repo (Repository) - Orchestrating between Api and Dao.
    * Controller - Entrypoint for routes.

#### 2. How did you separate:
* Business logic:
    * Logic for the application features can be found in the controller, other concerns like storage and networking are handled separately.
* API integration:
    * Created API classes that has an http client, each endpoint or domain can have its own api class, separate from other logic.
* Presentation/UI code:
    * Running the UI behind templating engine. Also driven by HTML and JS.

#### 3. If this system needed to support multiple courier providers, how would you design it?
* I would still approach it the same way, the only differece would be the API endpoints, each courier can have its own endpoints but the UI and logic should be the same.

#### 4. How would you modify your architecture to support future API changes with minimal code impact?
* The current structure allows for any future modification without affecting other features.

#### 5. Which design patterns (if any) did you apply and why?
* The application follow MVC, however I did add extra layers to separate resposibilities, the repository and dao is one of them.

#### 6. How could this project be refactored into a more modular or MVC-style structure?
* The project already follows the modular design approach with an MVC-style structure.