The word list file can either contain words and clues, or just words (you can write the clues, or just use the word bank, later). Each word and clue, or word, needs to be on a separate line.

If the word list file contains words and clues, each word should be separated from the clue with a space.

In the following example, the first word of each line (coconut, third and excalibur) is the **word**, and the rest of the line is the **clue**.

    coconut A fruit that possibly migrates.
    third 'The ______________ Test Match', a film by Pasolini.
    excalibur The sword that a moistened bint lobbed at Arthur.

Some example word list files are in the [examples](https://github.com/riverrun/genxword/tree/master/examples/word_lists) directory. If you want to use a dictionary file,
you can use the [convert_dict.sh](https://github.com/riverrun/genxword/wiki/Convert-dictionary-file-script) script to make the text file compatible with genxword.