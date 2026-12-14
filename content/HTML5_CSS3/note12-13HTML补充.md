---
title: note12-13HTML补充
created: 2026-12-14 09:13:53
---

### 选择器：
```
基础：  
标签选择器div  
类选择器.class  
id选择器#  
通配选择器*  
属性选择器[type = ]  


组合选择器： 
后代选择器：div p（包含所有层次的子选择器）  
子选择器：div > p ，仅父元素下的一层子选择器  
相邻选择器： h1 + p,h1后紧紧挨着的p  (兄弟选择器)
通用选择器：h1 ~ p，h1后所有的p  
并集选择器： h1,h2,h3，及同时选择多种选择器  


伪类选择器：  
:first-child,第一个子元素   
:nth-child(n)，第n个子元素  
:last-child，最后一个子元素  

:link   默认
:visitd 已访问
:hover  悬停
:active     点击
:focus  获得焦点

::before    元素前插入
::after     元素后插入
::first-line    第一行
::first-letter  第一个字母

```
有关选择器权重：  
标签选择：1  
类选择：10  
ID选择：100  
行内样式：1000  

在属性值上加上`!important`可以设置为最优先属性  
:nth-child()中，设置为odd选择奇数项，even设置为偶数项  

### 细碎知识点
对网页模块进行样式定义，最好使用：ID选择器  
`<pre>`预排版标记   
定位方式`position:static;`表示无特殊定位  
盒子模型属性包括：`border，margin，padding，content`  
h系列标题是块级元素，span是行内元素  
网页的原文件中，HTML标签区区分大小写  
响应式网页意思为：一个网页可能兼容多个终端  
`opacity`属性：设置透明度，同时影响子元素。子元素的透明度是依据父元素计算的  
伪类选择器是指网页中各个元素的状态或结构位置    
设置了`box-shadow`的同时设置了`border-radius`，阴影也会有圆角效果(错的题)  
块容器内由行内级元素组成，可设置`line-height`规定最低高度  

### clear属性
当前一个元素被设置为float浮动时，后面元素会跟随其浮动，即出现在其右侧或左侧  
想要规避此现象，是的元素重新回到前一个元素的下方，需要为后一个元素设置clear属性  
``` html
clear: left;  /*前一个元素左浮动时，设置此属性可使当前元素回到前一个元素下方*/
clear: right; /*前一个元素右浮动时，设置此属性可使当前元素回到前一个元素下方*/
clear: both;  /*前一个元素左或右浮动时，设置此属性可使当前元素回到前一个元素下方*/
clear: none;  /*不设置*/
```

### hgroup组合标题
将主标题与副标题组合，表示为标题组，不怎么用，几乎淘汰  
``` html
<hgroup>
  <h1>CSS 教程</h1>
  <h2>从入门到精通</h2>
</hgroup>
```

### list-style-type列表符号属性
``` html
list-style-type: circle;    /*空心圆*/        
list-style-type: disc;      /*实心圆*/
list-style-type: decimal;   /*数字*/
list-style-type: square;    /*方块*/
```

### 背景图片
background中：-image -repeat -position的属性值使用**逗号,分隔**  
background-size中：cover是覆盖，可能有裁剪，contain是完整显示，可能有留白  
图像默认在元素正中间，并在水平与垂直方向上重复  
若同时设置背景颜色与背景图片，则图片会覆盖在颜色上  

### 定位属性
在html中，常用的定位属性几乎都是先水平，后垂直方向  
比如：background-position，transform-origin，perspective-origin...  

例外：  
margin: 上,右,下,左(顺时针)  
padding:    上,右,下,左(顺时针)  
border-radius:  左上,右上,右下,左下(顺时针)  

在定位属性中，一般都是向右，下为正  

若display为none，float与position不生效  

margin属性值的各个情况：  
4个：上，右，下，左  
3个：第一个上，第二个左右，第三个下  
2个：第一个上下，第二个左右  
1个：4个边  


### text-decoration
水平线修饰  
``` html
text-decoration: overline;  /*上划线*/
text-decoration: line-through;  /*删除线，中划线*/
text-decoration: underline; /*下划线*/
```
### 表单属性
- method属性：定义信息传送方式    
get(默认),数据附加在URL后，有长度限制  
post,无长度限制,安全性高  
- action属性：定义数据要提交的地址  


### 文本补充
首行缩进：text-indent: 2em;  
字体变形：text-variant: small-caps;  
即可以将字体变成"小型大写字母"  

### 文本大小写转换效果text-transform
``` html
text-transform: none;       /* 默认，不转换 */
text-transform: uppercase;  /* 全部转大写 */
text-transform: lowercase;  /* 全部转小写 */
text-transform: capitalize; /* 每个单词首字母大写 */
```

### border边框补充
单独设置border各个边框的属性时  
书写属性时，通常是先上下再左右  
``` html
border-top-left-radius: 10px;
border-top-right-radius: 10px;
```

使用border或border-只定义了单个属性值，则其他参数的默认值会覆盖各自对应的单个属性值定义
比如：  
设置了`border-color：red;`后在写上`border:2px soild`  
尽管前一个属性设置了颜色为红色，但是在后一个属性中被默认值覆盖了  

### 超链接伪类选择器定义顺序
在定义4个超链接伪类选择器时，需要按照先后顺序一次定义，否则会产生意外现象  
link - visited - hover - active  
默认 - 已访问 - 悬停 - 点击  


### 字体与自定义字体
字体属性：`font-family: 字体名称;`  

**导入自定义字体**：(考点)   
输入：`@font-size`后使用代码填充补充一下代码：  
``` html
@font-face {
    font-family: 字体名称;
    src: url(字体文件路径);
    }
```