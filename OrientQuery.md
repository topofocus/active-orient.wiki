`OrientSupport::OrientQuery`is a simple but effective tool to create valid queries, not only for **`ActiveOrient`**. Its primary intention is to provide a mechanism to include ruby-objects into 
custom queries and delegate the representation to `OrientQuery`. 

In particular, `Model Classes` are converted to `database-classnames`. `ActiveOrient::Model-Objects`
are represented through their `rrid`. Strings are correctly escaped.

#### The standard case: provide query items as arguments and compile using `to_s`
```ruby
>  Q= OrientSupport::OrientQuery
>  (q= Q.new from: TestQuery, where:{ a: 2 , c: 'ufz' }).to_s
 => "select  from test_query where a = 2 and c = 'ufz' " 
```
__*note:*__ We provide the ActiveOrient-Class to `from`. 

Supported formats: A single Object (TestQuery.first) or a String providing a database-classname or a `rid`. Thus a simple
``` ruby
> q.from TestQuery.first
 => "select  from #33:0 where a = 2 and c = 'ufz' " 
```
changes the scope of the query.

#### Interactive mode: Start with a minimum and develop on the fly
```ruby
> q =  Q.new
> q.from TestQuery          #=> "select  from test_query  "
> q.where << { a: 2}        #=> { changes the accessor »where« and returns the QueryObject }
> q.order << { name: :asc } #=> { same here                                                }
> q.projection << { "eval( 'amount * 120 / 100 - discount' )"=> 'finalPrice' }
> q.to_s    
  => "select eval( 'amount * 120 / 100 - discount' ) as finalPrice from test_query where a = 2 order by name asc"
```
__*note:*__ The `projection` is printed between `select` and `from` 

#### Incremental Development of Subqueries
  Subqueries are a powerful but sometimes confusing matter.

 *`OrientQuery`accepts itself as argument to `:from`*
 
```ruby
>  q =  OrientSupport::OrientQuery.new from: TestQuery, where:{ a: 2 , c: 'ufz' }
>  r =  OrientSupport::OrientQuery.new from: q , kind: 'traverse', projection: :day
>  r.to_s 
 => "traverse day from  ( select  from test_query where a = 2 and c = 'ufz'  )   "
```
 __*note:*__ The directive `kind: 'traverse' ` changes the default `select` keyword

#### Nodes

Vertices are connected through Edges. We call such connected Vertices »Nodes«. `OrientQuery` supports
queries following Edges. In terms of the query a Node can be adressed with an `inE(_edge_class_}.out`
or an `outE({edge_class}.in` expression in the `projection`part of the query.

This is exactly what `OrientQuery.nodes` supports.
> OrientQuery.nodes ( :in -or- **:out** , via: {Edge-Class}, where: {a conditon}, expand: {**true** -or- false} )
```ruby
> start_node = Date.new(2018,4,25).to_tg
> traverse_query = Q.new kind: 'traverse', from: start_node, while: '$depth <= 3'
> traverse_query.nodes :out, via: TG::GRID_OF, expand: false
>  => "traverse  outE('tg_grid_of').in  from #82:8927  while $depth <= 3 " 

> the_query = Q.new from: traverse_query, where: '$depth >=1
   => select  from  ( traverse  outE('tg_grid_of').in  from #82:8927  while $depth <= 3  )  where $depth >=1 
```

Expand enables the access of the contents of subqueries instead of their `rid`. Its commonly used when accessing nodes and the therefor the default of `nodes`
```ruby
> q= Q.new from: TestQuery, where:{ a: 2 , c: 'ufz' }
>  q.nodes
 => "select  expand (  outE().in  ) from test_query where a = 2 and c = 'ufz' " 
> q.nodes where: {type: 7}
 => "select  expand (  outE().in[ type = 7 ]  ) from test_query where a = 2 and c = 'ufz' " 
> q.nodes :in, where: {type: 7}
 => "select  expand (  inE().in[ type = 7 ]  ) from test_query where a = 2 and c = 'ufz' " 
> q.nodes :out, via: TestQuery, where: {type: 7}
 => "select  expand (  outE('test_query').in[ type = 7 ]  ) from test_query where a = 2 and c = 'ufz' " 
```
__*note:*__ `expand` overwrites other projections. 



## List of supported parameters

* `projection, from, let, where, order, group_by, unwind, skip`   are primary query elements
* `distinct, expand and modes` are included in `projection'
* any other parameter is added to `misc`

