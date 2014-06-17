## Models

- Creating:
<pre>
  var Animal = Backbone.Model.extend({});
  
  var dog = new Animal({name:'Mr Ruffington'});
</pre>
- Updating:
<pre>
  dog.get('name');
  
  dog.set('name', 'Rex');
</pre>  
- Sync with server:
<pre>
  dog.save();
</pre>

## Views

- Creating:
<pre>
  var AnimalView = Backbone.View.extend({});

  var dogView = new AnimalView({ model: dog });
</pre>
- Rendering:
<pre>
  var AnimalView = Backbone.View.extend({
    render: function(){
      var html = '<h1>' + this.model.get('name') + '</h1>';
      $(this.el).html(html);
    }
  });
</pre>
  Every view has a top-level element (el).
<pre>
  var dogView = new AnimalView({ model: dog });
  dogView.render();

  console.log(dogView.el); #outputs rendered html
</pre>