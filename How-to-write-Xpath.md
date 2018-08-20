Describe various xpath syntax along with HTML structure

**Syntax for XPath:**

XPath contains the path of the element situated at the web page. Standard syntax for creating XPath is.

Xpath=//tagname[@attribute='value']

// : Select current node.
Tagname: Tagname of the particular node.
@: Select attribute.
Attribute: Attribute name of the node.
Value: Value of the attribute.

# **1) Basic XPath:**

Xpath=//input[@name='uid']

Xpath=//input[@type='text']
				
Xpath=	//label[@id='message23']

Xpath=	//input[@value='RESET']

Xpath=//*[@class='barone']

Xpath=//a[@href='http://demo.guru99.com/']

Xpath= //img[@src='//cdn.guru99.com/images/home/java.png']

# **2) Using Contains:**

Xpath=//*[contains(@type,'sub')]  

Xpath=.//*[contains(@name,'btn')]

Xpath=//*[contains(@id,'message')]
	

# **3) Using OR & AND:**

Xpath=//*[@type='submit' OR @name='btnReset']

Xpath=//input[@type='submit' and @name='btnLogin']

