#XML-Utilities

###Building a Tree

Each element in a tree is represented by the Element class. The constructor asks for both the name of the element (String) and its parent element. If this element is intended to be the root element, specify `null` for the parent element.  
`Element e = new Element("name",parent);`

The constructor will automatically call on the parent elements `addChild(Element child)` method (assuming that the parent is not `null`). Therefore, there is no point of re-adding the children elements to the parent element.

To add attributes to an element, use the `addAttribute(String key, String value)` method.

To set the text inside an element, use the `setText(String text)` method.

#####Example

`Element parent = new Element("dad",null);  
parent.addAttribute("hair_color","brown");  
parent.addAttribute("favorite_color","green");  
Element child = new Element("son",parent);  
child.addAttribute("hair_color","brown");  
child.addAttribute("favorite_color","blue");  
child.setText("sample text!");  `  

The corresponding XML tree appears as the following:  

`<dad favorite_color="green" hair_color="brown"><son favorite_color="blue" hair_color="brown">sample text!</son></dad>`