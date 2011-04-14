The `crossroads` object contain these public methods/properties:  

```js
crossroads.addRoute(pattern:String, callback:(Function|null), priority:(Number|null));
crossroads.removeRoute(myRoute:Route); //detroy route
crossroads.removeAllRoutes();
crossroads.parse(request:String); //parse string trying to find a route that matches it
crossroads.getNumRoutes();
crossroads.bypassed; //{Signal} : dispatched when can't find a route that match request
```

`crossrodas.addRoute()` returns a `Route` object which contains these public methods/properties:

```js
myRoute.match(request); //return boolean
myRoute.dispose(); //remove route from `crossroads` and destroy it
myRoute.matched; //{Signal} : dispatched when request match route
myRoute.rules; //{Object|undefined} : validation rules for route params
```

## Examples ##

### simple usage ###

```js
crossroads.addRoute('/news/{id}', function(id){
  alert(id);
});
crossroads.parse('/news/123'); //will match '/news/{id}' route passing 123 as param
```

### storing route reference and attaching mutiple listeners ####

```js
var articleRoute = crossroads.addRoute('/article/{category}/{name}');
articleRoute.matched.add(function(category, name){
  alert(category);
});
articleRoute.matched.add(function(category, name){
  alert(name);
});
crossroads.parse('/article/lol_catz/keyboard_cat'); //will match articleRoute passing "lol_catz" and "keyboard_cat" as param
```

### using RegExp to validate params ###

```js
var specialNews = crossroads.addRoute('/news/{id}');
specialNews.matched.add(function(id){
  alert(id);
});
specialNews.rules = {
  id : /[0-9]+/ //match only numeric ids
};
crossroads.parse('/news/asd'); //won't match since ID isn't numeric
crossroads.parse('/news/5'); //will match `specialNews` and pass 5 as param to all listeners
```

### using functions to validate params ###

```js
var specialNews = crossroads.addRoute('/news/{id}');
specialNews.matched.add(function(id){
  alert(id);
});
specialNews.rules = {
  id : function(value, request, matches){
    return value === 'asd';
  }
};
crossroads.parse('/news/asd'); //will match
crossroads.parse('/news/5'); //won't match
```

### using arrays to validate params ###

```js
var specialNews = crossroads.addRoute('/news/{id}');
specialNews.matched.add(function(id){
  alert(id);
});
specialNews.rules = {
  id : ['asd', 5, 123, 23456, 'qwerty']
};
crossroads.parse('/news/asd'); //will match
crossroads.parse('/news/5'); //will match
crossroads.parse('/news/loremipsum'); //won't match
```

### manually checking if route match a string ###

```js
var myRoute = crossroads.addRoute('/foo/{id}');
var match = myRoute.match('/foo/bar'); //true
```

### disposing route ###

```js
var myRoute = crossroads.addRoute('/foo/{id}');
myRoute.dispose(); //remove route from crossroads and also remove all listeners from route.matched
```