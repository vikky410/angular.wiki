<p>Suppose we want to fetch data from a server. The API is /api/user, and accepts the id as a url parameter the request would be </p>
<pre>
	$http.get('/api/user', params: {id: '5'}).success(function(data, status, headers, config){
		// code
	}).error(function( data, status, headers, config){
		// code
	});

	To make a post data
	var postData = {text: "Data"};

	// next line get appended to the url as a params
	// so it would be api/user?id=5

	var config = {params: {id: '5'}}
	$http.post('api/user', postData, config).success(function(data, status, headers, config){
		// code
	}).error(function(data, status, headers, config){
		// code
	});
</pre>

Psedo-code for $http is
<pre>
	$http(config)

	$http({
		method: string,
		url: string,
		params: object,
		data: string or object,
		headers: object,
		transformRequest: function transform(data, headersGetter) or an array of functions,
		transformRespose: function transform(data, headersGetter) or an array of functions,
		cache: boolean or Cache object,
		timeout: number,
		withCredentials: boolean
	});
</pre

<ul>
	<li>
		<b>method:</b> A string representing the HTTP request type like POST, GET
	</li>
	<li>
		<b>url:</b> URL of the resource
	</li>
	<li>
		<b>params:</b> [{key1: 'value1', key2: 'value2'}]
	</li>
	<li>
		<b>data:</b> A string or object that will be send as the request message data
	</li>
	<li>
		<b>timeout:</b> The time in milliseconds to wait before the request is treated as timeout
	</li>
</ul>

<h3>Setting http headers</h3>
To set headers for each request
<pre>
	angular.modele('myAPP',[]).config(function($httpProvider){
		// Remove the default AngularJS X-Request-With header
		delete $httpProvider.default.headers.common['X-Requested-With'];
		// Set DO NOT TRACK for all Get requests
		$httpProvider.default.headers.get['DNT'] = '1';
	});
</pre>

to set for particular request
<pre>
	$http.get('api/user', {
		// Set the Authorization header. In an actual app, you would get the auth
		// token from a service
		headers: {'Authorization': 'Basic Qzsda231231'},
		params: {id: 5}
		}).success(function() { // Handle success });
</pre>
