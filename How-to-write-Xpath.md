XPath is required to find an element on the web page as to do an operation on that particular element.

There are two types of XPath:
Absolute XPath
Relative XPath
XPath Axes are the methods used to find dynamic elements, which otherwise not possible to find by normal XPath method
XPath expression select nodes or list of nodes on the basis of attributes like ID , Name, Classname, etc. from the XML document .

### Syntax for XPath:

	XPath contains the path of the element situated at the web page. Standard syntax for creating XPath is.
	Xpath=//tagname[@attribute='value']

### Select current node.
	Tagname: Tagname of the particular node.
	@: Select attribute.
	Attribute: Attribute name of the node.
	Value: Value of the attribute.

### 1) Basic XPath:

	Xpath=//input[@name='uid']
	Xpath=//input[@type='text']
	Xpath=	//label[@id='message23']
	Xpath=	//input[@value='RESET']
	Xpath=//*[@class='barone']
	Xpath=//a[@href='http://demo.guru99.com/']
	Xpath= //img[@src='//cdn.guru99.com/images/home/java.png']

### 2) Using Contains:

	Xpath=//*[contains(@type,'sub')]  
	Xpath=.//*[contains(@name,'btn')]
	Xpath=//*[contains(@id,'message')]
		
### 3) Using OR & AND:
	Xpath=//*[@type='submit' OR @name='btnReset']
	Xpath=//input[@type='submit' and @name='btnLogin']
	
### 4) Start-with function:
	Suppose the ID of particular element changes dynamically like:
	Id=" message12"
	Id=" message345"
	Id=" message8769"
	
	//label[starts-with(@id,'message')]

### 5) Text()
	
	//td[text()='UserID']
	
### 6) XPath axes methods:

	a) Following:
	Selects all elements in the document of the current node
	//*[@type='text']//following::input
	//*[@type='text']//following::input[1]
	
	b) Ancestor:
	The ancestor axis selects all ancestors element (grandparent, parent, etc.)
	//*[text()='Enterprise Testing']//ancestor::div
	//*[text()='Enterprise Testing']//ancestor::div[1]
	
	c) Child : 
	Selects all children elements of the current node
	//*[@id='java_technologies']/child::li
	//*[@id='java_technologies']/child::li[1]
	
	d) Preceding:
	Select all nodes that come before the current node
	//*[@type='submit']//preceding::input
	//*[@type='submit']//preceding::input[1]
	
	e) Following-sibling:
	Select the following siblings of the context node. Siblings are at the same level of the current node. It will find the element after the current node.
	//*[@type='submit']//following-sibling::input
	
	f) Parent:
	Selects the parent of the current node.
	//*[@id='rt-feature']//parent::div
	
	g) Self:
	Selects the current node or 'self' means it indicates the node itself.
	//*[@type='password']//self::input
	
	h) Descendant:
	Selects the descendants of the current node as shown in the below screen.
	//*[@id='rt-feature']//descendant::a

### Predicates

	If you want to select last node and if size is changin dynamically then use following.
	//tr[last()]	

	Selects the last but one  element
	//tr[last()-1]

	similar examples
	/bookstore/book[position()<3]