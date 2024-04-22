The Definitions Pane is the main window of DrJava, displaying the
currently active source file. As you edit files in this window, DrJava
helps out with several useful features.

<div class="formalpara-title">

**Syntax Coloring**

</div>

DrJava colors special types of text differently to help make the
structure of the program more apparent. Comments appear in green, while
Java keywords and types appear in blue. Strings are colored red and
characters are colored magenta, with all other text colored black. These
colors are all configurable (see [Configuring DrJava](#configuration)).

One notable difference between syntax coloring in DrJava and other
common editors (such as Emacs) is that DrJava uses *fully correct*
coloring as the document is edited. For example, simply typing the
beginning of a block comment ("/\*") will immediately update the
coloring of the entire document, unlike some other editors which will
only update the color of a line when that line is edited. Having an
accurate view of the program is an important aspect of understanding its
structure.

<div class="formalpara-title">