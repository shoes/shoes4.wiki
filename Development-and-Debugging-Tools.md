# Debugging
To help track down memory leaks from SWT objects, require the leak hunter in your app:

```ruby
# my_leaky_app.rb
require 'shoes/swt/tooling/leak_hunter'

Shoes.app do
  para "When you close this app, you'll get a report on SWT objects that may be leaking"
end
```

And run it:

    bin/shoes path/to/my_leaky_app.rb

Now hunt down those leaks!