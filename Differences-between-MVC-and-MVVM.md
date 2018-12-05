In both patterns the Model represents a collection of classes that explains the business logic and the View represents the user interface components (XAML in this project).

The controller take the user's input and figure out what to do with it.

In MVVM the controller is partly replaced with a ViewModel. The ViewModel provides a set of interfaces, each of which represents a UI component in the View. We use a technique called “binding” to connect UI components to ViewModel interfaces. We write presentational things such as converting Date to String in the ViewModel instead of the View.

In MVC the view knows about the controller, the controller knows the model. In MVVM the view does not need to know about any other layer in the architecture.