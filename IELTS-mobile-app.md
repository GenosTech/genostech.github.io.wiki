# IELTS MOBILE APP
[What is IELTS?](https://takeielts.britishcouncil.org/take-ielts/what-ielts)

[![Gitter](https://badges.gitter.im/ieltsmobile/community.svg)](https://gitter.im/ieltsmobile/community?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge)
> Questions happening in recent IELTS tests have tendency to appear again in the later IELTS tests. Knowing this fact, over the time, _**IELTS quarterly forecasting**_ comes to become a popular activity by all IELTS takers around the world.

> To be well-prepared for the IELTS test (both IELTS Academic & IELTS General Training Module), users can use this IELTS forecast app to practice the provided topics by the app at home before sitting the IELTS test. The app's content staffs will therefore have to update these sample questions/topics frequently for users to access them through the app.

> This IELTS Forecast app is dedicated to IELTS **Speaking Skill** only. It also includes other [features](#features-with-respect-to-ielts-speaking-test) to help users well prepared before their IETLS tests.

## Download
Go to the (https://codecanyon.net) to download the latest available apk.

## App preview
### Screenshots
<img src="https://genostech.github.io/ielts-app/screenshots/sidebar.png" width="200"/>
<img src="https://genostech.github.io/ielts-app/screenshots/selected_forecast.png" width="200"/>
<img src="https://genostech.github.io/ielts-app/screenshots/selected_forecast_2.png" width="200"/>
<img src="https://genostech.github.io/ielts-app/screenshots/search_forecasted_samples.png" width="200"/>
<img src="https://genostech.github.io/ielts-app/screenshots/forecast_modal.png" width="200"/>
<img src="https://genostech.github.io/ielts-app/screenshots/sample_detail.png" width="200"/>
<img src="https://genostech.github.io/ielts-app/screenshots/topics.png" width="200"/>
<img src="https://genostech.github.io/ielts-app/screenshots/sample_questions.png" width="200"/>
<img src="https://genostech.github.io/ielts-app/screenshots/lesson_detail.png" width="200"/>
<img src="https://genostech.github.io/ielts-app/screenshots/lesson_search.png" width="200"/>
<img src="https://genostech.github.io/ielts-app/screenshots/lessons.png" width="200"/>
<img src="https://genostech.github.io/ielts-app/screenshots/about_us.png" width="200"/>

### Demo video
[Preview - IELTS forecast mobile app by React Native](https://youtu.be/D2MzYtPHvgE)

## Features (With respect to IELTS Speaking Test)
* Listing forecasted questions in a selected quarter
* Listing forecasted quarters on a modal
* Displaying details of a test sample with **TEXT-TO-SPEECH** feature allowing users to hear sample answers in English.
* Listing speaking topics
* Listing sample questions in each topics 
* Displaying details of a sample
* Listing lessons
* Displaying details of a lesson in webview. Content of a lesson therefore can be written in rich-text format.
* Displaying about us pages including information and relevant links

## Technical stack
- [React Native](https://facebook.github.io/react-native/)
- [Redux](http://redux.js.org/)
- [Redux-Saga](https://redux-saga.js.org/)
- [react-native-tts](https://github.com/ak1394/react-native-tts)
- [react-native-navigation](https://github.com/wix/react-native-navigation)
- [react-native-vector-icons](https://github.com/oblador/react-native-vector-icons)
- [react-native-admob](https://github.com/sbugert/react-native-admob/)
- [Webview](https://facebook.github.io/react-native/docs/webview.html)
- [NativeBase](https://nativebase.io/)
- [Ignite - CLI for React Native](https://github.com/infinitered/ignite/)
## Installation
#### 1. Install dependencies

```
$ npm install
```

#### 2. Link native dependencies
React Native modules that include native Objective-C, Swift, Java, or Kotlin code have to be "linked" so that the compiler knows to include them in the app.
```
$ react-native link
```

For iOS, there is one more step. In the `ios/` directory run:
```
$ pod install
```

## Usage
The default settings in our source code use fixture (offline) data.

You can try to connect the app with our dedicated backend server to use online data by changing settings like below:

#### In the `App/Config/DebugConfig` directory, set useFixtures to false

```
useFixtures: false,
```

#### In the `App/Config/AppConfig` directory, set apiBaseUrl as follows
```
export const apiBaseUrl = 'http://157.245.148.145:8080/';
```
That's it.

We do not guarantee that our online api backend will always be there for demo-ing. So please use fixture in case the online server is unavailable.

> For production, consider building and hosting your data on a dedicated server with backend functionalities so you can edit it.
> Our api backend are based on this
> open source https://github.com/esbenp/larapi (An API-friendly fork of Laravel). You can see sample API calls as in `App/Services/Api.js`.
>
> API implementation based on this fork is generally straightforward.
> You can find more at:
> http://esbenp.github.io/2016/04/11/modern-rest-api-laravel-part-0/

To run IeltsApp on android, run 
```
$ react-native run-android
```
To run IeltsApp on iOS
```
You need to open `ios/IeltsApp.xcworkspace` instead of `ios/IeltsApp.xcodeproj` in Xcode.
```
More references on how to run React Native app on different platforms
- [Running app on on different platforms](https://facebook.github.io/react-native/docs/0.59/getting-started)
