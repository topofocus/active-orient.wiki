* OrientQuery:  (Match-Syntax) methods connect and statement return an OrientQuery-Object instead of a Matchstatement.  
* Delete:  Class#delete, Vertex#delete removed any record when called without a condition. Now: `all: true` is required
``` ruby
  SoemClass.delete all: true   # leads to an empty class
```
