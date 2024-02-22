# Designing with EZ-CDN

Easy Content Delivery Network was designed to not interrupt your workflow as much as possible.

The general design flow of using EZ-CDN is as follows:

![image](https://github.com/SplenSoft/ezcdn-public/assets/4369778/42ad9133-7b66-4f97-bd29-d8ff5ba2ce95)

Here are some common use cases:
1. Only include a "main-menu" scene in your build and use a script or component, such as our built-in SceneRequester, to fetch gameplay scenes on demand
2. Only include a "loader" scene in your build to download and cache all assets on a first-time run. This is good for getting around [low app size rules, such as on the Google Play Store](https://support.google.com/googleplay/android-developer/answer/9859152?hl=en#zippy=%2Cmaximum-size-limit)