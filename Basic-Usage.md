
# Folder Structure
![Folder Structure](https://github.com/reaperofchaos/noter/blob/master/javascript/classes/UML/noterFolderStructure.png)

The Noter is loaded by clicking on the Noter.html file. This file provides the layout of divs for various elements that can be added to it. These div elements are populated using the startNoter.js file stored in the /javascript/classes/ folder. This folder calls the necessary classes on load to build the various elements and creates the event listeners needed for various elements like the copy buttons. 
The Noter makes use of the Bootstrap 4 and JQuery(strictly for Bootstrap) libraries. 
All classes needed to create the Noter are stored in the _/javascript/classes/_ folder. I have listed the required classes in the above diagram.
The _/javascript/json/_ folder stores json files that can be used to edit the various buttons, and forms in the Noter. 

# Layout
The Noter consists of two sections. a Chat Scripts section at the top. This section consists of a drop down that can change the buttons displayed. It also has a hidden sub group dropdown that is made visible when certain drop downs are selected. Then below the dropdown are a variety of buttons that are designed to copy text to the noter. The buttons and dropdowns that are available in this section can be edited using the _response.json_ file in  _/javascript/json/_ folder. 

The second section is the Noter Buttons section below. This section consists of a series of radio buttons that will then create various groups of buttons that can copy text, create bootstrap tabs, open windows or call just about any static method that is defined in a JavaScript class. The buttons in this section can be edited using the _buttons.json_ file in 
_/javascript/json/_ folder.

## ChatScripts
![Chat Scripts Section](https://github.com/reaperofchaos/noter/blob/master/javascript/classes/UML/ChatScripts.png)
Consists entirely of buttons that copy text to the clipboard. The Copied text is shown below the ChatScripts Section in the preview pain

All ChatScript buttons are defined in _Responses.json_ stored in _/Javascript/JSON/_. This file is basically just a large array of javascript objects
Each ChatScript object consists of a groupName, subGroup, and an array of button objects.

**groupName**

the first dropdown in the chatScript section on the left. 

**subGroup** 

the second dropdown that is hidden by default on the right side of the screen. It is made visible after selecting a group option

**buttons**

Buttons consists of an array of button objects and are arranged in rows of three. This behavior is defined in the _chatScripts.class.js_ 
[Buttons Object](https://github.com/reaperofchaos/noter/wiki/Button-Object)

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

# ChatButton Usage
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

**Resulting ChatButton Button**

![Response Button Object](https://github.com/reaperofchaos/noter/blob/master/javascript/classes/UML/response_ButtonObject1.png)


## Noter Buttons
![Noter Buttons Section](https://github.com/reaperofchaos/noter/blob/master/javascript/classes/UML/noterButtons.png)
These are multi-purpose buttons that are defined in the _buttons.json_ file stored in _/javascript/json/_. Unlike the chatScripts buttons, these do not have to be buttons designed to copy text to the clipboard. They can create a form or table in a new bootstrap tab or open a web page in a new browser tab or pop up window. 

_Buttons.json_ consists of the buttons array, which consists of an array of objects similar to the _response.json_
Each object consists of a groupName, subGroup, subGroup2, type, and buttons array. 

**groupName**  

the top level hierarchy of buttons. It is the name displayed next to a radio button that opens up show buttons below it. 

**subGroup**  

the second level of buttons. It consists of buttons that can either open up to the lowest level of hierarchy or call any function or static method

**subGroup2**  

the bottom level of buttons. These buttons can only call functions or static methods. No lower levels of buttons can be created

**type**  

A mostly unused feature at this time. By default it is labelled "radioButton". The intention of this button is to override the default buttonGroup creation and set up a form instead of a group of buttons that could be used to create a search box  in the noterButton section instead of a new bootstrap tab. 

**buttons**  

buttons is an array of button objects and are arranged in rows of three. 

[Buttons Object](https://github.com/reaperofchaos/noter/wiki/Button-Object)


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

**Resulting Noter Button**

![Buttons Button Object](https://github.com/reaperofchaos/noter/blob/master/javascript/classes/UML/buttons_ButtonObject1.png)

**Resulting HTML**

```<button name="l1Example1" class="tablinks" onclick="NoterCategory.getLevel2Buttons(&quot;l1Example1&quot;)">Level 1 Example 1</button>```