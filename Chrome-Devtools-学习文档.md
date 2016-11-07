
## 快捷键

1. 打开开发者工具：
 - Ctrl + Shift + I ( 或在 Mac 上使用 Cmd + Opt+ I)
 - Ctrl + Shift + J ( 或在 Mac 上使用 Cmd + Opt + J) 打开开发者工具同时集中焦点于控制台
 - Ctrl + Shift + C (或在 Mac 上使用 Cmd + Shift + C) 在审查模式下打开开发者工具或是在开发者工具已经打开的情况下开启查阅选项
2. 在八个主要的工具间切换：
 - Cmd + [ 和 Cmd + ] 
3. 快速定位某个文件：
 - cmd + o
4. 在文件中搜索关键字符：
 - cmd + F


## Snippets
   Snippets位于sources下：     
- 从文件列表中选择一个 Snippets 文件，然后在你的右侧的编辑器中打开。这里你可以写或者粘贴任何 JavaScript 代码（换句话说就是你的 Snippet），包括函数和表达式。      
- 右键点击“run”在console控制台查看效果：       
![](http://wiki.jikexueyuan.com/project/chrome-devtools/images/authoring&development-snippets_run.png)    
     
- 如果你想在控制台中，执行 snippet 的一些特殊行中的代码，你可以在编辑器中选中这些代码，然后右键，选择 "Evaluate in Console" 选项来进行执行。键盘上的快捷键是 Ctrl + Shift + E。      
![](http://wiki.jikexueyuan.com/project/chrome-devtools/images/authoring&development-snippets_evaluate.png)     


## Console 控制台
#### 清除历史信息：   
- 在控制台中右键或者按住 Ctrl 点击然后从上下文菜单中选择 Clear Console；
- shell 提示符中输入 clear() 命令行 API；
- 在 Javascript 中执行 console.clear() 调用控制台 API；
- 使用键盘快捷键 Cmd + K,^ + L(Mac)Ctrl + L（ Linux 和 Windows ）。
 
#### 错误和警告
- 错误和警告就跟一般的日志信息的显示一样。不同的地方在于 error() 和 warn() 通过它们自己样式来吸引注意力。console.error() 方法展示的是一个红色的图标并且伴有红色的信息文字。console.warn() 方法展示的是黄色的图标和黄色的信息文字；
- **使用 error() 方法：**    
`function connectToServer() {`
    `console.error("Error: %s (%i)", "Server is  not responding",500);`
`}`
`connectToServer();`   
![](http://wiki.jikexueyuan.com/project/chrome-devtools/images/using-the-console-error-server-not-resp.png)     
   
- **使用warn()方法：**
`if(a.childNodes.length < 3 ) {`
    `console.warn('Warning! Too few nodes (%d)', a.childNodes.length);`
`}`    
![](http://wiki.jikexueyuan.com/project/chrome-devtools/images/using-the-console-warning-too-few-nodes.png)    

- **console.table()方法：**       
代码示例：   
`console.table([{a:1, b:2, c:3}, {a:"foo", b:false, c:undefined}]);`    
`console.table([[1,2,3], [2,3,4]]);`      
![](http://wiki.jikexueyuan.com/project/chrome-devtools/images/using-the-console-table-arrays.png)    
- **使用 CSS 样式来更改控制台输出形式 ：**         
** %c:**	通过第二个参数来申请一个 CSS 风格的输出字符串     
代码示例：                
`console.log("%cThis will be formatted with large, blue text", "color: blue; font-size: x-large");`   
![](http://wiki.jikexueyuan.com/project/chrome-devtools/images/using-the-console-format-string.png)     

#### 技巧和窍门   
- **编写多行指令**    
当你进入控制台的多行编写模式时，你可以像标准文字编辑器那样使用文本块。`Shift + Enter` 允许你从控制台进入多行模式。    
- **打开settings**    
在开发者工具上，你可以使用 ? 来打开通用设置     
![](http://wiki.jikexueyuan.com/project/chrome-devtools/images/tips-and-tricks-image_14.png)     
- **通过控制台使用元素**     
选择一个元素然后在控制台中输出 $0，它将会使用脚本来执行。如果在这个页面上已经有 jQuery 对象，你可以使用 $($0) 来重新选择这个页面上的元素。      
![](http://wiki.jikexueyuan.com/project/chrome-devtools/images/tips-and-tricks-image_15.png)      


