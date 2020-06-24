# Welcome to the register-application wiki!

This page will explain how the code works for this project.
## The HTML
**code:**
[`form`](https://www.w3schools.com/html/html_forms.asp)
[`action attribute`](https://www.w3schools.com/tags/att_form_action.asp)
[`method attribute`](https://www.w3schools.com/tags/att_form_method.asp)
[`radio button`](https://www.w3schools.com/tags/att_input_type_radio.asp)
[`checkbox`](https://www.w3schools.com/tags/att_input_type_checkbox.asp)
[`submit() method`](https://www.w3schools.com/jsref/met_form_submit.asp)
***

 The Html document contains the HTML and Javascript code for the project. There is also a link to the css for the page. In the head section you will find the meta elements, title element, link element and finally the script element that allows the use of JavaScript.

 In the body of the page, there is a main element that contains the registration form. The form contains the action attribute,  method attribute, name attribute, and an id attribute. When the form is submitted it is processed URI that the `action attribute` refers to. This is accomplished by using the `method attribute` with an http get method to append the form data to the URI of the action attribute. Inside the form are the form controls that will be used to gather the user information. After the form, there is an h2 element and a table element that will be used to display the errors for the application.

## The JavaScript
**code**:
[`use strict`](https://www.w3schools.com/js/js_strict.asp)
[`function expression`](https://developer.mozilla.org/en-US/docs/web/JavaScript/Reference/Operators/function)
[`if else conditional statement`](https://www.w3schools.com/js/js_if_else.asp)
[`Js Best Practices`](https://www.w3schools.com/js/js_best_practices.asp)
[`JS Style guide`](https://www.w3schools.com/js/js_conventions.asp)
[`checkbox checked property`](https://www.w3schools.com/jsref/prop_checkbox_checked.asp)
[`firstChild property`](https://www.w3schools.com/JSREF/prop_node_firstchild.asp)
[`nodeValue property`](https://www.w3schools.com/jsref/prop_node_nodevalue.asp)


***

At the start of the file, `use strict` is declared along with the the $ variable that creates the shorthand for getting an elementById.
At the bottom of the page an onload event handler sets the onclick events for the page.
Back to the top of the page, there is a function expression that will handle the click event for the register button. The first step is to initialize the variables that are going to be used in the code. Because the error messages are going to be displayed in a table a few critical variables need to be set. a header variable with an empty string, an html variable that will contain the html for the page, a variable named required that will contain a span element, and a msg variable that contains the error message.
Next, the values from the form at placed in their own variables with similar names. In order to get the radio button value, 3 if statements are created that will check the `checked attribute` to set the contact variable. Following this, the checked attribute is used once more to return true or false for the terms checkbox.

The validation is done with if statement that compare the variables to an empty string, if they are empty strings, the corresponding variable is set the required variable and the header is equal to the msg variable. This will display the error messages to the inputs that need to be fixed.

After the validation is done, the table is created. The h2 element text which is an empty string is set to the value of the header by chaining the `firstChild` and `nodeValue properties` of the DOM. Then if the header is equal to the msg variable that means that the validation check failed and the table is created by concatenating the html variable with table elements to create the body of the table. after the table elements are created, they are placed inside the form by the innerHTML property.

If there are no errors the table remains empty, and the form submits using the `submit() method` of the form.

Last, there is a function expression that resets the values of the form.