This is the documentation for EmzyJS v1.

## Introduction

EmzyJS is a small JavaScript library allowing to create single-page Web applications.

`Emzy` is nothing more than a simple object, with properties and functions, used as a tool by other scripts. It is automatically initialized, but some functions require a small configuration.

This library does not work on Internet Explorer 10 and below.

## Installation

Just include emzy.js in an HTML page.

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

`Emzy` is a global object, it can therefore be used in all other scripts included after emzy.js.

## Functions

### Emzy.write()

Saves a variable. Useful for transmitting information between different scripts.

<pre>// save a string
Emzy.write('message', 'Hello World !');
		
// save an object
Emzy.write('messageObject', {
    message: 'Hello World !'
});
		
// save a function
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

Retrieves the contents of a pre-loaded template. The definition of a template has to be done with the parameter `TEMPLATE_LIST`

Templates defined in `TEMPLATE_LIST` are pre-loaded when `Emzy` is initialized.

<pre>// defining a template
Emzy.params.TEMPLATE_LIST = {
    'myTemplate': {
        path: 'my-template.html'
    }
};

// retrieving HTML content from myTemplate
var myTemplate = Emzy.template('myTemplate');</pre>

A template simply consists of reusable HTML content. However, it is possible to insert data dynamically. Let's take the example of my-template.html :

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

Objects can also be inserted. Let's edit my-template.html :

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

The TEMPLATE_BASEDIR parameter allows you to specify a particular directory containing the template files.

<pre>// directory containing the template files
Emzy.params.TEMPLATE_BASEDIR = 'src/templates/';

// defining several templates
Emzy.params.TEMPLATE_LIST = {
    'myTemplate': {
        path: 'my-template.html' // src/templates/my-template.html
    },
    'otherTemplate': {
        path: 'other-template.html' // src/templates/other-template.html
    }
};</pre>



## Parameters

Parameters