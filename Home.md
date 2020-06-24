# Welcome to the register-application wiki!

This page will explain how the code works for this project.
## The HTML
**code:**
[`form`](https://www.w3schools.com/tags/att_input_disabled.asp)
[`form`](https://www.w3schools.com/tags/att_input_disabled.asp)
[`form`](https://www.w3schools.com/tags/att_input_disabled.asp)
***

 The Html document contains the HTML and Javascript code for the project. There is also a link to the css for the page. In the head section you will find the meta elements, title element, link element and finally the script element that allows the use of JavaScript.

 In the body of the page, there is a main element that contains the registration form. The form contains the action attribute,  method attribute, name attribute, and an id attribute.

## The JavaScript
**code**:
[`use strict`](https://www.w3schools.com/js/js_strict.asp)
[`event handler`](https://developer.mozilla.org/en-US/docs/web/JavaScript/Reference/Operators/function)
[`if else conditional statement`](https://www.w3schools.com/js/js_if_else.asp)
[`Js Best Practices`](https://www.w3schools.com/js/js_best_practices.asp)
[`JS Style guide`](https://www.w3schools.com/js/js_conventions.asp)
[`this`](https://www.w3schools.com/js/js_this.asp)
[`hasAttribute method of the HTML DOM`](https://www.w3schools.com/jsref/met_element_hasattribute.asp)
[`removeAttribute method of the HTML DOM`](https://www.w3schools.com/jsref/met_element_removeattribute.asp)
[`getElementsByTagName`](https://www.w3schools.com/jsref/met_document_getelementsbytagname.asp)
***

The JavaScript will be used to toggle the display of the divs and the plus/minus signs. At the top of the page strict mode is enabled and so is the $ function that returns the id of an element. In order to get the toggle to work, an onload event handler will be used to get the elements in variables. The first statement gets all the elements with the id of faqs and stores them in a variable. In this case there is just one element with the faqs id. The next step will be to get the h2 elements within the faqs variable by using `getElementsbyTagName method`. After this, the function expression that will handle the event will be attached to each h2 element. This is accomplished by the for loop which will attach the toggle event handler to each h2 element in the h2Elements array. Finally, the focus will be set to the first <a> element in the first h2 element.

To get the toggle to work, the toggle event handler needs to declare a few variables. The first statement sets the value of the h2 variable to the keyword `this`. The `this keyword` is used here because event handler needs to be created for each h2 element in the DOM. The `this keyword` when used in an event refers to the element that received the event. If it wasn't used the loop would create one event handler for all the h2 element and would get overridden each time. The next statements use the `hasAttribute` and `removeAttribute` methods to toggle the images of the h2 elements and toggle the displays of the divs.