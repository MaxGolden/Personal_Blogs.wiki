## Appium AT Android Test Case Scripts Skills

### Element Searching:

* By Resource ID (Most cases)
> resource-id | com.sprint.care.beta:id/cardTitle
```java
Android_Driver.manage().timeouts().implicitlyWait(5, TimeUnit.SECONDS);
Android_Driver.findElementById("com.sprint.care.beta:id/cardTitle").click();
```
* By Class
> class | android.widget.ImageView
```java
Android_Driver.manage().timeouts().implicitlyWait(5, TimeUnit.SECONDS);
driver.findElementByClassName("android.widget.ImageView").click();
```
* By Name 
> text | Continue
```java
Android_Driver.manage().timeouts().implicitlyWait(5, TimeUnit.SECONDS);
Android_Driver.findElementByAndroidUIAutomator("text(\"Continue\")").click();
```

### Screen Elements View:

* MAC_Terminal --> uiautomatorviewer

### Android Simulator Command

* MAC_Terminal --> emulator -avd appium28
* MAC_Terminal --> emulator -list -avds