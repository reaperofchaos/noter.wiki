# Gallery Object
![Gallery UML](https://github.com/reaperofchaos/noter/blob/master/javascript/classes/UML/Gallery.png)

# Gallery Methods
* *create()*
This method creates a table using the Image array imageList and the createRow method to arrange them in table rows of a certain column width
* *createRow(Image* currentElement, int colNo)*
This method creates html table rows of images using he ImageList and colNo attributes
* *static build({imageList, cols, id}, galleryName)*
This is the static method that takes a gallery object and a string used to create a label for the tab. The method creates the table of images, and creates a new tab. By using a gallery object, it is easy to create a json file with all of the gallery and image properties, rather than defining each property through Image and Gallery constructors. 

- 