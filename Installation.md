# Installation

## 1. Get your Website ID

Go to your [Crisp Dashboard](https://app.crisp.chat/), and copy your Website ID:

<img src="./docs/img/copy-website-id.png" width="375" alt="Copy your Website ID">

## 2. Add Crisp dependency

Add the Crisp SDK in your dependencies:

```java
dependencies {
    implementation 'im.crisp:crisp-sdk:2.0.0beta1'
}
```

## 3. Setup multidex

Configure your app for multidex:

```java
android {
    defaultConfig {
        multiDexEnabled true
    }
}
dependencies {
    // If you're using AndroidX
    implementation 'androidx.multidex:multidex:2.0.1'
    // If you're not using AndroidX
    implementation 'com.android.support:multidex:1.0.3'
}
```

## 4. Initiate

Initialize the library:

```java
// Replace it with your WEBSITE_ID
// Retrieve it using https://app.crisp.chat/website/[YOUR_WEBSITE_ID]/
Crisp.configure(getApplicationContext(), "7598bf86-9ebb-46bc-8c61-be8929bbf93d");
```

## 5. Include Crisp in your activity

You can for instance start Crisp after a click on a button:

```java
Intent crispIntent = new Intent(this, ChatActivity.class);
startActivity(crispIntent);
```