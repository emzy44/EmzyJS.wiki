This is the documentation for EmzyJS v1.

## Introduction

EmzyJS is a small JavaScript library allowing to create single-page Web applications.

`Emzy` is nothing more than a simple object, with properties and functions, used as a tool by other scripts. It is automatically initialized, but some functions require a small configuration.

This library does not work on Internet Explorer 10 and below.

## Installation

Just include `emzy.js` in an HTML page.

<pre><‍html>
    <‍head>
        <‍script src="emzy.js"><‍/script>
    <‍/head>
    <‍body>
        HTML page content
    <‍/body>
    <‍script>
        console.log(Emzy);
    <‍/script>
<‍/html></pre>

`Emzy` is a global object, it can therefore be used in all other scripts included after `emzy.js`

## Functions

### Emzy.write()

Saves a variable. Useful for transmitting information between different scripts.

<pre>Emzy.write('message', 'Hello World !');
		
Emzy.write('messageObject', {
    message: 'Hello World !'
});
		
Emzy.write('messageFunction', function(){
    console.log('Hello World !');
});</pre>

### Emzy.read()

Retrieves a saved variable.

<pre>var message = Emzy.read('message'); 
console.log(message); // Hello World !
		
var obj = Emzy.read('messageObject');
console.log(obj.message); // Hello World !
		
Emzy.read('messageFunction')(); // Hello World !</pre>

### Emzy.erase()

Deletes a saved variable.

<pre>Emzy.write('message', 'Hello World !');
console.log(Emzy.read('message')); // Hello World !
		
Emzy.erase('message');
console.log(Emzy.read('message')); // undefined</pre>

### Emzy.template()

Retrieves the contents of a pre-loaded template. The definition of a template has to be done with the `TEMPLATE_LIST` parameter.

Templates defined in `TEMPLATE_LIST` are pre-loaded when `Emzy` is initialized.

<pre>Emzy.params.TEMPLATE_LIST = {
    'myTemplate': {
        path: 'my-template.html'
    }
};

// retrieving HTML content from myTemplate
var myTemplate = Emzy.template('myTemplate');</pre>

A template simply consists of reusable HTML content. However, it is possible to insert data dynamically. Let's take the example of `my-template.html` :

<pre><‍div id="message">
    <‍p>Hello {{ message }} !<‍/p>
<‍/div></pre>

All data contained between `{{` and `}}` will be replaced when calling `Emzy.template()`

<pre>var myTemplate = Emzy.template('myTemplate', {
    message: 'World'
});

console.log(myTemplate);

// <‍div id="message">
//     <‍p>Hello World !<‍/p>
// <‍/div></pre>

Objects can also be inserted. Let's edit `my-template.html` :

<pre><‍div id="message">
    <‍p>Hello {{ user.firstName }} {{ user.lastName }} !<‍/p>
<‍/div></pre>

There is no limit to the amount of data dynamically inserted into a single template.

<pre>var myTemplate = Emzy.template('myTemplate', {
    user: {
        firstName: 'John',
        lastName: 'Doe'
    }
});

console.log(myTemplate);

// <‍div id="message">
//     <‍p>Hello John Doe !<‍/p>
// <‍/div></pre>

The `TEMPLATE_BASEDIR` parameter allows you to specify a particular directory containing the template files.

<pre>Emzy.params.TEMPLATE_BASEDIR = 'src/templates/';

Emzy.params.TEMPLATE_LIST = {
    'myTemplate': {
        path: 'my-template.html' // src/templates/my-template.html
    },
    'otherTemplate': {
        path: 'other-template.html' // src/templates/other-template.html
    }
};</pre>

### Emzy.view()

Displays a pre-defined view as a page. The definition of a view is done with the `VIEW_LIST` parameter.

<pre>Emzy.params.VIEW_LIST = {
    'page-1': {
        view: 'page-1.html'
    }
};

Emzy.view('page-1');</pre>

When a view is displayed, the contents of its view file are injected into an HTML element. The identifier for this element is specified in the `VIEW_ELEMENT` parameter.

<pre>// VIEW_ELEMENT is 'body' by default
console.log(Emzy.params.VIEW_ELEMENT);

