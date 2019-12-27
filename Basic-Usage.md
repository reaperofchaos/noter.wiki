The Noter consists of two sections. The ChatScripts section at the top and the Noter Buttons section

# ChatScripts
Consists entirely of buttons that copy text to the clipboard. The Copied text is shown below the ChatScripts Section in the preview pain

All ChatScript buttons are defined in Responses.json stored in /Javascript/JSON/. This file is basically just a large array of javascript objects
Each object consists of a
### groupName
the first dropdown in the chatScript section on the left. 
### subGroup 
the second dropdown that is hidden by default on the right side of the screen. It is made visible after selecting a group option
### buttons
buttons is an array of button objects and are arranged in rows of three. This behavior is defined in the chatScripts.class.js 
Each button object consists of a 
### name
The id of the button
### action
this is the function called when clicked. It is going to be copyIt() by default which just copies the response field to the clipboard
### value 
the text displayed on top of the button
### response
text that is copied to the clipboard

To add a new menu in the chatscripts option just add to the response array(stored in /javascript/json/response.json), by adding a comma and the response object below before the closing bracket ']'
<pre>
{  
  "groupName": "myNewGroup",  
  "subGroup": "" // left empty if you do not want a subGroup  
  "buttons": [  
               {  
                "name": "myFirstButtonName",  
                "action": "copyIt()",  
                "value": "myFirstButtonName",  
                "response": "The text I want to copy"  
               },  
               {  
                "name": "mySecondButtonName",  
                "action": "copyIt()",  
                "value": "mySecondButtonName",  
                "response": "The second text I want to copy"  
               },  
               ... and so on  
            ]  
}  
</pre>