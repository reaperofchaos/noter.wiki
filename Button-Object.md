![Button UML](https://github.com/reaperofchaos/noter/blob/master/javascript/classes/UML/Button.png)
### Button Objects
Each button object consists of a name, action, value and response.

* **name**

  The id of the button

* **action**

  This is the function called when clicked. In the _response.json_ file, the default action is copyit(). 

* **value**

  Text displayed on top of the button

* **response**

  Text that is copied to the clipboard


# Common actions

* **NoterCategory.getLevel2Buttons(\"nameOfSubGroup\")** 

  This function looks to the button json field where the subGroup is equal to "nameOfSubGroup" and the subGroup2 is empty 
  or equal to **""**. It then creates a div with buttons found in the buttonsArray for that Buttons object.

* **NoterCategory.getLevel3Buttons(\"nameOfSubGroup\", \"nameOfSubGroup2\")**

  This function looks to the buttons object where the **subGroup** is equal to "nameOfSubGroup" and the **subGroup2** is 
  equal to "nameOfSubGroup2" It then creates a div with buttons found in the buttons array for that **Button** object.

* **copyit()**

  copies the value of response to the clipboard

* **NewForm.buildForm(\"nameOfForm\", \"className\")**

  This function creates a new bootstrap tab and builds a form using the form object stored in 
  _/javascript/json/forms.json_ and the form has a button that calls a static method in a class.

  <a href="https://github.com/reaperofchaos/noter/wiki/Forms-Object">Form Object Documentation</a> 

* **Email.buildForm(\"MissedFirstContactEmailForm\", \"DDCM\")**
  A very similar function to the **newForm.buildForm** function, but unlike **newForm**, it creates two buttons that call 
  a **copyit **function. One response is the body of the email that copied. The second copy button copies the subject line 
  of the email. 
  All email forms are defined in the file _emails.json_ stored in _/javascript/json/_.

* **MiscTools.openTab(&quot;https://google.com&quot;)**
  This function opens google.com in a new chrome tab

* **MiscTools.popitup(&quot;https://mozilla.com&quot;)**
  This function opens mozilla.com in a popup window

* **Table.create_table(variableNameofTableObject)**
  Creates a table using a table object. Usually stored in a _.json_ file in _/javascript/json/_ folder. 
   
   <a href="https://github.com/reaperofchaos/noter/wiki/Table-Object">Table Object Documentation</a>

* **Gallery.build(imageList, galleryName, cols=3, id, height = 100, width = 100)**

  <a href="https://github.com/reaperofchaos/noter/wiki/Gallery-Object">Gallery Object</a>

  This function creates a new tab with a group of images arranged in 3 columns.

* **Any Static Method**

In the sample code, I created a javascript class called macAddressLookup stored in /javascript/classes/ that has the sole purpose of searching a macAddress object for the value of a macAddress to identify the manufacturer of the network card. In this class, there is a static method called buildForm that creates a new bootstrap tab and builds a form with an input box and a button that calls macAddressLookup.lookupMacAddress(). 
<pre>
"action": "macAddressLookup.buildForm()"
</pre>

**classType**
defines the class of the button for the purposes of css. If **copyit()** is called, the class must be **"copy"** or it will not copy the value of response to the clipboard. There is an event handler in **/javascript/classes/startnoter.js** that listens to all elements with a copy class that is needed to make the copy function work. 

**value**
the text displayed on top of the button

**response**
The text that is copied to the clipboard

# Button Usage
**Example Button Object in response.json**
<pre>
var response = [{
		"groupName": "General",
		"subGroup": "",
		"buttons": [{
				"name": "hello",
				"action": "copyit()",
				"classType": "copy",
				"value": "Hello",
				"response": "Hello, how can I help you today?"
			},
                        .. and so on
                       ]
},
 .. and so on
]
</pre>

**Resulting HTML**

```<button name="hello" class="copy" onclick="copyit(&quot;Hello, how can I help you today?&quot;, &quot;Hello&quot;, 1)"> Hello</button>```

**Resulting ChatScript Button**

![Response Button Object](https://github.com/reaperofchaos/noter/blob/master/javascript/classes/UML/response_ButtonObject1.png)

**Example Button Object in buttons.json**

<pre>
  var buttons = [{
		"groupName": "Notes",
		"subGroup": "l1Example1",
		"subGroup2": "",
		"type": "radioButton",
		"buttons": [{
				"name": "l2Example1",
				"action": "NoterCategory.getLevel3Buttons(\"l1Example1\", \"l2Example1\")",
				"classType": "tablinks",
				"value": "l2Example1",
				"response": ""
			},
                        ... And so on
                       ]
     },
        ..and other button groups
     ]
</pre>

**Resulting HTML**
```
<button name="l2Example1" class="tablinks" onclick="NoterCategory.getLevel3Buttons(&quot;l1Example1&quot;, &quot;l2Example1&quot;)">l2Example1</button>
```

**Resulting Noter Button**

![Buttons Button Object](https://github.com/reaperofchaos/noter/blob/master/javascript/classes/UML/buttons_ButtonObject1.png)



