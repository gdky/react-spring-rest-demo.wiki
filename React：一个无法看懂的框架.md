老一辈的前端框架：Emmber、Backbone、knockout  
现在三大热门用来构建web前端应用的框架： Angular、React、Vue  

Angular：真正的框架，包含了做项目的方方面面，路由、指令、模版、XHR接口。生态圈齐全，使用者多，坑大多已被趟过。但是...目前的1.x版本已经停止更新，新的2.0版本还在beta中，与1.x完全不兼容，推倒重来，正式版遥遥无期，逗我吗。  

React：严格来说不是框架，着重解决前端MVC的（V）部分，带起了组件化浪潮，目前最热，生态圈大，坑大多被趟过，但路由、XHR这些要自己找组件组合。项目规模大的话，还需配上FLUX的数据管理框架食用。  

Vue：受Augular启发，追上了React的组件化潮流，国人开发，文档优美，上手快，轻，自带路由、数据管理vux，生态圈较小，火热追赶中

### 状态机
React做的事情很简单，就是把<html><css><js>的片段包装成一个‘组件’，组件可以嵌套、组合，最后形成一个页面  
这张图揭示了所谓的组件：  
![](http://reactjs.cn/react/img/blog/thinking-in-react-components.png)

每个组件内部维持着两类数据，props和state  
props是组件用于接收外部传递过来的数据，state是组件内部的变化的数据，两种数据影响着组件的渲染形态。  
这样，组件就变成一个状态机，最终的状态只取决与props参数与state参数。  

### JSX编写要点
1.在JSX文件中html标签和js可以混用，如  
``
let li = <li> context </li>
``
这是合法的，可以理解成变量li存放了一个`<li>`节点对象  

2.以 `<` 开始代表进入jsx模式，`<`接着小写字母代表html标签，接着大写字母代表React组件
```
<div>...</div>  div元素  

<Div>....</Div>  一个名称为Div的React组件  
```

3.JSX模式下用{}插入js语句
```
var str = 'hello';  
var cName = 'world';   
let li = <li className ={cName}> {str} </li>  
```

4.定义一个React组件
```
const CompWrap = React.createClass({
    //初始化事件
    getInitialState(){
        return {
            data: ''
        }
    },
    //事件处理
    handleClick(){... },

    //生命周期事件
    componentDidMount(){...},

    // 样式渲染
    render(){
        return <div>
            <CompA onClick={this.handleClick} />
            <CompB content={this.state.data}  />
            {this.props.children}
        </div>
    }
})
```

5.React组件调用方式  
```
带参数调用

Const Comp  = React.createClass...
ReactDom.render(<Comp data = "somedata" />, document.getElementById('react-content'))

```

```
内嵌调用

Const Comp  = React.createClass{
...
render (){return <div>
this.props.children
</div>
}}
ReactDom.render(<Comp > somedata </Comp>, document.getElementById('react-content'))

```

6.JSX里组件只能有一个根节点  

错误的方式
```
render(){ 
return <div > something </div>
<div> another thing </div>
}
```
正确的方式
```
render(){ 
return <div>
<div > something </div>
<div> another thing </div>
</div>
}
```

7.我有洁癖，我真的不想再套一个多余的`<div>`了！
用数组吧
```
let li = [];
li.push(<li>some thing</li>);
li.push(<li>another thing</li>);

let tr = <tr> {li} </tr>
```

8.JSX里不能用if-else，请用三元表达式  
参考 [JSX中的if-else](http://reactjs.cn/react/tips/if-else-in-JSX.html)  

9.为html元素增加css类请用className关键字
```
注意:  
    由于 JSX 就是 JavaScript，一些标识符像 class 和 for 不建议作为 XML 属性名。
作为替代，React DOM 使用 className 和 htmlFor 来做对应的属性。 
```

### 参考资料
[组件化web](http://www.alloyteam.com/2015/11/we-will-be-componentized-web-long-text/) 对react几种固有的api有个感性认识
[react的gitbook](https://hulufei.gitbooks.io/react-tutorial/content/webpack.html) 入门学习用
[react中文站](http://reactjs.cn/) 同人的官方站汉化，作为手册用，版本落后了，停留在0.13，官方已经0.15了