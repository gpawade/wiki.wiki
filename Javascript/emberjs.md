# EmberJS@2.4

#### Object Classes
	
	//defining class
	Person = Ember.object.extend({
		Say(){
			//function
		}
	});

	// creating instance with initializ
	person = Person.create({
		name : 'some value'
		});

	// Overriding Parent class method
	Soldier = Person.extend({
		Say(){
			this._super(...arguments); // calling parent method
		}
	})

	// Reopening class
	Person.reopen({
		isActive : true
	})


#### Computed Property

	//example
	{
		name : '',
		list : [],

		displayName : Ember.computed('name',function(){
            return	this.get("name") + " some text";
		}),

		// for list/array - if isDone property change of list array
		remaining : Ember.computed('list.@each.isDone', function(){
             //proccess here
             return [];
		}),

		//Below property change only if item added or removed from list
		totalItem : Ember.computed('list.[]', function(){
             //proccess here
             return [];
		}),

		// computed property macro sample
		remaining : Ember.computed.filterBy('list', 'isDone', false)

	}


#### Observers
Observers reacts to changes in another property
	
	//example
	{
		name : null,

		nameChanged : Ember.observer('name', function(){
			//deal with change
		})
	}
Observers in ember are currently synchronous. They will fire as soon as one of property changes. This synchronous behaviour  can also lead to observers being fired multiple times.

To get around these problem, use `Ember.run.once()`

	//example
	{
		nameChanged : Ember.observers('fistname', 'lastName', function(){
			Ember.run.once(this, 'proccessFullName');
		}),

		proccessFullName : function(){
			//deal with change
		}
	}
Observers never fire until after the initialization of an object is complete. Fire observers on initialization use `init` by using `Ember.on()`

	//example
	{
		myaction : Ember.on('init', Ember.observer('name',funciton(){
				//code
		}))
	}


Add observer outside of class defination
	
	person.addObserver('name', function(){
         //code
	});


## Route

#### Route Defination

	Router.map(function() {
	  this.route('posts', { path: '/' }, function() {
	    this.route('new');
	  });
	});

