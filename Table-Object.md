# Table Object
Table objects consist of the following properties name, and rows, which is an array of row objects each with a property_name and property_value.


![Table UML](https://github.com/reaperofchaos/noter/blob/master/javascript/classes/UML/Table.png)

### name
This is the name of the table and it is stored in the table's id attribute
### rows
This consists of an array of objects with a property_name and property_value which are stored in the first and second cell of the table row respectively
<pre>
"name": "myTableOfContents"
"rows": [
         {
          "property_name": "Chapter 1",
          "property_value": "The beginning"
         },
         {
          "property_name": "Chapter 2",
          "property_value": "The saga continues"
         },
         {
          "property_name": "Chapter 3",
          "property_value": "The beginning of the end"
         },
         {
          "property_name": "Chapter 4",
          "property_value": "This is the end"
         }
       ]  
 }
 </pre>
 <table>
  <tr>
      <td>Chapter 1</td>
      <td>The Beginning</td>
   </tr>
   <tr>
      <td>Chapter 2</td>
      <td>The Saga Continues</td>
   </tr>
   <tr>
      <td>Chapter 3</td>
      <td>The Beginning of the End</td>
   </tr>
   <tr>
      <td>Chapter 4</td>
      <td>The End</td>
   </tr>
</table>
