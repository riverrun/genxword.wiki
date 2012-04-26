![genxword-gtk](https://github.com/riverrun/genxword/raw/master/icons/genxword-gtk.png) genxword-gtk is a version of genxword that uses a graphical user interface (gui).

## Use

* Create the word list
    * click on the **New word list** button to write a new list OR
    * click on the **Open word list** button to open an existing word list
    * [How to format the word list](https://github.com/riverrun/genxword/wiki/Word-list-file)
* Calculate the crossword
    * click on the **Create crossword** button to create the crossword
    * click on the **Create crossword** button again if you want to recalculate the crossword
    * click on the **Recalculate** button to increase the grid size and then recalculate the crossword
* Save the crossword
    * when you are happy with the crossword, click the **Save** button to save it

Before saving the crossword, you will need to decide which format you want it saved as, by clicking on the appropriate entry in the **Save options** menu, and write the name of the crossword in the box on the bottom row of the main window.

Until you save the crossword, you can go back and edit the word list more by clicking on the **New** button, even after calculating the crossword. When you save the crossword, the word list will also be saved.

If you want to choose the grid size yourself, you need to enable that option in the **Crossword** menu, and then enter the number of rows and columns you want. Make sure you that you separate these with a comma. If you enable this option after calculating the crossword, you will need to go back to the **New word list** view first, before calculating it with your chosen grid size.

You can see the help page by clicking on F1. To create your crossword, though, you will need to click on F1 again to go back to the main view.

[Keyboard shortcuts](https://github.com/riverrun/genxword/wiki/Keyboard-shortcuts)

## Example crosswords created by genxword

* [pdf versions](https://github.com/riverrun/genxword/downloads)
* [png versions and text files](https://github.com/riverrun/genxword/tree/master/examples/output)

## Dependencies

In addition to python and python-cairo (pycairo), genxword-gtk also depends on python-gobject (pygobject or python-gi).

## Python 3

Genxword-gtk is fully compatible with Python 3.