Emzy.params.VIEW_ELEMENT = '#main-wrapper';

Emzy.params.VIEW_LIST = {
    'page-1': {
        view: 'page-1.html'
    }
};

// inject page-1.html into #main-wrapper
Emzy.view('page-1');</pre>

An HTML identifier can also be specified directly when calling `Emzy.view()`

<pre>Emzy.view('page-1', null, '#main-wrapper');</pre>

_The second "null" argument refers to the parameters sent to the view controller. This will be explained in the next section._

As the `VIEW_LIST` grows, the `VIEW_BASEDIR` and `VIEW_DEFAULT` parameters become interesting.

<pre>Emzy.params.VIEW_DEFAULT = 'page-1';

Emzy.params.VIEW_BASEDIR = 'src/pages/';

Emzy.params.VIEW_LIST = {
    'page-1': {
        view: 'page-1.html' // src/pages/page-1.html
    },
    'page-2': {
        view: 'page-2.html' // src/pages/page-2.html
    },
};

// VIEW_DEFAULT will not be displayed because page-2 is displayed before
Emzy.view('page-2');</pre>

Displaying a view with `Emzy.view()` changes the URL based on the view name.

<pre>// https://my-webapp/
				
Emzy.view('page-1'); // https://my-webapp/page-1
Emzy.view('page-2'); // https://my-webapp/page-2</pre>

### Emzy.controller()

Connects a single controller to a view. A controller is a private set of JavaScript statements that defines the behavior of the view.

<pre>Emzy.params.VIEW_LIST = {
    'page-1': {
        view: 'page-1.html'
    }
};

Emzy.controller('page-1', function(){
    console.log('Hello World !');
});

Emzy.view('page-1'); // Hello World !</pre>

Each call to `Emzy.view()` reloads the controller connected to the view, if there is one. It is possible to define a JavaScript file for the controller in `VIEW_LIST`

<pre>Emzy.params.VIEW_LIST = {
    'page-1': {
        view: 'page-1.html',
        controller: 'page-1.js'
    }
};</pre>

It is possible to pass parameters as a second argument of `Emzy.view()`. These parameters will be directly accessible by the controller.

<pre>Emzy.view('page-1', {
    message: 'Hello World !'
});

Emzy.controller('page-1', function(args){
    console.log(args.message); // Hello World !
});</pre>

Each controller has an `Emzy.scope` global object that can contain variables, objects, functions... This object is reset each time the controller is loaded.

<pre>Emzy.controller('page-1', function(){
    Emzy.scope.message = 'Hello World !';
    Emzy.scope.showMessage = function(){
        console.log(Emzy.scope.message);
    };
    Emzy.scope.showMessage();
});</pre>

Using `Emzy.scope` is not mandatory, but can help avoid variable scope problems.

### Emzy.refresh()

Reloads the current view and its controller.

<pre>Emzy.controller('page-1', function(){
    var time = new Date().toLocaleTimeString();
    console.log(time);
});

Emzy.view('page-1'); // 10:00:00

setTimeout(function(){
    Emzy.refresh(); // 10:00:05
},5000);</pre>

### Emzy.get()

Retrieves data from a known source. Let's take the example of a text file `data.txt` :

`Some textual data`

It is possible with `Emzy.get()` to retrieve this data.

<pre>Emzy.get('data.txt', function(response){
    console.log(response); // Some textual data
});</pre>

The best way to transmit data to `Emzy` is to provide it with JSON.

<pre>{
    "message": "Hello World !"
}</pre>

`Emzy` detects if the data is in JSON format and converts it into an object.

<pre>Emzy.get('data.txt', function(response){
    console.log(response.message); // Hello World !
});</pre>

### Emzy.post()

Sends data in JSON format to a known destination.

<pre>var postData = {
    message: 'Hello World !'
};

Emzy.post('file.php', postData, function(response){
    console.log(response); // a possible response from the PHP file
});</pre>

### Emzy.search()

Looks for a string in a list of HTML elements. Let's take the example of this list :

<pre><‍ul id="fruits">
    <‍li>Apple<‍/li>
    <‍li>Strawberry<‍/li>
    <‍li>Banana<‍/li>
    <‍li>Apricot<‍/li>
