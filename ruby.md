* debugging with pry

  `require pry; binding.pry`

* idiom for creating a subclass

  `Class.new(Grape::API)`

  or, more commonly for creating custom exceptions:

  `InvalidPageLayout = Class.new(StandardError)`

  [Heres a further explanation](http://blog.rubybestpractices.com/posts/gregory/anonymous_class_hacks.html).