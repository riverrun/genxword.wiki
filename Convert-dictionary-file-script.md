The **convert_dict.sh** script can help to make large dictionary files more usable with genxword.

It makes sure that the first word of each line contains only alphabetic characters, removes duplicate words, and deletes words that are less than 3 letters long or more than 11 letters long. It creates a new file ending with '.new'.

This script is not installed by default. If you want to install it, change to the directory where the script is located and run the following command:

    sudo cp convert_dict.sh /usr/local/bin/

To run the script, you need to write the name of the file you want converted:

    convert_dict.sh name_of_file