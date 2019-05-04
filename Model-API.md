Public API for ActivOrient::Base-Model Objects

Create a database class  (ORD: Points to the OrientDB-Instance)
```ruby
ORD.create_class {class_name [, class_name , ...]} # String or Symbol    ## returns allocated class
Klass.create_class {class_name [, class_name}, ...]}                     ## creates inherited classes
# special cases
 V.create_class class_names                      # creates vertex classes
 E.create_class class_names                      # creates edge classes
```

Creation and update of a single document

```ruby
 V.create_class :t 
 t = T.create  property: value , (...)          # creates a document, attributes go into the Hash
 t.update  property: value                     # updates the document, 
```
