In classic MVC pattern, the view (via ui elements) sends messages to the controller.

The controller than updates the model via business logic.

The model in turn fires change events that the view receives, and uses them update its display.

This is really popular where the UI runs on a separate thread. 