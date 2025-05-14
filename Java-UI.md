# Java UI

***
This is a work in progress.
***

### JFrame: Creating the Window

JFrame is the main window where the application takes place. It has to be set to "visible" in order to be shown to the player.

It can be created like this:

`JFrame frame = new JFrame();`

`frame.setVisible(true);`

Everything that is created has to be put into the frame.

This can be done with:

`frame.add(COMPONENT);`, where COMPONENT is an instance of one of the below classes (JLabel, JButton, and more)

### JLabel: Creating Text

JLabel is how we can add text to the screen. Like with the JFrame, it can be created as an instance of a class:

`JLabel label = new JLabel("TEXT HERE");`, where "TEXT HERE" can be any String that will be displayed.

### JButton: Creating a button

JButton is a simple button. It can be created so that something happens when it is pressed.

It is created like this:

`JButton button = new JButton("TEXT HERE");`, with "TEXT HERE" being any String (like with JLabel).

### ImageIcon: Creating Images

ImageIcon is the implementation of an image in Java UI. It can be created with the following:

`ImageIcon image = new ImageIcon("PATH");`, where "PATH" is a String that represents a file path to the image.
Example: `./imgs/die_image_one.png` would create an image from the file die_image_one.png in the imgs/ directory.