#### Route template mapping
	
	/*link to post*/
	{{#link-to "posts"}}Link{{/link}}

	/* list to new post */
	{{#link-to "post.new"}}Link{{/link}}

	/* with param */
	{{#link-to "posts" data}}Link{{/link}}


#### Specifying route model

	export default Ember.Route.extend({

		// model hook is used to load the model for route
		model(params){
			// params will used if dynamic segment in url

			return this.store.query("person", { name : 'john'});
		}

		// This hook is the first of the route entry validation hooks called 
		// when an attempt is made to transition into a route or one of its children
		beforeModel (transition){
			// transition.abort() - use for abort current transition
		}


		// This hook is called after this route's model has resolved
		afterModel (resolvedModel, transition){

		}


		// hook can be used to setup the controller for current route
		//
		setupController(controller, model){
			this._super(controller, model);
		}


		// by default - route handler will render template with same name as the route.
		// if need to change the template name, then use below hook
		renderTemplate(){
			this.render('favouritePost');
		}

	})

#### Redirecting
Calling `transitionTo()` from a route or `transitionToRoute()` from a controller will stop any transition currently in progress and start a new one, functioning as a redirect. `transitionTo()` behaves exactly like the link-to helper.


### Service
An Ember.Service is a long-lived Ember object that can be made available in different parts of your application.

_Creation_

	//app/services/my-service.js
	export default Ember.Service.extend({
	});

_Accessing_

	{
		myService : Ember.inject.service("my-service")
	}


### INITIALIZERS
Initializers provide an opportunity to configure your application as it boots.

There are two types of initializers: application initializers and application instance initializers.

**Application initializers** are run as your application boots, and provide the primary means to configure dependency injections in your application. **Application instance initializers** are run as an application instance is loaded. They provide a way to configure the initial state of your application, as well as to set up dependency injections that are local to the application instance (e.g. A/B testing confurations).

_Ember Cli_ : `ember generate initializer name_to_initializer`

	// path: app/initializers/name_to_initializer.js

	export function initialize(application) {
	  	//inject service in all route object.
	  	application.inject('route', 'cart', 'service:shopping-cart');

	    var logger = applicationInstance.lookup('logger:main');
  		logger.log('Hello from the instance initializer!');

	};

	export default {
	  name: 'shopping-cart',
	  initialize: initialize,
	  //before: 'websocketInit', //specify the order of execution befor or after another initializer
	  //after: 'websocketInit',		
	};

## Ember data

#### Defining Models
ember-cli : `ember generate model person`
	
	//app/models/user.js
	export default DS.Model.extend({
	  firstName: DS.attr('string'),
	  lastName:  DS.attr('string')
	});

	// app/model/order.js
	export default DS.Model.extend({
	  lineItems: DS.hasMany('line-item')
	});

	// app/model/line-item.js
	export default DS.Model.extend({
	  order: DS.belongsTo('order')
	});



#### Records
A record is an instance of a model that contains data loaded from a server.
	
	this.store.findRecord('person', 1);  // => GET /person/a

	this.store.findAll('person');  		// => GET /persons

	this.store.peekRecord('person', 1); // => No network call
	this.store.peekAll('person'); 		// => No network call

	this.store.query('person', {name:'john'});

	//Creating record
	var user = this.store.createRecord('user', {
                name : 'john'
		});
	user.save();  // this will send the data to server

`findRecord` & `findAll` will return the promise.

Store will automatically cached data if already loaded.


##### Transforms
Attribute returned by the server does not match the type you would like to use in javascript, Ember Data allows you to define simple serialization and deserialization methods using transform.

Transform use in `DS.attr()` method as the first argument.

##### Relationship
__One to one__
use `DS.belongTo()` method.

__One to Many__
use `DS.hasMany()` method.

##### Adapter
An adapter is an object that translates requests from Ember into request to servers.

Customising Adapter- 
	
	// app/adapter/application.js
	export default JSONAPIAdapter.extend({
	  
	    host : "http://example.com",

	    headers: {
    		'API_KEY': 'secret key'
    	}
	});

Ember Data - built-in adapters
- _Adapter_ : basic adapter with no functionality
- _JSONAPIAdapter_ : default adapter, follow JSONAPI conventions 
_  _RESTAdapter_ : allow you to communicate with HTTP server by JSON.

##### Serializers
In Ember Data, serializers format the data sent to and received from the backend store. By default, Ember Data serializes data using the JSON API format. 

- __JSONAPISerializer__ : default serializer, works with JSON API backends.
- __JSONSerializer__ : simple serializer for working with single json object or arrays of records.
- __RESTSerializer__ : a more complex serializer.

**Customizing serializers**
	
	// app/serializer/application.js
	export default DS.JSONSerializer.extend({

	});

Above application serializer use default. You can also define a serializer for a specific model.

## Ember-cli
More details - http://ember-cli.com/

	// display list of command
	$ ember 

	// generate controller
	$ ember g controller my-controller

	// generate service
	$ ember g service my-service

	// generate model
	$ ember g model model-name

	// generate model with field
	$ ember g model user name:string

	// generate component
	$ ember g component my-component

	// generate template
	$ ember g template templatename

	$ ember g util foo

	// ember data
	$ ember g transform foo
	$ ember generate serializer application

###### Generator blueprint use in ember-cli
- adapter
- component
- controller
- model
- route
- resource
- serializer
- template
- transform
- view

###### Pod
You can generate certain built-in blueprints with a pods structure by passing the `--pod` option.

	$ ember g component my-component --pod
	// => this will create the js & hbs file under `App/Components/my-component` folder.

Use below setting in `.ember-cli` config file, for pod structure as a default.
	
	//.ember-cli
	{
		usePods : true
	}


### Misc
Call controller in component

	Ember.getOwner(this).lookup('controller:application').send("action", argument);