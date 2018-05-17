> 现在Javascript最出名且实用的标准应该是es6标准肯定是没错了, 毕竟阮大大的博客摆在那里, 怎么强制自己按照es6的标准编码呢?

作为一个前端, 你肯定已经下载了webstorm。

打开 webstorm 进行设置 (File >> setting >> Languages & Frameworks >> JavaScript >> ECMAScript 6)。

这篇文章只讨论 webstorm 语法检查颜色是 yellow 的报错。 

## var尽量全部改查let

  > 注意 var 的变量提升。

  es6里面声明变量都改成了let和const, 如果使用var, webstorm会报错。 [let和var的区别](http://es6.ruanyifeng.com/#docs/let)。

## 每行代码结束的时候添加分号(';')

  > 注意: 并不是每行代码, 函数结尾的 '}' 添加 ';' 也会报黄色错误。

## jquery选择器选择两次的情况下, 如下

  > 注意: 以下的 $ 每出现一次代表一次 DOM 操作, DOM 频繁操作会影响浏览器性能。

```

  $(".select").addClass("active");
  $(".select").removeClass("active");

修改为

  let select = $(".select"); //这里只选择了一次。
  select.addClass("active");
  select.removeClass("active");

```

## 两个等号"=="的全部换成三个等号"==="

  - "==" 叫相等运算符,  "===" 叫严格等于运算符
  - 相等运算符会导致一些变量在值相等而类型不等的情况下出现问题。(具体情况自行百度, 我只能帮你到这里了)

## 三元运算符

  > 这里可能只是因为es6不许你这么用

```

  let isover = query.rowCount === -1 ? false : true; // 这种写法会有很大一条横线在整个语句上

  改为

  let isover;
  query.rowCount === -1 ? isover = false : isover = true;
	
```
  

## 一个表达式里面有多个return,webstorm里面会变为黄色

```

  function myfun () {
    let myNum = 1;
    if( myNum ){
    	return 2;
    }
    return 1;
  }

  改为

  function myfun () {
    let myNum = 1; 
    let result;	
    if ( myNum ){
    	result = myNum; 
    } else {
    	result = 3;
    }
    return result;
  }		

```  	
