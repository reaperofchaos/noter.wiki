# Gallery Object
![Gallery UML](https://github.com/reaperofchaos/noter/blob/master/javascript/classes/UML/Gallery.png)

A Gallery object is just a table of Image objects with additional column count (colNo) and html id (id) properties.

# Gallery Methods
* *create()*
This method creates a table using the Image array imageList and the createRow method to arrange them in table rows of a certain column width
* *createRow(Image currentElement, int colNo)*
This method creates html table rows of images using he ImageList and colNo attributes
* *static build({Image imageList, int cols, string id}, galleryName)*
This is the static method that takes a gallery object and a string used to create a label for the tab. The method creates the table of images, and creates a new tab. By using a gallery object, it is easy to create a json file with all of the gallery and image properties, rather than defining each property through Image and Gallery constructors. 

# Gallery Usage
**Example Gallery Object in foxGallery.json**
<pre>
var foxes = {
	"imageList": [{
			"name": "Arctic fox",
			"src": "images/foxes/pexels-photo-208976.jpeg",
			"height": "150",
			"width": "150"
		},
		{
			"name": "Red fox",
			"src": "images/foxes/pexels-photo-247399.jpeg",
			"height": "150",
			"width": "150"
		},
		{
			"name": "Red fox 2",
			"src": "images/foxes/pexels-photo-1301172.jpeg",
			"height": "150",
			"width": "150"
		},
		{
			"name": "Black fox",
			"src": "images/foxes/photo-1547888413-5c8a8871d4bd.webp",
			"height": "150",
			"width": "150"
		},
		{
			"name": "Arctic fox 2",
			"src": "images/foxes/photo-1475698333997-927ba0aac3a1.webp",
			"height": "150",
			"width": "150"
		},
		{
			"name": "Arctic fox 3",
			"src": "images/foxes/photo-1484846274419-e64ecb2042b3.webp",
			"height": "150",
			"width": "150"
		},
		{
			"name": "Fennec fox",
			"src": "images/foxes/photo-1569247625012-49e746e882e1.webp",
			"height": "150",
			"width": "150"
		}
	],
	"cols": 3,
	"id": "foxGallery"
};
</pre>

**Resulting HTML**
```
<div id="foxGallery" class="undefined">
    <table class="table borderless table-sm">
        <tbody>
            <tr>
                <td>
                    <table class="table">
                        <tbody>
                            <tr>
                                <td style="text-align: center;">
                                    <img src="images/foxes/pexels-photo-208976.jpeg" alt="Arctic fox" onclick="getRecord('Arctic fox')" width="150" height="150">
                                    <br>
                                </td>
                            </tr>
                            <tr>
                                <td style="text-align: center;">
                                    Arctic fox
                                </td>
                            </tr>
                        </tbody>
                    </table>
                </td>
                <td>
                    <table class="table">
                        <tbody>
                            <tr>
                                <td style="text-align: center;">
                                    <img src="images/foxes/pexels-photo-247399.jpeg" alt="Red fox" onclick="getRecord('Red fox')" width="150" height="150">
                                    <br>
                                </td>
                            </tr>
                            <tr>
                                <td style="text-align: center;">
                                    Red fox
                                </td>
                            </tr>
                        </tbody>
                    </table>
                </td>
                <td>
                    <table class="table">
                        <tbody>
                            <tr>
                                <td style="text-align: center;">
                                    <img src="images/foxes/pexels-photo-1301172.jpeg" alt="Red fox 2" onclick="getRecord('Red fox 2')" width="150" height="150">
                                    <br>
                                </td>
                            </tr>
                            <tr>
                                <td style="text-align: center;">
                                    Red fox 2
                                </td>
                            </tr>
                        </tbody>
                    </table>
                </td>
            </tr>
            <tr>
                <td>
                    <table class="table">
                        <tbody>
                            <tr>
                                <td style="text-align: center;">
                                    <img src="images/foxes/photo-1547888413-5c8a8871d4bd.webp" alt="Black fox" onclick="getRecord('Black fox')" width="150" height="150">
                                    <br>
                                </td>
                            </tr>
                            <tr>
                                <td style="text-align: center;">
                                    Black fox
                                </td>
                            </tr>
                        </tbody>
                    </table>
                </td>
                <td>
                    <table class="table">
                        <tbody>
                            <tr>
                                <td style="text-align: center;">
                                    <img src="images/foxes/photo-1475698333997-927ba0aac3a1.webp" alt="Arctic fox 2" onclick="getRecord('Arctic fox 2')" width="150" height="150">
                                    <br>
                                </td>
                            </tr>
                            <tr>
                                <td style="text-align: center;">
                                    Arctic fox 2
                                </td>
                            </tr>
                        </tbody>
                    </table>
                </td>
                <td>
                    <table class="table">
                        <tbody>
                            <tr>
                                <td style="text-align: center;">
                                    <img src="images/foxes/photo-1484846274419-e64ecb2042b3.webp" alt="Arctic fox 3" onclick="getRecord('Arctic fox 3')" width="150" height="150">
                                    <br>
                                </td>
                            </tr>
                            <tr>
                                <td style="text-align: center;">
                                    Arctic fox 3
                                </td>
                            </tr>
                        </tbody>
                    </table>
                </td>
            </tr>
            <tr>
                <td>
                    <table class="table">
                        <tbody>
                            <tr>
                                <td style="text-align: center;">
                                    <img src="images/foxes/photo-1569247625012-49e746e882e1.webp" alt="Fennec fox" onclick="getRecord('Fennec fox')" width="150" height="150">
                                    <br>
                                </td>
                            </tr>
                            <tr>
                                <td style="text-align: center;">
                                    Fennec fox
                                </td>
                            </tr>
                        </tbody>
                    </table>
                </td>
            </tr>
        </tbody>
    </table>
</div>
```
**Resulting Gallery**

![Gallery Object Example](https://github.com/reaperofchaos/noter/blob/master/javascript/classes/UML/gallery_GalleryObject1.png)