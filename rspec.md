<pre>
describe Car do
  describe "#start" do 
    let(:engine) { double('engine') } 
  	specify { @user.should be_valid }  
	
    it "sends a welcome message" do 
      expect(engine).to receive(:start)
    end
  end
end
</pre>