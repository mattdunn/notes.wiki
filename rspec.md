<pre>
describe Car do
  describe "#start" do 
    let(:engine) { double('engine') } 
    subject { new Car(engine) }
    specify { @subject.start }  
	
    it "sends a welcome message" do 
      expect(engine).to receive(:start)
    end
  end
end
</pre>