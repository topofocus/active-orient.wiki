Edges provide bidirectional Links. They are easily handled
```ruby
  ORD.create_vertex_class :the_vertex 	# -->  TheVertex
  ORD.create_edge_class  :the_edge      # -->  TheEdge

  start = TheVertex.create something: 'nice'
  the_end  = TheVertex.create something: 'not_nice'
  the_edge = TheEdge.create attributes: {transform_to: 'very bad'},
			       from: start,
			       to: the_end
```
Edges are connected to vertices by »in« and »out«-Methods.
Inheritance is maintained on the class-level. **Attention: in_ and out_-Attributes just
reflect the morphology, to reveal their oo-behavior, the database has to be queried.**

i.e.
```ruby
  ORD.create_class( top_edge ) { THE_EDGE }
  ORD.create_class( on_top_edge ) { TOP_EDGE }

  ON_TOP_Edge.create  from: start, to: the_end 
  => [#<TOP_EDGE:0x00000001d92f28 @metadata= ... ]
```

Bidirectional links are displayed and retrieved by
```ruby
  start.edges	  # :in | :out | :all 
   => ["#73:0"] 
  
  start.edges(:out).map &:from_orient
  => [#<TOP_EDGE:0x00000001d92f28 @metadata= ... ]

```


The create-Method of Edge-Classes takes a block. Then all statements are transmitted in batch-mode.
Assume, Vertex1 and Vertex2 are Vertex-Classes and TheEdge is an Edge-Class, then
```ruby
  record1 = (1 .. 100).map{|y| Vertex1.create testentry: y  }
  record2 = (:a .. :z).map{|y| Vertex2.create testentry: y  }
  edges = TheEdge.create attributes: { study: 'Experiment1'} do  | attributes |
   # map returns an array, which is further processed by #create_edge 
    ('a'.ord .. 'z'.ord).map do |o| 
	  { from: record1.find{|x| x.testentry == o },
	    to:  record2.find{ |x| x.testentry.ord == o },
	    attributes: attributes.merge( key: o.chr ) }
      end  
```
connects the vertices and provides a variable "key" and a common "study" attribute to each edge.
