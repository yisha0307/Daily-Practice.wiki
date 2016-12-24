### props and state:    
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
