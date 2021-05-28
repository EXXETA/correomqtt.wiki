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