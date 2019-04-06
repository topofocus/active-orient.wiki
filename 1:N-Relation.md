OrientDB provides two solutions to achive a RDBMS 1:n relation
1. Create two classes and link the directly
1. Create two vertex-classes and connect them via an edge-class
2. Create a vertex-class and embed another class through an `:embeddedlist` property

## 1:n Direct Linking
Instead of joining database classes (the classic RDMS approach) orientdb provides a schema based  direct linking feature. 

First create a proper schema
``` ruby
 ORD.create_vertex_class :base, :first_list 
 Base.create_property  :first_list,  type: :link_list, linked_class: FirstList
 Base.create_property  :label, index: :unique
```
Then fill it with data
``` ruby 
 (0 .. 9).each do | b |
    Base.create( label: b, first_list: []) do | created_record |
         (0..9 ).map do | c |
                created_record.first_list << FirstList.create( label: c )
          end
     end
 end
```
The record can inspected and accessed in the usual manner
```ruby
 > Base.first
 => #<Base:0x0000000002bf0570 @metadata={:type=>"d", :class=>"base", :version=>11, :fieldTypes=>"first_list=z", :cluster=>25, :record=>0}, 
    @attributes={:first_list=>["#33:0", "#34:0", "#35:0", "#36:0", "#37:0", "#38:0", "#39:0", "#40:0", "#33:1", "#34:1"], :label=>0, :created_at=>Sat, 06 Apr 2019 06:10:01 +0000}> 
>  pp Base.first.first_list.to_human
["<FirstList: label : 0 >",
 "<FirstList: label : 1 >",
 "<FirstList: label : 2 >",
 "<FirstList: label : 3 >",
  (...)
 "<FirstList: label : 9 >"]

> Base.first.first_list.where( label: 6).to_human
 INFO->select  from  ( select expand( first_list) from #25:0   )  where label = 6 
 => ["<FirstList: label : 6 >"] 

> Base.first.first_list.where( 'label < 6 and label >4').to_human
 INFO->select  from  ( select expand( first_list) from #25:0   )  where label < 6 and label >4 
 => ["<FirstList: label : 5 >"] 

 

```




## 1:n through a graph

```ruby
