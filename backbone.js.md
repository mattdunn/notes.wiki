## Models

- Creating:

  var Animal = Backbone.Model.extend({});
  
  var dog = new Animal({name:"Mr Ruffington"});

- Updating:

  dog.get("name");
  
  dog.set("name", "Rex");
  
- Sync with server:

  dog.save();

## Views

- Creating:

  var AnimalView = Backbone.View.extend({});

  var dogView = new AnimalView({ model: dog });

- Rendering:

  var AnimalView = Backbone.View.extend({
    render: function(){
      var html = '<h1>' + this.model.get('name') + '</h1>';
      $(this.el).html(html);
    }
  });

  Every view has a top-level element (el).