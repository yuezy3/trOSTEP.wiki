###Welcome to the trOSTEP wiki!

***

#Introduction
Thank you for reading this wiki. I will introduce some
basic informations about my project's structure here.
If you are interested in my project, 
please [star or fork](https://github.com/yuezy3/trOSTEP) it.

#Directory structure
As the name suggested, *main.tex* are main file of the tex files,
and it is the compilation point of this project. All other tex files
will be included in some point in this file.

At *OSTEPcommon.sty* all packages that this project employed are here.
Particularly, some new commands and new environments I wrote are here.
When you contribute to this project please obey the 
[usage](usage of *OSTEPcommon.sty*) of those command.
For more information about those commands and environments please
check here

*allbook.bib* contains all the bibliography database of this book.
As we are not have all bib data, this file only have few entries,
and used for testing the reference part of this book. You can use
[JabRef](www.jabref.org/) to import this file and add more entries
if you like.

**tex** folder are the concrete materials of this translation. 
Each part of original book should be translated and put in here.
Every chapters goes to its own directory except for *title.tex*, 
which I haven't done yet thus not included in *main.tex*. 
If you have some great ideal about how to make cover page more
beautiful pleas feel free to edit it.
Each chapter's translated file and figures or tables related
go to each folder on **tex**. *main.tex* will include those flles.

#usage of *OSTEPcommon.sty*
*OSTEPcommon.sty* are important for the whole project.
Almost every package it use, every new command and other stuff that
this project employed goes here. **PLEASE DO NOT EDIT IT** unless you
have adequate reasons.
Now come the every stuff that you should pay attention:
* **\citeholder** Every citation you make should use this command 
  Don't use *\cite* command anymore.
* **\mkidx** When you try to make a index, use this command.
  Don't use *\index* command.
* **mycrux environment** This environment meant to make box that contains 
  text in CRUX. CRUX are a pieces of text that occur on book with 
  particular appearance. Please Don't Try to customize appearance
  of CRUX by your own.
* **mydlg environment** This environment should surround chapter which are all
  dialogue.
All the example of those command and environment can be found at Foreword
, Chapter 1 and Chapter 2.


#Afterword
If you don't sure how to achieve a particular style about partial of this book,
Please refer to First three chapters. Any question after that please contact me.








