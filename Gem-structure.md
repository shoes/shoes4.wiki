The new shoes is built to be extensible and with multiple possible backends. Resulting is the current gem structure to separate the concerns:

* `shoes` which is just around to depend on `shoes-swt`, or whatever current backend is our default. Your default "feel happy shoes experience"
* `shoes-dsl`, which has all the guts of today's `shoes-dsl` and `shoes`  - the pure ruby parts of shoes. Anything that a backend would need lives there. We could break it up, but if backends will need all the bits, I don't see a reason to split it.
* `shoes-swt` the backend, just like it was before. It will need to install an executable.