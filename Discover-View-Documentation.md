# Discover View

The `Discover` view is the main view for eve. It is where the user is taken after they are logged in to the app to see all the events. Its view controller is the `EventsDiscoveryController`.

## Components

The `Discover` view has a few main components. It has a main view controller, called the `EventsDiscoveryController`.  The `EventsDiscoveryController` has a root navigation controller called `discoverNavVC`, which is declared in the `TabBarViewController`. The `TabBarViewController` declares separate navigation controllers for each tabbed view in the app, namely for the `Discover`, `For You`, `My Events`, and `My Profile` tabs. 

The UI components seen on the main `Discover` view are not all declared by the `EventsDiscoveryController`. Some attributes are declared by the `TabBarViewController`, some are declared by the `discoverNavVC`, and some are declared by the `EventsDiscoveryController`. This choice was made so that certain components not specific to a certain view can be reused in multiple view controllers.

### UI Components Declared by the `TabBarViewController`

The `TabBarViewController` declares the `Discover`, `For You`, `My Events`, and `My Profile` tabs found at the bottom of the `Discover` view. It does this in the `setUpViewControllers()` function by using the `makeNavVC()` helper function to create a navigation controller for each of the four tabs. It then assigns each of the navigation controllers to the `viewControllers` of the `TabBarViewController`, including the `discoverNavVC` (the root navigation controller for the `EventsDiscoveryController`).

### UI Components Declared by the `discoverNavVC`

The `discoverNavVC` sets its title and tab bar item attributes in the `makeNavVC()` function where it is created. It sets the image for the tab bar, which is found in the `Assets.xcassets` file, and its title as the `NSLocalizedString` `"discover"` (this means that the word `Discover` shown at the top of the `Discover` view is declared and set by the `discoverNavVC`). The `NSLocalizedString`'s are found in the `Localizable.strings` file.   

### UI Components Declared by the `EventsDiscoveryController`

The `EventsDiscoveryController` declares all other UI attributes of the `Discover` view. It declares a `tableView` with four sections to implement most of the rest of the `Discover` view. The four sections are the four sections seen in the `Discover` view, namely the `POPULAR`, `TODAY'S EVENTS`, `TOMORROW'S EVENTS`, and `SEE ALL >` sections. Each of these titles are set as the headers and/or footers of each section. The `SEE MORE` buttons in the first three sections and the `*updated Sundays!` text in the first section are also part of the section headers/footers. 

The `viewDidLoad()` function calls the `preloadCells()` and `setup()` helper functions. The `preloadCells()` helper function sets up all the cells with event data for each of the first three `tableView` sections, namely the `POPULAR`, `TODAY'S EVENTS`, and `TOMORROW'S EVENTS` sections. The `setup()` helper function sets up the search bar at the top of the `Discover` view, registers some views created for custom `tableView` cells (that are found in other files) to the `tableView`, and sets some layout attributes and properties for the `tableView`. 