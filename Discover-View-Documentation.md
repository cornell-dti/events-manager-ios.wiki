# Discover View
The `Discover` view is the main view controller for eve. It is where the user is taken after they are logged in to the app to see all the events.

## Components
The `Discover` view has a few main components. It has a main view controller, called the `EventsDiscoveryController`.  The `EventsDiscoveryController` has a root navigation controller called `discoverNavVC`, which is declared in the `TabBarViewController`. This `TabBarViewController` declares separate navigation controllers for each tabbed view in the app, namely for the `Discover`, `For You`, `My Events`, and `My Profile` tabs. The root view controller of the `discoverNavVC` is the `EventsDiscoveryController`. However, some attributes seen on the main `Discover` view are not all declared by the `EventsDiscoveryController`. Some attributes are declared by the `TabBarViewController`, some are declared by the `discoverNavVC` and some are declared by the `EventsDiscoveryController`. This choice was made so that certain components not specific to a certain view can be reused in multiple view controllers.

### Components Declared by the `TabBarViewController`

### Components Declared by the `discoverNavVC`

### Components Declared by the `EventsDiscoveryController`