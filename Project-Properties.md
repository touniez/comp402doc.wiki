<div class="formalpara-title">

**Project Root**

</div>

The project root specifies the directory that corresponds to the default
package of the project. All project files should be located in this
directory or one of its subdirectories.

<div class="formalpara-title">

**Build Directory**

</div>

The project facility allows the user to set a build directory where
class files will be compiled. This gives the user the ability to
separate source and class files. This setting is required for the "Clean
Build Directory" and "Create Jar from Project" features to work
correctly.

To clean the build directory, open the Project Menu and click "Clean
Build Directory." This will remove all .class files and empty
directories in the build directory.

<div class="formalpara-title">

**Working Directory**

</div>

The working directory corresponds to "current" directory of the project,
i.e. `new
              File(".")` or `System.getProperty("user.dir")`.

<div class="formalpara-title">

**Main Class**

</div>

The project facility allows the user to specify a "Main Class" for your
project. When the "Run Project" button is pressed or the "Run Main Class
of Project" is then selected in the Project menu, the main method of the
"Main Class" specified will be executed. If no "Main Class" is
specified, the "Run Main Document of Project" item will not be
available, and the "Run Project" button is replaced by the "Run" button
that runs the main method of the current document. The "Main Class" may
be specified as a file, using the file selection dialog, or as a fully
qualified class name entered directly into the field. Note that to run
inner classes, the name must be entered directly.

<div class="formalpara-title">

**Extra Classpath**

</div>

In the "Extra Classpath" area, you may add additional directories or jar
files to the project's classpath.
