Android app deep links have a specific protocol and invoke the app package name, but otherwise look similar in structure to the URL of the corresponding pages. This is how they're constructed.

Take a look at the following URL:

http://www.cherryapps.net/2017/10/demo?userid=100&client=android

It’s just another URL, it can be counted as a deeplink, and contains the following elements:

**http** is a scheme
**www.cherryapps.net** is a host
**2017/10/** is a path, identifying the specific resource
**?userid=100&client=android** is a query string with key-value pairs
