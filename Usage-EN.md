# How to use File-Engine
## 1. By default Ctrl + Alt + K calls out the search menu, which can be changed in the settings.   
## 2. Press Ctrl + Enter to open the folder where the corresponding file is located, Shift + Enter to run in administrator mode, Alt + Enter to copy the file path.   
## 3. Add ":full" in the search box to match the whole word, ":D" to search only the folder (Directory), ":F" to search only the file (File), you can combine, different rules please use ";" On, not case sensitive.   
	Example 1: "test:f" ----> Only files containing "test" ("TEST" "Test" "TEst" ...).
	Example 2: "test: d" ----> A directory containing only "test" ("TEST" "Test" "TEst" ...).
	Example 3: "test: full" ---> A file or directory named "test" ("TEST" "Test" "TEst"...)
	Example 4: "test: case" ---> The file or directory that contains "test".
	Example 5: "test: f; full" ---> Only the file named "test" ("TEST" "Test" "TEst" ...).
	Example 6: "test: d; case; full" ---> Only the directory with the name "test".
![8PZ3S1.png](https://s1.ax1x.com/2020/06/26/NrTznJ.png)
## 4. Type: update in the search box to force the index to be recreated, type: version to view the version, type: clearbin to empty the recycle bin, and type: help to get help.   
## 5. Support custom commands, quickly open the software, support custom command functions, you can customize the command logo, just enter ": your logo" in the search box to quickly start your software (or folder, or even batch files sure)。   
	Example: ":test" ---> Start the command labeled "test"
![8PCZp8.png](https://s1.ax1x.com/2020/06/26/NrTvX4.png)
## 6. The cache keeps frequently used files.   
## 7. Ignore the folder function (the search efficiency is too low can be added appropriately).   
## 8. Set a priority search folder, where frequently used files can be placed.   
## 9. Support multiple keyword search, more accurate, please use ";" to separate different keywords. Support multiple keyword search, more accurate, please use ";" to separate different keywords.   
	Example: "test:f;full;case" ---> A file named test.
## 10.Support docking above the explorer
![yanshi.gif](https://raw.githubusercontent.com/XUANXUQAQ/File-Engine/master/%E6%BC%94%E7%A4%BAExplorer%20attach.gif)