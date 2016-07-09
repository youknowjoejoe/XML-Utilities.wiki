#XML-Utilities

###Building a Tree from Scratch

Each element in a tree is represented by the Element class. The constructor asks for both the name of the element (String) and its parent element. If this element is intended to be the root element, specify `null` for the parent element.  
`Element e = new Element("name",parent);`

The constructor will automatically call on the parent elements `addChild(Element child)` method (assuming that the parent is not `null`). Therefore, there is no point of re-adding the children elements to the parent element.

To add attributes to an element, use the `addAttribute(String key, String value)` method.

To set the text inside an element, use the `setText(String text)` method.

#####Example:

`Element parent = new Element("dad",null);  
parent.addAttribute("hair_color","brown");  
parent.addAttribute("favorite_color","green");  
Element child = new Element("son",parent);  
child.addAttribute("hair_color","brown");  
child.addAttribute("favorite_color","blue");  
child.setText("sample text!");  `  

The corresponding XML tree appears as the following:  

`<dad favorite_color="green" hair_color="brown"><son favorite_color="blue" hair_color="brown">sample text!</son></dad>`

###Utilizing Elements

Given an Element, you can use `getChildren()` which returns a list of its children, `getAttributes` which returns of a list of its attributes, or `get(String key)` which returns an attribute value that corresponds to the key. If no value is set for that key, null is returned.

###Writing a Tree as XML

Use the `toString()` method of the root element (the top most element).

###Building a Tree from XML

Create a new Document using a String of the entire XML.

#####Example:  

`Document doc = new Document("<dad favorite_color="green" hair_color="brown"><son favorite_color="blue" hair_color="brown">sample text!</son></dad>");  `

OR

`Document doc = new Document(Document.getStringFromInternalFile("/Path/File.xml")); `

Document's static method `getDocumentFromInternalFile(String path)` returns a String of the entire contents of a file inside the jar. The initial "/" is important, as that represents the base directory of the jar.

###Utilizing a Document Object

To access elements in the document, you can either use its `getRoot()` method (which returns the root Element), or you can use its `getElementBy(String key, String value)` which returns a List of every element that has an attribute with the same key and value.