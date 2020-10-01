# Analyse how to integrate user code
To execute the player code we have multiple solutions,
- create a file with required a specific class
- create a file and eval in the code

During the game we want to click on button to execute the code of the beginner devellopper.
We want to learn to use `def`, `if`, `while`, `for` and variables.

The best way to not restrain user is to use eval(), because he can create class, use custom methods and use external variables while not needing to require() other scripts from the file.

# Application crash after exit on Windows
Currently, the project use Ruby 2.6.5 and when we use a file dialog to ask  
to save or open maps, the librairy tk open a thread to create different file  
dialog.  
When we close the file dialog, tk doesn't close the thread, it's a bug of the librairy.  
  
To fix the bug, we have to use newer ruby versions, but we decided to keep the version 2.6.5  
because actually all gem not are compatible with the current newer version (2.7.1).  