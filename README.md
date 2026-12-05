# News

A 2011 tutorial project showing how **jQuery Mobile** can be used to build an Android app. The app is a single web page, packaged inside a native Android app that displays it in a `WebView`. This was my first project on GitHub.

## What the app does

- You pick news categories (Top Stories, U.S., World, Politics, Business, Stocks, U.S. Economy, European Economy) and add them to your list.
- Each category on the list fades through its latest headlines every two seconds.
- Tapping a category shows the summaries of all its stories.
- Your chosen categories are saved on the phone (local storage) and come back the next time the app opens.
- The headlines come from Yahoo! News RSS feeds.

## How it is built

| Part | File |
|---|---|
| Android activity: shows the page in a `WebView`, turns on JavaScript and local storage, and makes the Back button go back within the page | `src/com/news/NewsActivity.java` |
| The whole app: jQuery Mobile screens and the script that loads and shows the news | `assets/www/index.html` |
| jQuery 1.4.4, jQuery Mobile 1.0 Alpha 2, and plugins for timers (`jquery.ba-dotimeout.js`) and local storage (`jquery.dst.js`) | `assets/www/css-js/` |
| App settings: Android 2.3.3 (API level 10), internet permission | `AndroidManifest.xml`, `default.properties` |
| Screen layout (one full-screen `WebView`) | `res/layout/main.xml` |

## Documentation

`doc/AndroidDevelopment.pptx` is the 25-slide talk that goes with the tutorial:

- setting up the Android SDK and Eclipse, and creating a project
- the Android stack and its building blocks: activities, intents, views, content providers, services and the manifest
- building native apps with web technology: browser engines, jQuery Mobile and HTML5 (geolocation, offline support, web storage)
- this News app: a simple RSS reader, its screens and source code
- notes from AnDevCon, the first Android developer conference

`doc/Android_Dev_Images/` has the pictures and notes used in the slides.

## Status

This project is kept as it was written in 2011 and has not been updated. It will not run as-is today:

- **The news feeds are gone.** Yahoo! retired the `rss.news.yahoo.com` addresses the app reads from.
- **The build tools are gone.** It was built with Eclipse's Android Development Tools (ADT) and Ant, which Google has replaced with Android Studio and Gradle. Opening it in Android Studio needs an import and an update to a current Android version.
- **The libraries are very old.** jQuery Mobile 1.0 Alpha 2 was an early preview; jQuery Mobile is no longer maintained.

It still shows the approach clearly: a web page and a thin native wrapper. That idea lives on in tools such as Apache Cordova and Capacitor.
