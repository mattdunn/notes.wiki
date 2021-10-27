# [Rails for Zombies](https://www.pluralsight.com/courses/code-school-rails-for-zombies)

## Create App/Getting Started

- create an app
<pre>
  rails new MyApp
</pre>

- start rails console
<pre>
  rails console #alias: c
</pre>

- start db console
<pre>
  rails dbconsole #alias: db
</pre>

- start rails server
<pre>
  rails server #alias: s
</pre>

- generators
<pre>
  rails generate #alias: g
</pre>

- scaffolding
<pre>
  rails generate scaffold zombie name:string bio:text age:integer
</pre>

- generated controllers expose json by default
<pre>
  # GET /zombies
  # GET /zombies.json
  def index
    @zombies = Zombie.all
  end

  # GET /zombies/1
  # GET /zombies/1.json
  def show
  end
</pre>

- generate migration
<pre>
  rails g migration AddEmailToZombies email:string

  class AddEmailToZombies < ActiveRecord::Migration
    def change
      add_column :zombies, :email, :string
    end
  end
  end
</pre>
  note that it uses change, rather than up and down (which still exist).
  rails can guess what the inverse operation is for many actions, which change depends on.

  the format of the migration name is what rails uses to know to use change commands in the migration: Add<Column>To<Table>
<pre>
  rails g migration RemoveAgeFromZombies age:integer
  end
</pre>
  Remove<Column>From<Table> generates a migration using remove_column

- setup database
<pre>
  rake db:setup
</pre>
  creates db, runs migrations and seeds	


## Models

- named scopes
<pre>
  class RottingZombiesController < ApplicationController
    def index
      @rotting_zombies = Zombie.rotting
    end
  end

  class Zombie < ActiveRecord::Base
    scope :rotting, -> { where(rotting: true) }
    scope :recent, -> { order(‘created_at desc’).limit(3) }
  end
</pre>

- chaining named scopes
<pre>
  Zombie.recent.rotting
</pre>

- #before_save callback
<pre>
  class Zombie < ActiveRecord::Base
    before_save :make_rotting

    def before_save
      self.rotting = true if age > 20
      # also returns a boolean which will stop saving if false returned
    end
  end
</pre>

- more callbacks
<pre>
  before_validation
  after_validation

  before_save
  after_save

  before_create
  after_create

  before_update
  after_update

  before_destroy
  after_destroy
</pre>

- relationships

  - one to one
<pre>
  class CreateBrains < ActiveRecord::Migration
    def change
      create_table :brains do |t|
        t.integer :zombie_id
        t.string :status
        t.string :flavor

        t.timestamps null: false
      end
      add_index :brains, :zombie_id       # add index on foreign key
    end
  end

  class Zombie < ActiveRecord::Base
    has_one :brain
  end

  class Brain < ActiveRecord::Base
    belongs_to :zombie
  end
  
  z = Zombies.last
  z.create_brain(status: ‘smoochy’, flavour: ‘raspberry’)   # create child record via parent relationship

  class Zombie < ActiveRecord::Base
    has_one :brain, dependent: :destroy    # delete child/brain when deleting zombie
    has_one :brain, validate: :true        # validate child/brain when validating zombie
  end
</pre>
  - relationship ‘include’ option
<pre>
  zs = Zombie.all
  
  zs do |z|
    z.brain.flavor
  end

  n + 1 query: results in an individual select statement for each zombies brain 
  
  Zombie.includes(:brain).all   # selects all brains for zombies, resulting in two select queries, not n + 1

  Or as a scope:

  class Zombie < ActiveRecord::Base
    scope :with_brain, -> { includes(:brain) }
  end
</pre>

  - has_many :through  (many to many)
<pre>
  class Zombie < ActiveRecord::Base
    has_many :assignments
    has_many :roles, through: :assignments
  end

  class Role < ActiveRecord::Base
    has_many :assignments
    has_many :zombies, through: :assignments
  end

  class Assignment < ActiveRecord::Base
    belongs_to :zombie
    belongs_to :role
  end

  class CreateAssignments < ActiveRecord::Migration
    def change
      create_table :assignments do |t|
        t.integer :zombie_id
        t.integer :role_id
      end
      add_index :assignments, :zombie_id
      add_index :assignments, :role_id
    end
  end
</pre>

  - find methods for attributes
<pre>
  Role.find_by_description(“digger”)
</pre>

  - add a new item to a collection relationship
<pre>
  zombie.roles << Role.find_by_description(“digger”)
</pre>

## Routes

- display routes
<pre>
  rake routes
</pre>

- path and url helpers
<pre>
  zombies_path    relative url
  zombies_url     absolute url
</pre>

- nested resources and routes
<pre>
  Rails.application.routes.draw do 
    resources :zombies do
      resources :tweets
    end
  end
</pre>
  To find a specific tweet for a zombie:
<pre>
  /zombies/1/tweets/2
</pre>
  To find all tweets for a zombie:
<pre>
  /zombies/1/tweets
</pre>

  Impact of resource nesting on controller design:
<pre>
  GET /zombies/1/tweets/2

  class TweetsController < ApplicationController
    before_filter :get_zombie                       #before every action

    def show
      @tweet = @zombie.tweets.find(params[:id])     #find on a relationship collection
    end

    def get_zombie
      @zombie = Zombie.find(params[:zombie_id])
    end
  end
</pre>

## Views

- Forms

- create and update form 
<pre>
  <%= form_for(@zombie) do |f| %>

  <%= end %>
</pre>
- outputting fields and rendering submit button
<pre>
  <%= form_for(@zombie) do |f| %>
    <%= f.text_field :name %>
    <%= f.submit %>
  <%= end %>
</pre>

- form_for(@zombie): if @zombie isn’t saved to the database:

```
    <form action=“/zombies” method=“post”/>
```

  form_for(@zombie): if @zombie is saved to the database:
```
    <form action=“/zombies/3” method=“post”/>
      <input name=“_method” type=“hidden” value=“put”/>
```

- f.submit: if @zombie isn’t saved to the database:
```
    <input name=“commit” type=“submit” value=“Create Zombie”/>
```
  f.submit: if @zombie is saved to the database:
```
    <input name=“commit” type=“submit” value=“Update Zombie”/>
```

- more input helpers
<pre>
  <%= f.text_area :name %>

  <%= f.check_box :rotting %>

  <%= f.radio_button :decamp, ‘fresh’, checked: true %>
  <%= f.radio_button :decamp, ‘rotting’ %>
  <%= f.radio_button :decamp, ‘stale’ %>

  <%= f.select :decomp, [‘fresh’,’rotting’,’stale’] %>
  <%= f.select :decomp, [[‘fresh’,1],[’rotting’,2],[’stale’,3]] %>  #select box options with numerical value

  <%= f.password_field :password %>

  <%= f.number_field :price %>

  <%= f.range_field :quantity %>

  <%= f.email_field :email %>

  <%= f.url_field :website %>

  <%= f.telephone_field :phone %>
</pre>

## Debugging

- To display backtraces in staging/prod, edit the appropriate environment.rb:
<pre>
  config.consider_all_requests_local       = true
</pre>