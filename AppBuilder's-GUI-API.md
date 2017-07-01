<img src="https://user-images.githubusercontent.com/15971916/27718552-4a7b3bb8-5d55-11e7-8304-85d95feff6ab.png" align="right">

We have implemented a fun wrapper to <abbr title="a software platform for creating and delivering desktop applications">JavaFX</abbr> that gives a unified look to all of the applications in the system. You can still use <abbr title="a software platform for creating and delivering desktop applications">JavaFX</abbr> if you want, but we highly recommend using our API for GUI design.

![appbuilder2](https://user-images.githubusercontent.com/15971916/27761074-2d4b4ccc-5e5e-11e7-97a5-ca42b72a085c.gif)
---
As you can see in the above GIF, the GUI is divided into several regions. You can manipulate and link data between them, and also link data fields to sensors. You don't need to worry about the look, we will take care of it for you. You just need to use our fluent `AppBuilder` API.

The `AppBuilder` allows you to set and modify 4 regions:
- [Configurations Region](#configurations-region)<br/>A region with editable field. The application's user will use this region to pass parameters to your application.
- [Status Region](#status-region)<br/>A region with read-only fields. Here you can present information to the application's user.
- [Widgets Region](#widgets-region)<br/>A region that presents widgets that you can define. The user can add your widgets to his Dashboard.
- [Custom Region](#custom-region)<br/>A custom region in which you can add your own <abbr title="a software platform for creating and delivering desktop applications">JavaFX</abbr> `Node`. It allows you to load your own <abbr title="an XML-based user interface markup language created by Oracle Corporation for defining the user interface of a JavaFX application">FXML</abbr>.

Any region that you leave empty, will not be previewed to the user.

Here is a look on the functionality the `AppBuilder` gives you:

![appbuilderfull](https://user-images.githubusercontent.com/15971916/27761392-ab49fa92-5e63-11e7-8b07-2afc716e96a9.gif)
---
## Linking Data to Fields with the `GuiBinderObject`

---
## Configurations Region
## Status Region
## Widgets Region
## Custom Region
