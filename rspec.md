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