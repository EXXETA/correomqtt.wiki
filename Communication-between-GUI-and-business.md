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

At first a business service must provide a method for the real work e.g. `publish` for `PublishService`. This will look like this:

```
    public void publish() {
        LOGGER.info(getConnectionMarker(), "Start publishing to topic: {}", messageDTO.getTopic());
        callSafeOnClient(client -> client.publish(messageDTO));
    }
```

Additional it must implement the following interface with callback methods.

```
public interface BusinessService {
    void onSucceeded();
    void onCancelled();
    void onFailed(Throwable exception);
    void onRunning();
    void onScheduled();
}
```
The most important ones are `onSucceeded`, `onCancelled` and `onFailed`. Basically they are called if the work method ends and are directly related to the lifecycle methods of `javafx.concurrent.Task`. The business service does not call them itself, but if they are called it will dispatch the event to the observer. Here is an example:

```
    @Override
    public void onSucceeded() {
        LOGGER.info(getConnectionMarker(), "Publish to {} succeeded.", messageDTO.getTopic());
        PublishDispatcher.getInstance().onPublishSucceeded(connectionId, messageDTO);
    }
```
This means that the `publish` method succeeded without any problems. If an exception was thrown, `onFailed` would be called instead.

Usually dispatcher are called if those callbacks are called. But it is of course possible to add custom dispatch methods e.g. to promote a progress on a regular schedule while the task is running.

Implementation hint: There is `org.correomqtt.business.services.BaseService` to be extended by your service.

## Dispatcher

Dispatcher are singletons in business that are triggered if a relevant event occurred. Each dispatcher is related to an observer interface.
To stay with the publish example above the `onPublishSucceeded` method of `PublishDispatcher` is implemented as following:

```
    public void onPublishSucceeded(String connectionId, MessageDTO messageDTO) {
        triggerFiltered(connectionId, o -> o.onPublishSucceeded(messageDTO));
        PublishGlobalDispatcher.getInstance().onPublishSuceeded(connectionId,messageDTO);
    }
```

At first with triggerFiltered all listeners for the specific connectionOd are informed. `o` is the `PublishObserver` here.
Additional another global dispatcher is called, that will broadcast the event to all unspecific listeners.

Implementation hint: There is `org.correomqtt.business.dispatcher.BaseDispatcher` and `org.correomqtt.business.dispatcher.BaseConnectionDispatcher` that you should extend to not reinvent the wheel.

## Observer

On the other side the UI is interested in some events. So e.g. after something is published, the message will be shown in the list of published messages. In order to do this the UI controller must implement the corresponding observer interface. `PublishObserver` in our example.

Attention: Observer, dispatcher and business services have similar interfaces. Don't mix them up.

```
public class PublishViewController extends ... implements PublishObserver {

    public PublishViewController(...) {
        ...
        PublishDispatcher.getInstance().addObserver(this);
        ...
    }

    // implement PublishObserver methods
    @Override
    public void onPublishSucceeded(MessageDTO messageDTO) {
        messageDTO.setPublishStatus(PublishStatus.SUCCEEDED);
        messageListViewController.onNewMessage(MessageTransformer.dtoToProps(messageDTO));
    }

}
```
Some of the callback methods are optional. `onPublishSucceeded`, `onPublishCancelled` and `onPublishFailed` should be mandatory.

Implementation hint: Your observer should inherit one of  `org.correomqtt.business.dispatcher.BaseObserver` and `org.correomqtt.business.dispatcher.BaseConnectionObserver` depending on your dispatcher implementation.

