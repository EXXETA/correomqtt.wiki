# Concept
Basically the GUI uses `Task`s from the `javafx.concurrent` package. So the Application Thread will spawn a `Task` for each work that was triggered in the UI and needs to be done in business. This `Task` (as no JavaFX in business is allowed) will use a `BusinessService` in the business layer to delegate the work. The `BusinessService` interface provides the lifecycle for the work so the UI is able to keep track on progress, result and errors.

```
          |---------------- GUI ----------------|------------------ Business --------------------|

            +-------------+     +------------+     +-----------------+
   Work --> | TaskFactory | --> | GuiService | --> | BusinessService | --> Doing the real stuff     
            +-------------+     +------------+     +-----------------+
                                                           |
                                                           V
            +----------+         Result / Error      +------------+      
     UI <-- | Observer | <-------------------------- | Dispatcher |
            +----------+                             +------------+

```

## TaskFactory and GuiService

The `org.correomqtt.gui.business.TaskFactory` holds a bunch of all available core tasks, that can be called from the UI. E.g. `publish` or `subscribe`.

Such a method will look like this:

```
    public static void publish(String connectionId, MessagePropertiesDTO messagePropertiesDTO) {
        new GuiService<>(new PublishService(connectionId,
                                            MessageTransformer.propsToDTO(messagePropertiesDTO)),
                         PublishService::publish).start();
    }
```

What happens here? Basically a business service `PublishService` is wrapped in a `GuiService`. The `GuiService` will take care that the `PublishService` won't run in the main application thread and blocks the UI. The first argument is the business service itself and the second argument is the method reference to start the work.

## Business Service

A business service has the following interface for callback methods. But of course the most important functionality of a business service is the method that starts the work e.g. `publish` for `PublishService`.

```
public interface BusinessService {
    void onSucceeded();
    void onCancelled();
    void onFailed(Throwable exception);
    void onRunning();
    void onScheduled();
}
```
The most important ones are `onSucceeded`, `onCancelled` and `onFailed`. Basically they are called if the work method ends and are directly related to the lifecycle methods of `javafx.concurrent.Task`.


