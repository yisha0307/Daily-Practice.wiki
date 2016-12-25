### 1、props and state:    
**props: passing data from parent to child.**    
**state: 为了和用户互动。有时候需要把state也传下去，可以改成props，比如**：  
```  
class FilterableProuctTable extends React.Component{
	constructor(props){
		super(props);
		this.state = {
			filterText: '', //这个例子里只有两个state,一个是用户输入的text，一个是checkbox
			inStockOnly : false
		};
	}
	render(){
	// 为了把state传下去，把state变成了props
		return (
			<div>
				<SearchBar filterText = {this.state.filterText}
					inStockOnly = {this.state.inStockOnly}/>
				<ProductTable products={this.props.products} 
					filterText = {this.state.filterText}
					inStockOnly = {this.state.inStockOnly}/>
			</div>);
	}
}
```    
**How to figure out where state should live?**  
for each piece of state in your applications:  
- Identify every component that renders something based on that state.    
- Find a common owner component (a single component above all the components that need the state in the hierarchy).    
- Either the common owner or another component higher up in the hierarchy should own the state.   
- If you can't find a component where it makes sense to own the state, create a new component simply for holding the state and add it somewhere in the hierarchy above the common owner component.    
     
### 2、 ref
组件并不是真实的 DOM 节点，而是存在于内存之中的一种数据结构，叫做虚拟 DOM （virtual DOM）。只有当它插入文档以后，才会变成真实的 DOM 。根据 React 的设计，所有的 DOM 变动，都先在虚拟 DOM 上发生，然后再将实际发生变动的部分，反映在真实 DOM上，这种算法叫做 DOM diff ，它可以极大提高网页的性能表现。
但是，有时需要从组件获取真实 DOM 的节点，这时就要用到 **ref** 属性（ref相当于给这个DOM element加一个tag，这样可以指向它)    
在下例中，为了做到这一点，文本输入框必须有一个 ref 属性，然后 this.refs.[refName] 就会返回这个真实的 DOM 节点。
```
var MyComponent = React.createClass({
	handleClick: function(){
		this.refs.myTextInput.focus();
	},
	render: function(){
		return(
			<div>
				<input type='text' ref = 'myTextInput' />
				<input type='button' value = 'Focus the text input' onClick={this.handleClick} />
			</div>);
	}
});

ReactDOM.render(<MyComponent />, document.getElementById('example'));
```
    
###3、Lifecycle
组件的生命周期分成三个状态：    
- Mounting：已插入真实 DOM    
- Updating：正在被重新渲染   
- Unmounting：已移出真实 DOM    
   
React 为每个状态都提供了两种处理函数，**will** 函数在进入状态之前调用，**did **函数在进入状态之后调用，三种状态共计五种处理函数。   
- componentWillMount()
- componentDidMount()
- componentWillUpdate(object nextProps, object nextState)
- componentDidUpdate(object prevProps, object prevState)
- componentWillUnmount()    
- componentWillReceiveProps(object nextProps)：已加载组件收到新的参数时调用
- shouldComponentUpdate(object nextProps, object nextState)：组件判断是否重新渲染时调用    
```
class Example extends React.Component{
	constructor(props){
		super(props);
		this.state={opacity:1.0};
	}
	componentDidMount(){
		var opacity = this.state.opacity;
		this.timer = setInterval(function(){
			opacity -= 0.05;
			if(opacity <0.1){
				opacity = 1.0;
			}
			this.setState({opacity:opacity});
		},100);
	}
	render(){
		var opacity = this.state.opacity;
		return(
		<div>
		<p style={{opacity: opacity}}> hello, {this.props.name}</p>
		</div>);
	}
}

ReactDOM.render(<Example name='esha' />,document.getElementById('example'));
```

###4、React中父组件和子组件如何进行通信    
1）如果是父组件改变子组件的状态，比较简单，用props，详见解释1；    
2）如果是子组件想改变父组件的状态，需要用到回调函数，如下：
```
var MyContainer = React.createClass({
  getInitialState: function(){
    return {
      checked: false
    };
  },
//这个是重点，用一个onChildChanged把回调函数传下去
  onChildChanged: function(newState){
    this.setState({
      checked:newState
    });
  },
  render:function(){
    var isChecked = this.state.checked? 'yes':'no';
    return(
    <div>
        <div>Are you checked: {isChecked}</div>
        <ToggleButton text ='Toggle me' initialChecked = {this.state.checked} callbackParent ={this.onChildChanged}/>
//这边还是使用props,子组件可以使用this.props.callbackParent来调用这个函数
        </div>);
  }
});

var ToggleButton = React.createClass({
  getInitialState: function(){
    return{
      checked: this.props.initialChecked
    };
  },
  onTextChange:function(){
    var newState = !this.state.checked;
    this.setState({
      checked: newState
    });
    this.props.callbackParent(newState);   //这句把state换掉，同时父组件里也会换
  },
  render: function(){
    var text = this.props.text;
    var checked = this.state.checked;
    return(
    <label>{text}: <input type='checkbox' checked = {checked} onChange ={this.onTextChange} /></label>);
  }
});

ReactDOM.render(<MyContainer />,document.body);
```