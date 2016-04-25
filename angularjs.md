- How to provide stubs/mocks for dependencies of services when the service under test is resolved via the injector

$provide.value is the answer, must occur within module loading as $provide is only available before injection occurs.

<pre>
  beforeEach(module('app', function($provide){
    $provide.value('$window', {});
  }));
 
  beforeEach(inject(function ($injector) {
    service = $injector.get('SERVICE_UNDER_TEST');
  }));
</pre>

- promise chaining with functions that don't normally return a promise

<pre>
  this.doSomethingThatReturnsAPromise()
    .then(function(data){ return doSomethingThatDoesntNormallyReturnPromise(); })
    .catch(function(err){ ... });
  
  function doSomethingThatDoesntNormallyReturnPromise(){
    return $q(function(resolve, reject){
  	...
    });
  }
}
</pre>