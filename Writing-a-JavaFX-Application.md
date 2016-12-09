# JavaFX

JavaFX is the swing replacement as the standard java GUI library. It replaces its predecessor, whcih was written 20 years ago, and brings many new features. The purpose of this page is to introduce the library, its features and give the reader a complete overview. This is, by no means, a comprehensive guide, but rather a small tutorial to introduce the library. For a more in-depth guide, see the official _[Getting Started](http://docs.oracle.com/javafx/2/get_started/jfxpub-get_started.htm)_ tutorial by _Oracle_.

For a non proffesional tutorial, but good enough to understand the library, you can use this [youtube tutorial](https://www.youtube.com/watch?v=FLkOX4Eez6o&list=PL6gx4Cwl9DGBzfXLWLSYVy8EbTdpGbUIG) - the first 30 videos show the different containers and controls, while the last videos show how to work with FXML and the [Scene Builder](http://www.oracle.com/technetwork/java/javase/downloads/javafxscenebuilder-info-2157684.html).

# Installation

As of JDK 8, the JavaFX library is included in the official JDK. However, when installing java using the _apt-get_ command, some issues might rise. To install the JavaFX library in such cases, run the following command in the terminal:

`sudo apt-get install openjfx`

# Two Approaches For Writing JavaFX Applications

There are two main ways to build a JavaFX application:

* Using pure java code - this method is similar to developing Swing applications, in the sense that the application's design and logic are written in the code.
* Using FXML (an XML variation) to write the design, and java code to write the logic - this method decouples the design from the logic. Because of the nature of GUIs (which are usually represented as a tree node), the XML format is suitable for designing the GUI. Event handling (such as pressing buttons, selecting items in combo-boxes, etc...) is done by code and represents the logic of the application. We will be using this method in this wiki.

There are several advantages to using the second approach:

* Decoupling design from logic.
* Easier design by using a markup language (XML) more suitable for hierarchical design (instead of writing design in Java).
* Programs that allow the user to design the GUI are available. One of the most popular ones, which is mainated by Oracle, is called the [Scene Builder](http://www.oracle.com/technetwork/java/javase/downloads/javafxscenebuilder-info-2157684.html). One of the many advantages of this program, is that it outputs an FXML file for the designed application.

## Writing a Pure Java JavaFX Application

For a quick tutorial on how to write a JavaFX application using only java code, please go [here](http://docs.oracle.com/javafx/2/get_started/hello_world.htm).

## Writing JavaFX Application Using FXML

For a quick tutorial on how to write a JavaFX application using FXML files, please go [here](http://docs.oracle.com/javafx/2/get_started/fxml_tutorial.htm).