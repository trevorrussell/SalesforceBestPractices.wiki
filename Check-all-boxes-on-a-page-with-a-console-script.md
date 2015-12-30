Run this from a console and all the checkboxes on the page will be checked. This is great for setting up new profiles where there is not a select all function  
  
  
`var allInputs = document.getElementsByTagName("input");`  
`for (var i = 0, max = allInputs.length; i < max; i++){`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`if (allInputs[i].type === 'checkbox')`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`allInputs[i].checked = true;`  
`}`