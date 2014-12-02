The new shoes is built to be extensible, with multiple possible backends. This has resulted in a number of separate gems being broken out from what used to be one monolith shoe(s).

* `shoes` installs the default shoes backend (currently `shoes-swt`) and everything necessary to run it. Your default "feel happy shoes experience", it's a meta-gem with no real code in it.
* `shoes-core`, is the pure ruby guts of shoes. Anything that a backend would need lives there, including the DSL, executables and code for picking between separate backends.
* `shoes-swt` the current default backend, implemented on JRuby + SWT. This gem has its own executable, which the backend picking logic in `shoes-core` is able to select and run.
* `shoes-manual` a separate repo and gem with the content and (optionally) Shoes app code for running the Shoes manual. http://github.com/shoes/shoes-manual
* `shoes-highlighter` a code highlighter in Ruby, extracted from Hackety-Hack and used by `shoes-manual`. http://github.com/shoes/shoes-highlighter