## Please refer framework custom methods to identify elements.


### Locating by Id

    Use this when you know id attribute of an element. With this strategy, the first element with the id attribute 
    value matching the location will be returned. If no element has a matching id attribute, a NoSuchElementException will 
    be raised.

	For instance, consider this page source:

	<html>
	<body>
	<form id="loginForm">
	<input name="username" type="text" />
	<input name="password" type="password" />
	<input name="continue" type="submit" value="Login" />
	</form>
	</body>
	<html>
	The form element can be located like this:

	IWebElement login_form = driver.FindById('loginForm');
	
### Locating by Name
    Use this when you know name attribute of an element. With this strategy, the first element with the name attribute 
    value matching the location will be returned. If no element has a matching name attribute, a NoSuchElementException 
    will be raised.

	For instance, consider this page source:

	<html>
	<body>
	<form id="loginForm">
	<input name="username" type="text" />
	<input name="password" type="password" />
	<input name="continue" type="submit" value="Login" />
	<input name="continue" type="button" value="Clear" />
	</form>
	</body>
	<html>
	The username & password elements can be located like this:

	IWebElement username = driver.FindByName('username')
	IWebElement password = driver.FindByName('password')
	This will give the “Login” button as it occurs before the “Clear” button:
	IWebElement continue = driver.FindByName('continue')
	
### Locating by XPath
	XPath is the language used for locating nodes in an XML document. As HTML can be an implementation of XML (XHTML), 
    Selenium users can leverage this powerful language to target elements in their web applications. XPath extends beyond 
    (as well as supporting) the simple methods of locating by id or name attributes, and opens up all sorts of new 
    possibilities such as locating the third checkbox on the page.
	One of the main reasons for using XPath is when you don’t have a suitable id or name attribute for the element you 
    wish to locate. You can use XPath to either locate the element in absolute terms (not advised), or relative to an 
    element that does have an id or name attribute. XPath locators can also be used to specify elements via attributes 
    other than id and name.
	Absolute XPaths contain the location of all elements from the root (html) and as a result are likely to fail with 
    only the slightest adjustment to the application. By finding a nearby element with an id or name attribute (ideally a 
    parent element) you can locate your target element based on the relationship. This is much less likely to change and 
    can make your tests more robust.

	<html>
	<body>
	<form id="loginForm">
	<input name="username" type="text" />
	<input name="password" type="password" />
	<input name="continue" type="submit" value="Login" />
	<input name="continue" type="button" value="Clear" />
	</form>
	</body>
	<html>
	The form elements can be located like this:

	var login_form = driver.FindByXpath("/html/body/form[1]")
	var login_form = driver.FindByXpath("//form[1]")
	var login_form = driver.FindByXpath("//form[@id='loginForm']")

	Absolute path (would break if the HTML was changed only slightly)
	First form element in the HTML
	The form element with attribute named id and the value loginForm
	The username element can be located like this:

	var username = driver.FindByXpath("//form[input/@name='username']")
	var username = driver.FindByXpath("//form[@id='loginForm']/input[1]")
	var username = driver.FindByXpath("//input[@name='username']")
	First form element with an input child element with attribute named name and the value username
	First input child element of the form element with attribute named id and the value loginForm
	First input element with attribute named ‘name’ and the value username
	The “Clear” button element can be located like this:

	var clear_button = driver.FindByXpath("//input[@name='continue'][@type='button']")
	var clear_button = driver.FindByXpath("//form[@id='loginForm']/input[4]")
	Input with attribute named name and the value continue and attribute named type and the value button
	Fourth input child element of the form element with attribute named id and value loginForm
	
### Locating Hyperlinks by Link Text
	Use this when you know link text used within an anchor tag. With this strategy, the first element with the link 
    text value matching the location will be returned. If no element has a matching link text attribute, a 
    NoSuchElementException will be raised.

	<html>
	<body>
	<p>Are you sure you want to do this?</p>
	<a href="continue.html">Continue</a>
		<a href="cancel.html">Cancel</a>
	</body>
	<html>
	The continue.html link can be located like this:

	var continue_link = driver.FindByLinkText('Continue')
	var continue_link = driver.FindBPartialLinkText('Conti')
	
### Locating Elements by Tag Name
	Use this when you want to locate an element by tag name. With this strategy, the first element with the given tag 
    name will be returned. If no element has a matching tag name, a NoSuchElementException will be raised.

	<html>
	<body>
	<h1>Welcome</h1>
	<p>Site content goes here.</p>
	</body>
	<html>
	The heading (h1) element can be located like this:
	var heading1 = driver.FindByTagName('h1')
	
### Locating Elements by Class Name
	Use this when you want to locate an element by class attribute name. With this strategy, the first element with 
    the matching class attribute name will be returned. If no element has a matching class attribute name, a 
    NoSuchElementException will be raised.

	<html>
	<body>
	<p class="content">Site content goes here.</p>
	</body>
	<html>
	The “p” element can be located like this:

	var content = driver.FindByClassName('content')
	
### Locating Elements by CSS Selectors
	Use this when you want to locate an element by CSS selector syntax. With this strategy, the first element with the 
    matching CSS selector will be returned. If no element has a matching CSS selector, a NoSuchElementException will be 
    raised.

	<html>
	<body>
	<p class="content">Site content goes here.</p>
	</body>
	<html>
	The “p” element can be located like this:
	var content = driver.FindByCssSelector('p.content')