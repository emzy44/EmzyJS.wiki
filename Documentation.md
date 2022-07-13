# EmzyJS : Documentation

This is the documentation for EmzyJS v1.

[Introduction](#introduction) | [Installation](#installation) | [Functions](#functions)  |  [Parameters](#parameters)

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

[write()](#write) | [read()](#read) | [erase()](#erase) | [template()](#template) | [view()](#view) | [controller()](#controller) | [refresh()](#refresh) | [get()](#get) | [post()](#post) | [search()](#search) | [loading()](#loading) | [remove()](#remove) | [getURLParameters()](#getURLParameters) | [getURLParameter()](#getURLParameter) | [isElement()](#isElement) | [isArray()](#isArray) | [isObject()](#isObject) | [isEmpty()](#isEmpty)

### Emzy.write()

Saves a variable. Useful for transmitting information between different scripts.

<pre>// enregistrer un string
Emzy.write('message', 'Hello World !');
		
// enregistrer un objet
Emzy.write('messageObject', {
    message: 'Hello World !'
});
		
// enregistrer une fonction
Emzy.write('messageFunction', function(){
    console.log('Hello World !');
});</pre>



## Parameters

Parameters