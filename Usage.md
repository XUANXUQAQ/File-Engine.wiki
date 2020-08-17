# How to use File-Engine
## [Read English Version](https://github.com/XUANXUQAQ/File-Engine/wiki/Usage-EN)
## 1. 默认Ctrl + Alt + K 呼出搜索菜单，可以在设置中更改。   
## 2. 按下Ctrl + Enter可以打开对应文件所在的文件夹, Shift + Enter以管理员方式运行，Alt + Enter复制文件路径。   
## 3. 在搜索框中加入 “:full” 为全字匹配，":D"为只搜索文件夹(Directory)，“:F”只搜索文件(File)，可以进行组合，不同规则请用“；”隔开，不区分大小写。   
	示例1：“test：f” ---->  仅包含“ test”（“TEST” “Test” “TEst” ...）的文件。
	示例2：“test：d” ---->  仅包含“ test”（“TEST” “Test” “TEst” ...）的目录。
	示例3：“test：full” --->  名称为“ test”（“TEST” “Test” “TEst” ...）的文件或目录。
	示例4：“test：case” --->  包含“ test”的文件或目录。
	示例5：“test：f; full” --->  仅名称为“ test”（“TEST” “Test” “TEst” ...）的文件。
	示例6：“test：d; case;full” --->  仅名称为“test”的目录。
![8PZ3S1.png](https://s1.ax1x.com/2020/06/26/NrTznJ.png)
## 4. 在搜索框中输入:update强制重新创建索引，输入:version查看版本，输入:clearbin清空回收站，输入:help获取帮助。   
## 5. 支持自定义命令，快捷打开软件支持自定义命令功能，可以自定义命令标识，只需要在搜索框中输入 “：你的标识” 即可快速启动你的软件（或者文件夹，甚至批处理文件也可以哦）。   
	示例：“:test”  --->  启动标识为"test"的命令
![8PCZp8.png](https://s1.ax1x.com/2020/06/26/NrTvX4.png)
## 6. 缓存保存常用文件。   
## 7. 忽略文件夹功能(搜索效率过低可适当添加)。   
## 8. 设置优先搜索文件夹，常用的文件可以放入其中。   
## 9. 支持多个关键字搜索，更加准确，不同关键字请用 ";" 隔开"。   
	示例：“test:f;full;case”  --->  名称为test的文件。
## 10.支持在资源管理器上方停靠
![yanshi.gif](https://raw.githubusercontent.com/XUANXUQAQ/File-Engine/master/%E6%BC%94%E7%A4%BAExplorer%20attach.gif)