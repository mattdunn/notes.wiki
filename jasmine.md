<pre>
describe('Car', function() {
  var car, engine;

  beforeEach(function() {
	engine = jasmine.createSpyObj('engine', ['start']);
	car = new Car(engine);
  });

  describe('when the car is started', function() {
    beforeEach(function(){
	  car.start();
	});
	
    it('the engine is started', function() {
      expect(engine.start).toHaveBeenCalled();
    });
  });
});
</pre>