Platform | Error message | Solution
--- | --- | ---
* | "Net::HTTPServerException: 404 "Not Found" when packaging app | [upgrade](http://www.oracle.com/technetwork/java/javase/downloads/index.html) to JDK **>= 1.7.0**
`Mac OS X` | "LSOpenURLsWithRole() failed with error -10810" when loading app | chmod +x pkg/[app_name].app/Contents/MacOS/JavaAppLauncher
* | WARNING: Display must be created on main thread due to Cocoa restrictions. LoadError: Couldn't load backend Shoes::Swt'. Error: load error: shoes/swt -- org.eclipse.swt.SWTException: Invalid thread access org/jruby/RubyKernel.java:1054:in `require'" |  pass the -XstartOnFirstThread argument. for example: `java -XstartOnFirstThread -jar pkg/window.jar`