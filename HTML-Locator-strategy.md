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
	Use this when you know name attribute of an element. With this strategy, the first element with the name attribute value matching the location will be returned. If no element has a matching name attribute, a NoSuchElementException will be raised.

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