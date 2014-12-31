[**Home**](Home) > **Roadmap**

# Current focus: 0.3.x

The 0.3.x releases will update Express to version 4, and include a React powered Admin UI.

The first 0.3.0 version will simply replace the Jade (server-side) form rendering with React (client-side) rendering, and clean up a lot of the Admin UI code which has grown a bit wild over time as more features have been added.

Shortly after, the list screen and filters will also be rewritten in React, and powered by a new List API.

Creating and Deleting items will also be migrated to React and powered by the new List API. The form for creating items will probably be changed into a dialog so it can be invoked from other areas in the Admin UI (designs for this are still draft).

After both those prerequisites are complete, we'll build a new framework to run the entire Admin UI as a single page app, probably with react-router for the UI nesting and routing.

Finally, we'll restructure the Admin UI to allow customisation of both the stylesheets and the React components that create it.

By the time we're done, we'll have:

* A browserify build process that builds dynamically based on your Schema definitions
* The ability to hook your own Javascript files into the browserify build process
* The same for the LESS stylesheets
* The ability to configure Fields to use custom components for rendering
* The ability to configure Lists to use custom components for rendering (which may compose forms from existing field components or be entirely custom)
* The ability to customise or override other common UI elements, such as the home page / navigation components.