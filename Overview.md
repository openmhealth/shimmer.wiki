A *shim* is an adapter that reads raw health data from a third-party API and converts 
that data into an [Open mHealth compliant data format](http://www.openmhealth.org/developers/schemas/). It's called a shim
because it lets you treat third-party data like Open mHealth compliant data when writing your application. 
To learn more about shims, please visit the [shim section](http://www.openmhealth.org/developers/apis/) on our site.
 
A shim is a library, not an application. To use a shim, it needs to be hosted in a standalone application called a *shim server*. 
The shim server API lets your application use a shim to read data from a third-party API. This data is available in two formats;
 the raw format produced by the third-party API and the converted Open mHealth compliant format. To make it easier to use the shim
 server, we've provided a *shim server UI* that can trigger authentication flows and make requests.
 
This repository contains a shim server, a shim server UI, and shims for third-party APIs. The currently supported APIs are:

* [Fat Secret](http://platform.fatsecret.com/api/)
* [Fitbit](http://dev.fitbit.com/)
* [Microsoft HealthVault](https://developer.healthvault.com/)
* [Jawbone UP](https://jawbone.com/up/developer)
* [RunKeeper](http://developer.runkeeper.com/healthgraph)
    * [application management portal](http://runkeeper.com/partner)
* [Withings](http://oauth.withings.com/api)

The above links point to the developer website of each API. You'll need to visit these websites to register your 
application and obtain authentication credentials for each of the shims you want to enable.  

If any of links are incorrect or out of date, please [submit an issue](https://github.com/openmhealth/omh-shims/issues) to let us know. 