<‍/ul></pre>

It is possible to display only child elements corresponding to a search string with `Emzy.search()`

<pre>Emzy.search('Banana', '#fruits');</pre>

Only `<li>Banana</li>` will remain visible. The other elements, not corresponding to the search string, will be hidden.

The search starts only after a wait time, specified by the `SEARCH_DELAY` parameter, in milliseconds (500 by default). This allows `Emzy` to wait for the completion of the entry before starting the search.

### Emzy.loading()

Starts or stops a load-related behavior, pre-defined in the `LOADING` parameter.

<pre>Emzy.params.LOADING = {
    'true': function(){
        console.log('Loading started');
    },
    'false': function(){
        console.log('Loading stopped');
    }
};

Emzy.loading(true); // Loading started

setTimeout(function(){
    Emzy.loading(false); // Loading stopped
},2000);</pre>

### Emzy.remove()

Deletes an HTML element and all its child elements.

<pre>var element = document.getElementById('myElement');

Emzy.remove(element);

// or with the identifier
Emzy.remove('#myElement');</pre>

### Emzy.getURLParameters()

Retrieves all parameters from the URL.

<pre>// https://my-webapp/?message=Hello_World

var params = Emzy.getURLParameters();

console.log(params.message); // Hello_World</pre>

This function is called automatically each time `Emzy` is initialized.

### Emzy.getURLParameter()

Retrieves a particular URL parameter.

<pre>// https://my-webapp/?message=Hello_World

var message = Emzy.getURLParameter('message');

console.log(message); // Hello_World</pre>

### Emzy.isElement()

Checks whether a variable refers to an HTML element.

<pre>var element = document.getElementById('myElement');
var string = 'Hello World !';

console.log(Emzy.isElement(element)); // true
console.log(Emzy.isElement(string)); // false</pre>

### Emzy.isArray()

Checks whether a variable refers to an Array.

<pre>var array = ['Hello', 'World', '!'];
var object = {'message': 'Hello World !'};
var string = 'Hello World !';

console.log(Emzy.isArray(array)); // true
console.log(Emzy.isArray(object)); // false
console.log(Emzy.isArray(string)); // false</pre>

### Emzy.isObject()

Checks whether a variable refers to an Object.

<pre>var array = ['Hello', 'World', '!'];
var object = {'message': 'Hello World !'};
var string = 'Hello World !';

console.log(Emzy.isObject(array)); // true : an Array is an object
console.log(Emzy.isObject(object)); // true
console.log(Emzy.isObject(string)); // false</pre>

### Emzy.isEmpty()

Checks whether a variable is empty, or refers to an empty object.

<pre>console.log(Emzy.isEmpty([])); // true
console.log(Emzy.isEmpty({})); // true
console.log(Emzy.isEmpty('')); // true
console.log(Emzy.isEmpty(undefined)); // true
console.log(Emzy.isEmpty(null)); // true</pre>

## Parameters

`Emzy` has parameters to ensure its operation.

<pre>// default values
Emzy.params = {
    REGISTRY: {},
    TEMPLATE_BASEDIR: '',
    TEMPLATE_LIST: {},
    VIEW_CURRENT: null,
    VIEW_BASEDIR: '',
    VIEW_ELEMENT: 'body',
    VIEW_LIST: {},
    VIEW_DEFAULT: '',
    SEARCH_DELAY: 500,
    LOADING: null,
    URL_PARAMS: {}
};</pre>

`REGISTRY` : object used to contain variables saved with `Emzy.write()`

`TEMPLATE_BASEDIR` : path of the template files directory

`TEMPLATE_LIST` : list of all the templates

`VIEW_CURRENT` : name of the current view

`VIEW_BASEDIR` : path of the view files directory

`VIEW_ELEMENT` : identifier for the HTML views container

`VIEW_LIST` : list of all the views

`VIEW_DEFAULT` : the view to display by default

`SEARCH_DELAY` : number of milliseconds before starting a search with `Emzy.search()`

`LOADING` : loading behaviors with `Emzy.loading()`

`URL_PARAMS` : object used to contain URL parameters retrieved with `Emzy.getURLParameters()`