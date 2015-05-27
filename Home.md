

Code Explorer Lite v.0.1

![Version 0.1](https://lh4.googleusercontent.com/-JGFnkDDWTeU/VWV9YW02cZI/AAAAAAAAR_g/kV8gjawDsME/w635-h398-no/Code%2BExplorer%2BLite%2Bv.0.1%2B27.05.2015%2B111428.bmp)

Working on a new project can be difficult. You have to find out how it works. You are bored of bad architecture, outdated documentation, workarounds.
It is the time to find the truth!

1) A new project named "LoggingSystem" will be added to your solution. 
2) In all other projects a referince to the loggong System will be automaticaly added.
3) In every method in your project code will be inserted a line of additional code that will write to the log file information about the function beeing executed.
This line starts with: /*LoggingSystem to be removed from production code*/ just to remind you that it is not part of the production code. It is recomanded to work on a copy of your project to keep your original safe.
4) A folder called "Logs" will be added to drive C: if not exist. There will be stored the log files.
4) Now you can compile and start your project. Some code might have some errors and you have to delete the inserted lines from static methods, structures or other missplaced occurences.
5) Clean your logging file before the action you realy want to log
6) Perform the specific action (use your application)
7) Analize the log
8) View the analized files