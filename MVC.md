<h1>Model</h1>
Model is placed in variable
in script tag
<code>
	
		$.scope.author = {
		'name' : 'ABC',
		'title' : 'Learning Angular',
		'company' : 'No company'
	}
	
</code>

Module Approach

[Module](https://docs.angularjs.org/guide/module)

<ul>
	<li>
		Way of organising your code
	</li>
</ul>

Syntax: <code>angular(name[, requires], configfn)</code>

<table class="table table-bordered">
	<tr>
		<th>Param</th>
		<th>Type</th>
		<th>Details</th>
	</tr>
	<tr>
		<td>name</td>
		<td>string</td>
		<td>
			Name of module to create or retrieve
		</td>
	</tr>
	<tr>
		<td>requires(optional)</td>
		<td>Array<string></td>
		<td>If specified new module is being created. If unspecified then the module is retrieved for further configuration </td>
	</tr>
	<tr>
		<td>configFn</td>
		<td>function</td>
		<td>Optional configuration for the module</td>
	</tr>
</table>


Create a controller.js file in js folder

1. Create a namespace to protect the variable.

	<code>
	var myNameSpace = angular.module('myApp', []);
	myNameSpace.controller('MyController', function(){
		$scope.autor = {
		'name' : 'Vikky',
		'company' : 'None',
		'title' : 'Angular'
		}
	});

	</code>

2. In html tag define your angular module

<code>
	<html lang="en" ng-app="myApp">
</code>

3. In your div

`<div class="container" ng-controller = "MyController">
		<h1>
			{{author.name}}
		</h1>
		<p>{{author.title + ", " + author.company}}</p>
	</div>`




