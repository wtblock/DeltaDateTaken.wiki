# Command Line Parameters
There are some rules for passing arguments to a command line program which are outlined below:

* Arguments are delimited by white space, which is either a space or a tab.

* The caret character (^) is not recognized as an escape character or delimiter. The character is handled completely by the command-line parser in the operating system before being passed to the program.

* A string surrounded by double quotation marks ("string") is interpreted as a **single argument**, regardless of white space contained within. Pathnames with spaces need to be enclosed in double quotes: **"c:\temp\camera roll\some.jpg"** is a single parameter in spite of the space between "camera" and "roll".

* A double quotation mark preceded by a backslash (\\") is interpreted as a literal double quotation mark character (") which is referred to as an escape sequence to allow a double quote to be embedded in an argument. If the pathname ends in a backslash, the correct syntax for that pathname is **"c:\temp\camera roll\\\\"** where the double backslash is to avoid interpreting the **\\"** as a literal double quote.

* Backslashes are interpreted literally, unless they immediately precede a double quotation mark.

* If an even number of backslashes is followed by a double quotation mark, one backslash is placed in the argument for every pair of backslashes, and the double quotation mark is interpreted as a string delimiter.

* If an odd number of backslashes is followed by a double quotation mark, one backslash is placed in the argument for every pair of backslashes, and the double quotation mark is "escaped" by the remaining backslash, causing a literal double quotation mark (") to be placed in the argument.

While this all seems complicated, it is only needed when passing in pathnames with spaces for the applications documented on these pages. In my examples, I avoid the issue completely by changing the console's path to the path I am interested in and replacing the pathname with a period which means use the console's current directory.

***
