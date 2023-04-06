The OpenRemote Manager is responsive and can be used on mobile devices. We have an OpenRemote app in the Apple and Google stores which can be used as well. To make use of the services of mobile devices (e.g. location service and push notifications) you have to build your own app, using the project source code.

# OpenRemote iOS and Android App

OpenRemote includes consoles for iOS and Android. The current apps we are hosting on the [Appstore](https://apps.apple.com/nl/app/openremote-app/id1526315885?mt=8) and [Google Play Store](https://play.google.com/store/apps/details?id=io.openremote.app&pcampaignid=pcampaignidMKT-Other-global-all-co-prtnr-py-PartBadge-Mar2515-1), can connect to your OpenRemote Manager instance. To use these apps for your own OpenRemote installation follow these two steps

1. Before [deploying OpenRemote](https://github.com/openremote/openremote/wiki/User-Guide%3A-Custom-deployment), adjust the [consoleappconfig](https://github.com/openremote/openremote/tree/master/deployment/manager/consoleappconfig) by adding a 'yourrealm.json' for each realm you want the app to work with. This is where you configure the initial landing page for the app. In the example it directs to the login page of the manager for this realm. 


2. Once OpenRemote is deployed and you open the app the first time the app asks for the 'App Domain' and depending on the configuration for the 'Application' and 'Realm' names. If you are e.g. hosting an OpenRemote instance and Realm at https://yourhost.com/manager/?realm=yourrealm use the following: 'App Domain' is 'yourhost.com', Application is 'manager' and 'Realm' is 'yourrealm'.

You can try out the app, using the demo environment:

![](https://github.com/openremote/Documentation/blob/master/manuscript/figures/Mobile%20app%20for%20OpenRemote%20Demo.png)
_Use the OpenRemote app on the Appstore and Google Play Store to access the demo and try out rules with geofences and push notification. Note that you have to create the rules while logged in on desktop._

Once you come to the login page, you are accessing the Manager UI and seeing the mobile version.

Switching between projects and realms can be done by long-pressing the app icon on your home screen. Note that the default app in the Appstore and Google Play Store, direct to OpenRemote Managers we are hosting on the OpenRemote domain, for example demo.openremote.io.

# Building your own mobile apps

As part of building your own app, using our library of web components, you can use the OpenRemote consoles to leverage functionality of mobile devices, e.g. enable push notifications, use the build in QR reader, or use geofences. Check out the links below and the code itself if you want to know more. 

# See Also
- [Working on the mobile consoles](Developer-Guide%3A-Working-on-the-mobile-consoles)
- [Architecture: Apps and consoles](Architecture%3A-Apps-and-consoles)