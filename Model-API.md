Public API for ActivOrient::Base-Model Objects

Create
```ruby
ORD.create_class {class_name [, class_name , ...]} # String or Symbol    ## returns allocated class
Klass.create_class {class_name [, class_name}, ...]}                     ## creates inherited classes
# special cases
 V.create_class class_names                      # creates vertex classes
 E.create_class class_names                      # creates edge classes
```
