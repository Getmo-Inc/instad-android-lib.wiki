##The Instad by Getmo Quickstart

The Instad by Getmo Android quickstart demonstrates how to display an interstitial ad, a banner ad, and a notification ad. AdRequest and AdView are used to display a banner ad and InterstitialAd is used to display the interstitial ad and NotificationAd is used to display the notification ad.

> __Instad__ service delivers context based advertising according to the user's current position and profile.
> __Instad__ __Android__ __Library__ connect your app to __Instad__ __service__ to request and show ads.

For more information, check our [website](http://www.getmo.com.br).

###Requirements

+ Minimum supported version: Android API 11
+ Android Support v7
+ Google Play Services (Ads) 8.1+

###1. Register your app

Create your application [here](http://buscape.instad.com.br/login) (You will need to have an account in order to do that).

###2. Adding the SDK to your project

1. Clone or download our sdk [here](https://github.com/Getmo-Inc/instad-android-lib) and
add as a new module in your Android Studio project.

2. Include the following line in your build.gradle file

```xml
dependencies {

    // Required
    compile project(':android-getmo-ads')

}
```

###3. Adding the SDK to your project
##License
Copyright 2016 Getmo, Inc.

Licensed to the Apache Software Foundation (ASF) under one or more contributor license agreements. See the NOTICE file distributed with this work for additional information regarding copyright ownership. The ASF licenses this file to you under the Apache License, Version 2.0 (the "License"); you may not use this file except in compliance with the License. You may obtain a copy of the License at

[http://www.apache.org/licenses/LICENSE-2.0](http://www.apache.org/licenses/LICENSE-2.0)

Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for the specific language governing permissions and limitations under the License.
