**Memento**- is a pattern that provides the ability to restore an object to its previous state. The memento pattern is implemented with three objects: the originator, a caretaker and a memento. Memento contains state of an object to be restored. Originator creates and stores states in Memento objects and Caretaker object is responsible to restore object state from Memento.  _IEditableObject_ (behavioral pattern)

**Facade**-   a facade is an object that serves as a front-facing interface masking more complex underlying or structural code. This pattern provides a simpler interface to the client, improve the readability and usability. _iAdmin_ (structural pattern)

**Observer**- maintains a list of its dependents, called observers, and notifies them automatically of any state changes, usually by calling one of their methods. The observer pattern is also a key part in the MVVM architectural pattern.
_INotifyPropertyChanged_ (behavioral pattern)
