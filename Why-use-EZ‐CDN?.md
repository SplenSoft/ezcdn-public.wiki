The advantages and use cases of a content delivery network might not be obvious.

Here are some (of many) scenarios where a CDN is essential:

# Scenario 1: Dynamic Content

In modern game development, many games are hardly "finished" by the time they make it to the public. Publishers are constantly adding new downloadable content, adjusting cosmetics and enriching the gameplay experience by pushing on-demand content.

It is time consuming and costly to have to rebuild your game and republish it to your various providers every time you update something.

This is where EZ-CDN comes in. You can update your assets in the editor, keeping your existing workflow intact, and update your users content with the click of a button. Everything is seamlessly handled by EZ-CDN, and your users will get the new content without interrupting their current play or requiring them to download a new version of the app.

# Scenario 2: Mobile Memory Limitations

Developing for mobile devices has a multitude of challenges to overcome, not the least of which is the restricted storage space and memory available to the device.

Some providers, such as the Google Play Store, also have restrictions for the [maximum app size that can be downloaded from the store](https://support.google.com/googleplay/android-developer/answer/9859152?hl=en#zippy=%2Cmaximum-size-limit).

To get around this, you can deploy your app with only the minimal amount of UI assets included and use EZ-CDN to get the rest of the assets on the first startup.

You can include a loading screen with a brief message informing the user that the rest of the app is being downloaded. By using a few of our included scripts (or by making some of your own), you can easily listen for events, plan for internet outages, and create a pleasant first-time user experience.

[nestheads.a8248968dcb07abd201c.webm](https://github.com/SplenSoft/ezcdn-public/assets/4369778/a7aba60f-4155-4119-bc18-49aa7090bee1)

EZ-CDN is being used to handle the assets in [Nestheads](https://nestheads.com/), an upcoming mobile game with tons of big, hand-drawn assets. The assets are downloaded during play to quickly get the user into the app.

# Scenario 3: User Retention, Many Asset Sets

Imagine you are designing a real estate app for multiple clients that will show off 3D floor plans in a web browser (WebGL). 

* You need the initial download size to be as small as possible so you can maximize user retention by having a fast loading time. 
* Depending on the URL query that was used to access the app, you want to show off that client's colors and logos in the UI without including all of the other clients' assets as part of the app.
* Clicking on a floor plan will only download that floor plan as a scene, download all the furniture and materials that are dependencies, and cache/manage them so they don't have to be downloaded again if another floor plan uses those assets

With EZ-CDN, all of the above is possible, and easy. In fact, we proved it with the [Rockford Homes Virtual Home Planner](https://vhp.rockfordhomes.net/), which is also available on mobile on the [Google Play](https://play.google.com/store/apps/details?id=com.pixl3d.rockford&hl=en_US) and [Apple Store](https://apps.apple.com/ca/app/rockford-homes/id1518645983). 

![image](https://github.com/SplenSoft/ezcdn-public/assets/4369778/c5850981-17ed-44ea-847b-6b9ac5307b32)


Despite the limited performance and memory restrictions, EZ-CDN is able to easily manage these assets and keep the app running smoothly, increasing sales and leads for the client.