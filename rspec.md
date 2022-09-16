## Example spec

<pre>
describe Car do
  let(:engine) { double('engine') } 
  subject { Car.new(engine) }

  describe "#start" do 
    before(:each) { @subject.start }  
    specify  { expect(engine).to receive(:start) }
  end
end
</pre>

## Run a tagged set of examples

[Examples can be defined with an optional second parameter used as a tag.](https://www.relishapp.com/rspec/rspec-core/v/2-12/docs/command-line/tag-option)

## Run a specific spec
```
 rspec --format documentation ./spec/my_spec.rb
```