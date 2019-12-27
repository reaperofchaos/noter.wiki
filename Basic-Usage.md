The Noter consists of two sections. The ChatScripts section at the top and the Noter Buttons section

# ChatScripts
Consists entirely of buttons that copy text to the clipboard. The Copied text is shown below the ChatScripts Section in the preview pain

All ChatScript buttons are defined in _Responses.json_ stored in _/Javascript/JSON/_. This file is basically just a large array of javascript objects
Each ChatScript object consists of a groupName, subGroup, and an array of button objects.

**groupName**
the first dropdown in the chatScript section on the left. 

**subGroup** 
the second dropdown that is hidden by default on the right side of the screen. It is made visible after selecting a group option

**buttons**
Buttons consists of an array of button objects and are arranged in rows of three. This behavior is defined in the _chatScripts.class.js_ 

###Button Objects
Each button object consists of a name, action, value and response.

**name**
The id of the button

**action**
This is the function called when clicked. It is going to be **copyit()** by default which just copies the response field to the clipboard

**value**
Text displayed on top of the button

**response**
Text that is copied to the clipboard

To add a new menu in the chatscripts option just add to the response array(stored in _/javascript/json/response.json_), by adding a comma and the response object below before the closing bracket ']'

<pre>
{  
  "groupName": "myNewGroup",  
  "subGroup": "" // left empty if you do not want a subGroup  
  "buttons": [  
               {  
                "name": "myFirstButtonName",  
                "action": "copyit()",  
                "value": "myFirstButtonName",  
                "response": "The text I want to copy"  
               },  
               {  
                "name": "mySecondButtonName",  
                "action": "copyit()",  
                "value": "mySecondButtonName",  
                "response": "The second text I want to copy"  
               },  
               ... and so on  
            ]  
}  
</pre>

***

# Noter Buttons
These are multi-purpose buttons that are defined in the _buttons.json_ file stored in _/javascript/json/_. Unlike the chatScripts buttons, these do not have to be buttons designed to copy text to the clipboard. They can create a form or table in a new bootstrap tab or open a web page in a new browser tab or pop up window. 

_Buttons.json_ consists of the buttons array, which consists of an array of objects similar to the _response.json_
Each object consists of a groupName, subGroup, subGroup2, type, and buttons array. 

**groupName**
the top level hierarchy of buttons. It is the name displayed next to a radio button that opens up show buttons below it. 

**subGroup **
the second level of buttons. It consists of buttons that can either open up to the lowest level of hierarchy or call any function or static method

**subGroup2**
the bottom level of buttons. These buttons can only call functions or static methods. No lower levels of buttons can be created

**type**
A mostly unused feature at this time. By default it is labelled "radioButton". The intention of this button is to override the default buttonGroup creation and set up a form instead of a group of buttons that could be used to create a search box  in the noterButton section instead of a new bootstrap tab. 

**buttons**
buttons is an array of button objects and are arranged in rows of three. This behavior is defined in the _chatScripts.class.js_
Each button object consists of a 
### name
The id of the button
### action
this is the function called when clicked. 
## Common actions

**NoterCategory.getLevel2Buttons(\"nameOfSubGroup\")** 
this function looks to the button json field where the subGroup is equal to "nameOfSubGroup" and the subGroup2 is empty or equal to "". It then creates a div with buttons found in the buttonsArray for that Buttons object.
**"NoterCategory.getLevel3Buttons(\"nameOfSubGroup\", \"nameOfSubGroup2\")"**
this function looks to the buttons object where the subGroup is equal to "nameOfSubGroup" and the subGroup2 is equal to "nameOfSubGroup2" It then creates a div with buttons found in the buttonsArray for that Buttons object.
**copyit()**
copies the value of response to the clipboard
**"NewForm.buildForm(\"nameOfForm\", \"nameOfClassWithFunctionCalled\")"**
This function creates a new bootstrap and builds a form using the form object stored in /javascript/json/forms.json and the form has a button that calls a static method of some sort in the class "nameOfClassWithFunctionCalled". 
###Overview of Forms.json object
The Forms.json object is an array of objects named formList. Each form object consists of
### name
This is the name of the form and what is searched for using NewForm.createForm("formName", "onClickFunctionClass")
### variables
These are the building blocks of the form stored in brackets like an array. Every variable is found in the formVariables.js file stored under /javascript/. Each formVariable returns a string of html code that can be easily inserted into the form. By default all form elements have line breaks after a certain number of columns defined in colCount. However, this behavior can be overriden by including multiple brackets
<pre>
"variables": [[button1, button2], [button3], [button4, button5]],
"colTotal": 1
</pre>
creates a form with 2 buttons followed by a line with one button followed by another line with two buttons
<pre>
"variables": [button1,button2, button3, button4, button5],
"colTotal": 1
</pre>
### functionName
This is the name of the function without any parameters stored in the class called as the second parameter of the buildForm object. It cannot contain any parentheses or parameters
<pre>
"functionName": "upsTracking"
</pre>
not 
<pre>
"functionName": "upsTracking()"
</pre>
### displayName
This is the name of the form listed above the preview field of the form. 
### colTotal
number of buttons before  a new line break is inserted
### preview
boolean value (true or false) that determines if the preview field should be displayed or not

**"Email.buildForm(\"MissedFirstContactEmailForm\", \"DDCM\")",**
A very similar function to the NewForm.buildForm function, but unlike newForm, it creates two buttons that call a copyit function. One response is the body of the email that copied. The second copy button copies the subject line of the email.
All email forms are defined in the file emails.json stored in /javascript/json/.

**"MiscTools.openTab(&quot;https://google.com/cm&quot;)" **
This function opens google.com in a new chrome tab

**"MiscTools.popitup(&quot;https://mozilla.com&quot;)"**
this function opens mozilla.com in a popup window

**Table.create_table(variableNameofTableObject)**
This function reads a table object named "variableNameofTableObject" and creates a new bootstrap tab with a table 
All Table objects consist of the following properties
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

**Gallery.build(imageList, galleryName, cols=3, id, height = 100, width = 100)**
This function creates a new tab with a group of images arranged in 3 columns.

**Any Static Method**
In the sample code, I created a javascript class called macAddressLookup stored in /javascript/classes/ that has the sole purpose of searching a macAddress object for the value of a macAddress to identify the manufacturer of the network card. In this class, there is a static method called buildForm that creates a new bootstrap tab and builds a form with an input box and a button that calls macAddressLookup.lookupMacAddress(). 
<pre>
action": "macAddressLookup.buildForm()"
</pre>
**classType**
defines the class of the button for the purposes of css. If copyit() is called, the class must be "copy" or it will not copy the value of response to the clipboard. 

**value**
the text displayed on top of the button

**response**
text that is copied to the clipboard

