### Overview of Emails.json object
The Emails.json object is an array of objects named _emailList _. Each form object consists of

![Forms UML](https://github.com/reaperofchaos/noter/blob/master/javascript/classes/UML/Form.png)

**name**

This is the name of the Email and what is searched for using **Email.buildForm("formName","onClickFunctionClass")**

**variables**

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

**displayName**

This is the name of the form listed above the preview field of the form. 

**colTotal**

number of buttons before  a new line break is inserted

**preview**

boolean value (true or false) that determines if the preview field should be displayed or not

# Basic Usage

**Example Email found in emails.json**

<pre>
var formList = [{
		"name": "removeWhiteSpaceForm",
		"variables": ["frmNoSpace"],
		"functionName": "removeWhiteSpace",
		"displayName": "Remove White Space",
		"colTotal": "1"
	},	
];
</pre>

**Resulting HTML**

``` 
   <form>
     <table class="table borderless">
       <tbody>
          <tr>
            <td><label for="fixWS_2">Fix white Space: </label>
	        <input type="text" id="fixWS_2" name="fixWS">	<br>
		<label for="removeChar_2">Also Remove This: </label>
		<select name="removeChar" class="removeCharClass_2" id="removeChar_2">
		      <option id=":">:</option>
		      <option id=":">:</option>
	              <option id="_">_</option>
		      <option id="-">-</option>
		</select>
           </td>
         </tr>
       </tbody>
     </table>
     <input class="copy" id="formCreate" type="button" value="Create" onclick="Tools.removeWhiteSpace(2)">
   </form>
```

**Resulting Form**
![Form Object Example](https://github.com/reaperofchaos/noter/blob/master/javascript/classes/UML/forms_NewFormObject1.png)