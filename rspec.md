`describe Car do`
  `describe "#start" do `
    `let(:engine) { double('engine') } `
  	`specify { @user.should be_valid }  `
	
    `it "sends a welcome message" do `
      `engine.should_receive(:start)`
    `end`
  `end`
`end`