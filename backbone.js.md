## Models

- Creating:
<pre>
  var Animal = Backbone.Model.extend({});
  
  var dog = new Animal({name:'Mr Ruffington'});
</pre>

- Updating:
<pre>
  dog.get('name');
  
  dog.set({ name: 'Rex' });
</pre>  

- Sync with server:
<pre>
  dog.save();
</pre>

- Sync with server after update:
<pre>
  var Animal = Backbone.Model.extend({
    pat: function(){
      this.set({'patted' : true});
      this.save();
    }
  });
</pre>

- Retrieve JSON from model:
<pre>
  dog.toJSON();
</pre>

## Models and Default Properties

- Setting:
<pre>
  var Animal = Backbone.Model.extend({
    defaults: {
      name: 'Spot'
    }
  });
</pre>

- Create default objects each time a new instance is created:
<pre>
  var Animal = Backbone.Model.extend({
    defaults: function(){
      return {
        name: 'Spot',
        age: new Date()
      };
    }
  });
</pre>

## Models and Events

- Listening:
<pre>
  dog.on('some-event',function(){
  });
</pre>

- Raising:
<pre>
  dog.trigger('some-event');
</pre>

- Common events:
<pre>
  'change' # triggered by model set function invocation
  'change:attr' # triggered by specific atribute model set function invocation
  'destroy'
  'sync'
  'error' # model save or validation fails
  'all' 
</pre>

- Update model without triggering change event:
<pre>
  dog.set({ name: 'Rex' }, { silent: true });
</pre> 

- Unsubscribe:
<pre>
  dog.off('some-event', someFunction);
</pre>

## Views

- Creating:
<pre>
  var AnimalView = Backbone.View.extend({});

  var dogView = new AnimalView({ model: dog });
</pre>

- Creating with more options:
<pre>
  var AnimalView = Backbone.View.extend({
    tagName: 'someElement',
    id: 'myId',
    className: 'myClass'
  });

  var dogView = new AnimalView({ model: dog });
</pre>

- Rendering:
<pre>
  var AnimalView = Backbone.View.extend({
    render: function(){
      var html = 'some start tag' + this.model.get('name') + 'some end tag';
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
  The top-level element can be accessed as a jQuery object using the $el property:
<pre>
  var AnimalView = Backbone.View.extend({
    render: function(){
      ...
      this.$el.html(html);
    }
  });
</pre>

- Rendering with (underscore) templates:
<pre>
  var AnimalView = Backbone.View.extend({
    template: _.template("some start tag <%= name %> some end tag"),
    render: function(){
      this.$el.html(this.template(this.model.toJSON()));
    }
  });
</pre>

## Views and Events

- listening:
<pre>
  var AnimalView = Backbone.View.extend({
    events: {
      "event selector" : "method",
      "click h3" : "doSomething"
    },
    doSomething: function(e){
      ...
    }
  });
</pre>

- re-render/update view on model change:
<pre>
  var AnimalView = Backbone.View.extend({
    ...
    initialize: function(){
        this.model.on('change', this.render, this);
    },
    render: function(){
      this.$el.html(this.template(this.model.toJSON()));
    }
  });
</pre>

- re-render/update view on model delete:
<pre>
  var AnimalView = Backbone.View.extend({
    ...
    initialize: function(){
        ...
        this.model.on('destroy', this.remove, this);
    },
    remove: function(){
      this.$el.remove();
    }
  });
</pre>

## Models and Services

- Simple way of specifying URL to get JSON model data:
<pre>
  dog.url = '/dogs';
</pre>

- Retrieve model data from server
<pre>
  dog.fetch();
</pre>

- More common way of specifying URL to get JSON model data:
<pre>
  var Animal = Backbone.Model.extend({ urlRoot: '/dogs' });
  
  var dog = new Animal({ id: 1 });
</pre>

- Retrieve model data from server
<pre>
  dog.fetch();  # GET /dogs/1
</pre>

- Update model data on server: 
<pre>
  dog.set({ name: 'Rex' });

  dog.save(); # PUT /dogs/1
</pre>

- Create new model on server:
<pre>
  var dog = new Dog();
  dog.save(); # POST /dogs
</pre>

- Delete model on server:
<pre>
  dog.destroy(); # DELETE /dogs/1
</pre>

## Collections

- Creating:
<pre>
  var AnimalList = Backbone.Collection.extend({
    model: Animal
  });

  var animalList = new AnimalList();
</pre>

- Bulk population:
<pre>
  var animals = [ { name: 'Pooky' }, { name: 'Sparky' } ];

  animalList.reset(animals);
</pre>

- Operations:
<pre>
  var count = animalList.length;

  animalList.add(animal);

  var animal = animalList.at(0); // retrieve by index

  var animal = animalList.get(1); // retrieve by id

  animalList.remove(animal);

  animalList.forEach(function(animal){ ... })  // returns array

  animalList.map(function(animal){ return ... })  // returns array
</pre>

- Fetching from server:
<pre>
  var AnimalList = Backbone.Collection.extend({
    url: '/animals'
  });

  var animalList = new AnimalList();
  animalList.fetch();
</pre>

## Collections and Events

- Listening:
<pre>
  animalList.on('event-name', function(){});
</pre>

- Raising:
<pre>
  animalList.trigger('event-name');
</pre>

- Custom events:
<pre>
  'add'    # callback receives added item
  'remove' # callback receives removed item
  'reset'  # triggered by fetch and reset
</pre>

- Remove listener:
<pre>
  animalList.off('event-name', function(){});
</pre>

- Collections can also listen to events triggered on models in the collection

## Collection Views

- Delegate to the model views for rendering

- Must preserve 'this' context as it changes during iteration
<pre>
  var AnimalListView = Backbone.View.extend({
    render: function(){
      this.collection.forEach(this.addOne, this);
    },
    addOne: function(animal){
      var animalView = new AnimalView({model: animal});
      this.$el.append(animalView.render().el);
    }
  });
  var animalListView = new AnimalListView({collection: animalList});
</pre>

- Listen to collection add event to re-render:
<pre>
  var AnimalListView = Backbone.View.extend({
    initialize: function(){
      this.collection.on('add', this.addOne, this);
    },
    ...
  });

  animalList.add(new Animal());
</pre>

- Listen to collection reset event triggered by fetch from server to re-render:
<pre>
  var AnimalListView = Backbone.View.extend({
    initialize: function(){
      ...
      this.collection.on('reset', this.render, this);
    },
    ...
    addAll: function(){
      this.collection.forEach(this.addOne, this);
    },
    render: function(){
      this.addAll();
    }
  });

  animalList.fetch();
</pre>

- Listen to custom collection hide event when items are removed:
<pre>
  animalList.remove(animal);

  var AnimalList = Backbone.Collection.extend({
    initialize: function(){
      this.on('remove', this.hideModel)
    },
    hideModel: function(animal){
      model.trigger('hide');
    }
    ...
  });
  
  var AnimalView = Backbone.View.extend({
    initialize: function(){
      ...
      this.model.on('hide', this.remove, this);
    },
    ...
  });
</pre>

- Render top-level element into DOM:
<pre>
  var animalListView = new AnimalListView({collection: animals});
  $('#app').html(animalListView.render().el);
</pre>