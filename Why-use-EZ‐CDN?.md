The advantages and use cases of a content delivery network might not be obvious.

Here are some scenarios:

# Scenario 1: User Retention, Many Asset Sets

Imagine you are designing a real estate app for multiple clients that will show off 3D floor plans in a web browser (WebGL). 

* You need the initial download size to be as small as possible so you can maximize user retention by having a fast loading time. 
* Depending on the URL query that was used to access the app, you want to show off that client's colors and logos in the UI without including all of the other clients' assets as part of the app.
* Clicking on a floor plan will only download that floor plan as a scene, download all the furniture and materials that are dependencies, and cache/manage them so they don't have to be downloaded again if another floor plan uses those assets

With EZ-CDN, all of the above is possible, and easy. In fact, we proved it with the [Rockford Homes real estate configurator app](https://vhp.rockfordhomes.net/), which is also available on mobile on the [Google Play](https://play.google.com/store/apps/details?id=com.pixl3d.rockford&hl=en_US) and [Apple Store](https://apps.apple.com/ca/app/rockford-homes/id1518645983). Despite the limited performance and memory restrictions, EZ-CDN is able to easily manage these assets and keep the app running smoothly, increasing sales and leads for the client.