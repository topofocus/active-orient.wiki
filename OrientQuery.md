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

Other possible formats: A single Object (TestQuery.first) or a String providing a database-classname or a `rid`. Thus a simple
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

#### Expand & Nodes

Expand enables the access of the contents of subqueries instead of their `rid`.

In terms of the query to build, its a simple projection.
> OrientQuery.expand 'something reasonable as string' 

A common solution to access connected nodes is provided through 
> OrientQuery.nodes ( :in -or- :out , Edge-Class, condition: {a conditon} )

```ruby
> q= Q.new from: TestQuery, where:{ a: 2 , c: 'ufz' }
>  q.nodes
 => "select  expand (  outE().in  ) from test_query where a = 2 and c = 'ufz' " 
> q.nodes condition: {type: 7}
 => "select  expand (  outE().in[ type = 7 ]  ) from test_query where a = 2 and c = 'ufz' " 
> q.nodes :in, condition: {type: 7}
 => "select  expand (  inE().in[ type = 7 ]  ) from test_query where a = 2 and c = 'ufz' " 
> q.nodes TestQuery, condition: {type: 7}
 => "select  expand (  outE('test_query').in[ type = 7 ]  ) from test_query where a = 2 and c = 'ufz' " 
```
__*note:*__ `expand` overwrites other projections. 

If one tries to mix it with other projections, OrientDB returns an error » Cannot execute a query with expand() together with other projections«.

__*In Action:*__ Take a look at the modelfile 'model/tg/tag.rb' in the [Time-Graph Plugin](https://github.com/topofocus/orientdb_time_graph)

## List of supported parameters

* `projection, from, let, where, order, group_by, unwind, skip`   are primary query elements
* `distinct, expand and modes` are included in `projection'
* any other parameter is added to `misc`