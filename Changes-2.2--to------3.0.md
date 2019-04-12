* Simplified Initialization
```ruby
 ORD= ActiveOrient::Init.connect   database: , user:, server:, port:
 ActiveOrient::Model.keep_models_without_file = true
 ActiveOrient::OrientDB.new  model_dir: 
```

* ORD.`create_class`  
  The method `create_classes` is gone. ORD.`create_class` takes a list of symbols and returns the created Class-Constants. An optional block takes a **Class**.
```ruby
 > ORD.create_class( :a, :hugo, :Hugo_tester){ V }
  => [A, Hugo, HugoTester]
```
 * ORD.`create_vertex_class` and ORD.`create_edge_class`
 take a single symbol as well as a list of symbols

 * ORD.`add_item_to_property`
  has been removed. Use  `Model.property << item [,item, ..]` instead
 * Embedded Lists and -Sets can be manipulated with "<<"  (append) and "remove"
 * Support for unsaved List-Elements in Lists
>   `Model.property` << Model2.new( some_attribute: some_value ) 

   creates the Model2-Document and assigns it unidirectional to Model
 


   
 
 * ORD.`upsert` and ORD.`update` are not maintained anymore.

   Use `Model.upsert` and - Model.`update`

 * ORD.create_edge is removed

   Use Model.create_edge instead

 * _Edge-Model_.create_edge accept only simple (single) arguments. 
  Support for Arrays as arguments has been droped
 
 