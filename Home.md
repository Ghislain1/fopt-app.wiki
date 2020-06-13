# Findings
## Mitwirken an einem Projekt
1. [Ref](https://git-scm.com/book/de/v2/GitHub-Mitwirken-an-einem-Projekt)
2. Forken von Projekten
3. Anlegen eines Pull-Requests
4. Iteration eines Pull-Requests
5. Erweiterte Pull-Requests
6. Ihr öffentliches GitHub-Repository aktuell halten

## GitHub - Ein Projekt betreuen
1. Ein neues Repository erstellen
2. Hinzufügen von Mitwirkenden - Settings
3. [Ref](https://git-scm.com/book/de/v2/GitHub-Ein-Projekt-betreuen)

## How do I add the **javax.servlet** package to a project?
1. Right click your project folder, select Properties at the bottom of the context menu.
Select "Java Build Path"
1. Click Libraries" tab
1. Click "Add Library..." button on right (about halfway down)
1. Select "Server Runtime" click "Next"
1. Select your Tomcat version from the list
1. Click Finish
What? No Tomcat version is listed even though you have it installed via homebrew??

## No Tomcat version is listed even though you have it installed ??
1. Switch to the Java EE perspective (top right)
1. In the "Window" menu select "Show View" -> "Servers"
1. In the Servers tab (typically at bottom) right click and select "New > Server"
1. Add the path to the homebrew tomcat installation in the dialog/wizard (something like: /usr/local/../tomcat/7.0.14)
