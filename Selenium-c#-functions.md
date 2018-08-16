## Launching browser

### NuGet: Selenium.WebDriver.ChromeDriver
    using OpenQA.Selenium.Chrome;
    IWebDriver driver = new ChromeDriver();
### NuGet: Selenium.Mozilla.Firefox.Webdriver
    using OpenQA.Selenium.Firefox;
    IWebDriver driver = new FirefoxDriver();
### NuGet: Selenium.WebDriver.PhantomJS `
    using OpenQA.Selenium.PhantomJS;
    IWebDriver driver = new PhantomJSDriver();
### NuGet: Selenium.WebDriver.IEDriver
    using OpenQA.Selenium.IE;
    IWebDriver driver = new InternetExplorerDriver();
### NuGet: Selenium.WebDriver.EdgeDriver `
    using OpenQA.Selenium.Edge;
    IWebDriver driver = new EdgeDriver();

## Setting window size,maximize

### Maximize window 
    driver.Manage().Window.Maximize();

### Set window size
    driver.Manage().Window.Size = new Size(480, 320);

### Wait conditions[Explicit wait,Implicit wait]
    // Wait for visibility of an element 
    WebDriverWait wait = new WebDriverWait(driver, TimeSpan.FromSeconds(30)); 
    wait.Until( ExpectedConditions.VisibilityOfAllElementsLocatedBy( By.XPath("//div")));
### IsElementPresent
    `protected bool IsElementPresent(By by, int timeout = -1)
        {
            //Verify Element Present on Page
            try
            {
                WebDriverWait webDriverWait = CreateWebDriverWait(timeout);
                webDriverWait.PollingInterval=TimeSpan.FromMilliseconds(150);
                webDriverWait.Until(ElementIsVisible(by));
                return true;
            }
            catch (Exception)
            {
                return false;
            }
        }
    public static Func<IWebDriver, IWebElement> ElementIsVisible(By locator)
        {
            return (driver) =>
            {
                try
                {
                    return ElementIfVisible(driver.FindElement(locator));
                }
                catch (StaleElementReferenceException)
                {
                    return null;
                }
            };
        }
        private static IWebElement ElementIfVisible(IWebElement element)
        {
            return element.Displayed ? element : null;
        }`

## Browser Navigation
    // Navigation history 
    driver.Navigate().Back(); 
    driver.Navigate().Refresh(); 
    driver.Navigate().Forward();

## Finding Elements
    driver.FindElement(By.ClassName("className")); 
    driver.FindElement(By.CssSelector("css")); 
    driver.FindElement(By.Id("id")); 
    driver.FindElement(By.LinkText("text")); 
    driver.FindElement(By.Name("name")); 
    driver.FindElement(By.PartialLinkText("pText")); 
    driver.FindElement(By.TagName("input")); 
    driver.FindElement(By.XPath("//*[@id='editor']"));

## Working With Multiple elements
	driver.FindElements(By.ClassName("className")); 
	driver.FindElements(By.CssSelector("css")); 
	driver.FindElements(By.Id("id")); 
	driver.FindElements(By.LinkText("text")); 
	driver.FindElements(By.Name("name")); 
	driver.FindElements(By.PartialLinkText("pText")); 
	driver.FindElements(By.TagName("input")); 
	driver.FindElements(By.XPath("//*[@id='editor']"));
    use foreach loop to iterate over every element in case of tables,list of items etc..

## Click functions

## Type functions(text and keys)

## Dropdown

## Actions class[Drag and Drop,Mouse hover,Multiple actions]

## JavaScript executor

## Handling alerts

## Window switching

## Frame switching

## Handling selenium exceptions

## Working with broken images and links







