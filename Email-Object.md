### Overview of Emails.json object
The Emails.json object is an array of objects named _emailList _. Each form object consists of

![Email UML](https://github.com/reaperofchaos/noter/blob/master/javascript/classes/Email.class.js)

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

**subject**

A string that will be copied in a second preview field that is intended to provide text to be copied into an emails subject field

# Basic Usage

**Example Email found in emails.json**

<pre>
var emailList = [
	{
		"name": "helloEmailForm",
		"variables": [
			"frmRecipienetName",
			"frmSenderName",
		],
		"functionName": "helloEmail",
		"displayName": "Greeting Email",
		"colTotal": "1",
		"preview":true,
		"subject": "Greetings"
	}
];
</pre>

**Resulting HTML**

``` 
<div class="tab-pane active" id="helloEmail_form" name="2">
    <form name="helloEmailForm" action="SampleEmails.helloEmail(2).php">
        <table class="table borderless">
            <tbody>
                <tr>
                    <td>
                        <label for="recipientName_2">Recipient: </label>
                        <input type="text" id="recipientName_2" name="toName">
                    </td>
                </tr>
                <tr>
                    <td>
                        <label for="senderName_2">Sender: </label>
                        <input type="text" id="senderName_2" name="sender">
                    </td>
                </tr>
            </tbody>
        </table>
        <br>
        <input class="copy" id="formCreate" type="button" value="Create" onclick="SampleEmails.helloEmail(2)">
    </form>
    <br>
    <br>
    <p id="templateName_2" class="templateName">Greeting Email</p>
    <p id="Preview_2" class="Preview"></p>
    <input class="copy" value="Create Subject Line" id="subjectCreate_2" type="button" onclick="copyit(&quot;Greetings&quot;, &quot;subject&quot;, destination = &quot;subject2&quot;)">
    <br>
    <br>
    <p id="templateName_subject2" class="templateName">Greeting Email</p>
    <p id="Preview_subject2" class="Preview"></p>
</div>
```

**Resulting Form**
![Email Object Example](https://github.com/reaperofchaos/noter/blob/master/javascript/classes/UML/email_EmailObject1.png)