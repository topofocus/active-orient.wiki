## Plain Vanilla
start the ActiveOrientConsole
```ruby
ORD.execute( transaction: false){ "CREATE CLASS tnt" }
=> INFO->CREATE CLASS tnt

Tnt
=> NameError (uninitialized constant Tnt)
```
The database class is created. ActiveOrient is notified. But the class is not accessible.


## Create API

ActiveOrient provides a  simple API to create classes and class-hierarchies

> ORD.create_class(class_name or list_of class_names ){ BaseClass }

 ```ruby
ORD.create_class        'class_document_name'  # creates a basic document-class 
                                               # and maps it to ClassDocumentName
ORD.create_vertex_class 'vertex_name'          # creates a vertex-class
                                               # and maps it to VertexName
ORD.create_edge_class   'edge_name'            # creates an edge-class, providing bidirectional links between documents
29.03.(08:08:46) INFO->CREATE CLASS edge_name EXTENDS E
 => EdgeName 

```
Create multiple database-classes at once and display hierarchy and existing Ruby-Classes
```ruby
ORD.create_class(:base, :first_list, :second_list ){ V }
29.03.(06:19:08) INFO->CREATE CLASS base EXTENDS V
29.03.(06:19:09) INFO->CREATE CLASS first_list EXTENDS V
29.03.(06:19:09) INFO->CREATE CLASS second_list EXTENDS V
 => [Base, FirstList, SecondList] 

puts ORD.class_hierarchy.to_yaml
---
- E
- - V
  - - base
    - first_list
    - second_list

puts ActiveOrient::show_classes
---------------------------------------------
Database Class  ->  ActiveOrient ClassName
---------------------------------------------
              E ->  E
              V ->  V
           base ->  Base
     first_list ->  FirstList
    second_list ->  SecondList
---------------------------------------------

```
### Inheritance

The creation of extended classes is not limited to `E` and `V`. 
```ruby
  ORD.create_class  :sector
  ORD.create_class(  :industry, :category, :subcategory ){ Sector }
  
  Industry.create name: 'Communications'   #--->   Create an Industry-Record with the attribute "name"
  Sector.where  name: 'Communications'	   #--->   an Array with the Industry-Object
  => [#<Industry:0x0000000225e098 @metadata= (...) ] 
 ```

### Naming-Convention

The name given in the `create-class`-Statement becomes the DatabaseClassname. 

The default action is to camelizeit, ie:  `ORD.create_class(:hut_ab)` generates a Ruby-Class `HutAb`. 

This can be customized in the `naming_convention`-class-method.

To change the Ruby-Class-Name to uppercase put this method to `model/e.rb`
```ruby

class E 
      def self.naming_convention name=nil
          name.present? ? name.upcase : ref_name.upcase
      end
end
```
The database classes are not touched. 


  