---
title: note6-html表单1
creatd: 2026-12-13 22:02:26
---

# 表单form1
是form不是from  
这里是最基础的部分，细分部分见表单2  
当然也可用代码补全功能  
补充点：  
- 将多个radio处于同个组中:  
在标签中加入：`name = "组名"`即可实现  
- action表示数据发往何处，target表示提交表格后的操作，method表示数据传输方式  

``` html
<form action="#" target="_blank" method="get">
    
    <input type="radio" name="1" checked>单选1 <br>
    <input type="radio" name="1">单选2 <br>
    <input type="checkbox" name="2" checked>多选1 <br>
    <input type="checkbox" name="2">多选2 <br>
    <input type="text"> <br>
    <textarea name="3" id="" rows="5" cols="10" placeholder="placeholder部分">cols表示列，rows表示行</textarea> <br>
    <select name="4" id="">
      <option value="123">6</option>
      <option value="124">7</option>
      <option value="125">8</option>
      <option value="126">9</option>
    </select> <br>
    <input type="button" value="按钮示例"> <input type="submit" name="" id=""> <input type="reset" name="" id=""> <br> 只重置所属的form表格哦
  </form>
```