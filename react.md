- every component inherits from React.Component and implements a render method:
<pre>
  class HelloWorld extends React.Component {
    render() {
      return (<div>hello world</div>);
    }
  }
</pre>

- React.DOM is used to render the component:
<pre>
  ReactDOM.render(
    <HelloWorld />, document.getElementById('hello-world')
  );
</pre>
