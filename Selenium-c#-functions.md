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

## App.config File

### Write Unit Test Cases in C# using MsTest Framework
    <specFlow>
    <unitTestProvider name="MsTest"/>
    </specFlow>

### Use App.config key value in Class or step Definition file
    using System.Configuration;
    string url = ConfigurationManager.AppSettings["Google"];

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
    driver.FindElements(By.XPath("//*[@id='editor']")).click();
    var ele=driver.FindElements(By.XPath("//*[@id='editor']"));
    ele.click();
    new Actions(WebDriver).Click(ele).Perform();

## Type functions(text and keys)
    driver.FindElement(by).SendKeys("text");
    driver.FindElement(by).SendKeys(Keys.Enter);

## Dropdown
    var element=driver.FindElements(By.XPath("//*[@id='editor']"));
    string value="";
    new SelectElement(element).SelectByText(value);
    new SelectElement(WebDriver.FindElement(by)).SelectByText(value);
    new SelectElement(WebDriver.FindElement(by)).SelectByIndex(indexValue);

## Actions class[Drag and Drop,Mouse hover,Multiple actions]
    //drag and drop,both should be webelemtns
    new Actions(WebDriver).DragAndDrop(sourceElementLocation, targetElementLocation).Perform();
    //using coordinates
    new Actions(WebDriver).DragAndDropToOffset(sourceElementLocation, offsetX, offsetY).Perform();
    new Actions(WebDriver).ClickAndHold(destination).MoveToElement(target).Release(target).Build().Perform();

## JavaScript executor
    //to click
    var element=driver.FindElements(By.XPath("//*[@id='editor']"));
    ((IJavaScriptExecutor)WebDriver).ExecuteScript("arguments[0].click();", element);
    //any Js can be injected as param with or without element
    var title= (string)((IJavaScriptExecutor)WebDriver).ExecuteScript("return document.title");

## Handling alerts
     WebDriverWait wait = new WebDriverWait(WebDriver, TimeSpan.FromSeconds(timeOut));
     IAlert alert = wait.Until(drv => drv.SwitchTo().Alert());
     alert.Accept();
     alert.Dismiss();
     var AlertText=alert.Text;

## Window switching
    //Switch To Last Opened Window
    WebDriver.SwitchTo().Window(WebDriver.WindowHandles.ToList().Last());
    //Switch To Default Window
    WebDriver.SwitchTo().Window(WebDriver.WindowHandles.First());
    //Switch to window by its title
     protected void SwitchToWindow(string windowName, int timeOut = -1)
        {
            bool windowFound = false;
            if (timeOut == -1)
            {
                timeOut = this._waitTimeOut;
            }
            Stopwatch stopWatch = new Stopwatch();
            stopWatch.Start();
            try
            {
                while (stopWatch.Elapsed.TotalSeconds < timeOut)
                {
                    List<String> allWindows = WebDriver.WindowHandles.ToList();
                    string winsname = "";
                    foreach (String wins in allWindows)
                    {
                        winsname = WebDriver.SwitchTo().Window(wins).Title;
                        if (winsname == windowName)
                        {
                            windowFound = true;
                            WebDriver.SwitchTo().Window(wins);
                            break;
                        }
                    }
                    if (windowFound) break;
                }
                stopWatch.Stop();
           }
            catch (Exception e)
            {
                Console.WriteLine(e.Message);
            }
        }

## Frame switching
    driver.SwitchTo().Frame(frameName);
    driver.SwitchTo().Frame(webElement);
    driver.SwitchTo().Frame(nameAttributeValue);
    driver.SwitchTo().Frame(indexNumber);







