* `ORD.create_class`  
  The method `create_classes` is gone. `ORD.create_class` takes a list of symbols and returns the created Class-Constants. An optional block takes a **Class**.
```ruby
 > ORD.create_class( :a, :hugo, :Hugo_tester){ V }
  => [A, Hugo, HugoTester]
```
 * ORD.create_vertex_class and ORD.create_edge_class
 take a single symbol as well as a list of symbols