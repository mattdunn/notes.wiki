- Creating a model:

  var Animal = Backbone.Model.extend({});
  
  var dog = new Animal({name:"Mr Ruffington"});

- Updating model properties:

  dog.get("name");
  
  dog.set("name", "Rex");
  
- Sync client model with server:

  dog.save();
  
  