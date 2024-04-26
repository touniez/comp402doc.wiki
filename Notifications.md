Configures how often DrJava notifies you for certain events. The
notifications in this section can all be suppressed by clicking on a "Do
not show this message again" checkbox (or similar) on the notification
itself.

Prompt Before Quit (`quit.prompt =
             true`)  
Whether to display a confirmation message before DrJava quits.

Prompt Before Resetting Interactions Pane (`interactions.reset.prompt = true`)  
Whether to display a confirmation message before resetting the
Interactions Pane.

Prompt if Interactions Pane Exits Unexpectedly (`interactions.exit.prompt = true`)  
Whether to display a message if the Interactions Pane is exited without
the Reset button being clicked.

Prompt for Javadoc Destination (`javadoc.prompt.for.destination = true`)  
Whether to always display the destination selection dialog when starting
Javadoc.

Prompt Before Cleaning Build Directory (`prompt.before.clean = true`)  
Whether to display a confirmation message before cleaning the build
directory of a project.

Automatically Save Before Compiling (`save.before.compile = false`)  
Whether to automatically save all files each time a Compile command is
chosen.

Automatically Compile Before Testing (`compile.before.junit = false`)  
Whether to automatically compile before running JUnit tests.

Automatically Save Before Generating Javadoc (`save.before.javadoc = false`)  
Whether to automatically save all files each time a Javadoc command is
chosen.

Warn on Breakpoint Out of Sync (`warn.breakpoint.out.of.sync = true`)  
Whether to warn if setting a breakpoint in a source file that is not in
sync with its class file.

Warn if Debugging Modified File (`warn.debug.modified.file = true`)  
Whether to warn if using the debugger on a file which has been modified
since its last save.

Warn to Restart to Change Look and Feel (`warn.change.laf = true`)  
Whether to warn that changes to the Look and Feel do not take effect
until after a restart.

Warn if File's Path Contains a '#' Symbol (`warn.path.contains.pound = true`)  
Whether DrJava should warn the user if the file being saved has a path
that contains a '#' symbol. Users cannot use such files in the
Interactions Pane because of a bug in Java.

Show a notification window when the first DrJava error occurs (`dialog.drjava.error.popup.enabled =
                    true`)  
Whether to show a popup dialog when the first internal DrJava error
occurs. If this option is not selected, DrJava will try to continue
quietly and only display the "DrJava Errors" button (See [DrJava
Errors](#drjava-errors)).

Warn if Compiz Detected (`warn.if.compiz =
                    true`)  
Whether DrJava should warn the user if Compiz is detected (see [Compiz
Detected](#other-dialogs-compiz) dialog). DrJava suffers from an
incompatibility between the Linux window manager Compiz and Oracle's
Swing Java GUI library. We, the developers of DrJava, cannot do anything
to fix this problem. We hope that future versions of Java and Compiz
will address the incompatibility. In the meantime, we recommend that you
disable Compiz if you experience problems. We also suggest that you use
the latest versions of Compiz and Java, so you can benefit from possible
bug fixes made by Oracle and the Compiz developers. For more
information, see <http://drjava.org/compiz/>.

Delete language level class files (`delete.ll.class.files = always`)  
Whether Drjava should delete class files generated from Language Level
source files (.dj0, .dj1, and .dj2) before compilation. This may be
necessary to avoid problems with the Language Level facility. Selecting
"always" will do this automatically without involving the user.
Selecting "ask me" will display a notification window and let the user
decide. Selecting "never" will not delete class files nor ask the user
to do so.

Check for new versions (`new.version.notification = stable and beta versions
                    only`)  
Whether Drjava should check if a newer version of DrJava exists. Setting
this to "none (disabled)" will not check for newer versions. The other
setting select what kind of versions will be considered, ranging from
"stable versions only" to "weekly experimental builds".

Days between new version check (`new.version.notification.days = 7`)  
How many days have to pass before DrJava will look for a new version
again. By default, DrJava will check every seven days..