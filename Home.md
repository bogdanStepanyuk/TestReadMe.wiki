#### Your default option should be [Gradle]. With Gradle, it's simple to:

  - Build different flavours or variants of your app
  - Make simple script-like tasks
  - Manage and download dependencies
  - Customize keystores
  - And more

Ant, the previously supported build system has been deprecated since 2015 and now only Android's Gradle plugin is being actively developed by Google.
It is important that your application's build process is defined by your Gradle files, rather than being reliant on IDE specific configurations. This allows for consistent builds between tools and better support for continuous integration systems.

##### Passwords

In your app's `build.gradle` you will need to define the `signingConfigs` for the release build. Here is what you should avoid:
Don't do this. This would appear in the version control system.

```
signingConfigs {
    release {
        storeFile file("myapp.keystore")
        storePassword "password123"
        keyAlias "thekey"
        keyPassword "password789"
    }
}
```

Instead, make a `gradle.properties` file which should not be added to the version control system:
```
KEYSTORE_PASSWORD=password123
KEY_PASSWORD=password789
```
That file is automatically imported by Gradle, so you can use it in `build.gradle` as such:

```
signingConfigs {
    release {
        try {
            storeFile file("myapp.keystore")
            storePassword KEYSTORE_PASSWORD
            keyAlias "thekey"
            keyPassword KEY_PASSWORD
        }
        catch (ex) {
            throw new InvalidUserDataException("You should define KEYSTORE_PASSWORD and KEY_PASSWORD in gradle.properties.")
        }
    }
}
```

#### SecureSharedPrefs

This is Android Shared preference wrapper that encrypts the values of Shared Preferences using AES 128, CBC, andPKCS5 padding with integrity checking in the form of a SHA 256 hash. Each key is stored as a one way SHA 256 hash. Both keys and values are base64 encoded before storing into prefs xml file. ****By default the generated keyis stored in the backing preferences file and so can be read and extracted by root user****. Recommend use the user password generated option as added in v0.1.0.

This will use the default shared pref file
```
SharedPreferences prefs = new SecurePreferences(context);
```

Using a password that the user types in that isn't stored elsewhere in the app passed to the SecurePreferences constructor means the key is generated at runtime and not stored in the backing pref file.

```
SharedPreferences prefs = new SecurePreferences(context, "userpassword", "my_user_prefs.xml");
```

##### Changing Password

```
SecurePreferences securePrefs = new SecurePreferences(context, "userpassword", "my_user_prefs.xml");
securePrefs.handlePasswordChange("newPassword", context);
```

SharedPreferences keys and values are stored as simple map in an XML file. You could also use a rooted device and an app like [cheatdroid].

##### XML using Standard Android SharedPreferences

```
<map>
    <int name="timeout" value="500" />
    <boolean name="is_logged_in" value="true" />
</map>
```

##### XML with SecurePreferences

```
<map>
    <string name="TuwbBU0IrAyL9znGBJ87uEi7pW0FwYwX8SZiiKnD2VZ7">
        pD2UhS2K2MNjWm8KzpFrag==:MWm7NgaEhvaxAvA9wASUl0HUHCVBWkn3c2T1WoSAE/g=rroijgeWEGRDFSS/hg
    </string>
    <string name="8lqCQqn73Uo84Rj">k73tlfVNYsPshll19ztma7U">
        pD2UhS2K2MNjWm8KzpFrag==:MWm7NgaEhvaxAvA9wASUl0HUHCVBWkn3c2T1WoSAE/g=:jWm8KzUl0HUHCVBWkn3c2T1WoSAE/g=
    </string>
</map>
```

Link: https://github.com/scottyab/secure-preferences

#### Pro Guard

ProGuard is a tool to help minify, obfuscate, and optimize your code. It is not only especially useful for reducing the overall size of your Android application as well as removing unused classes and methods that contribute towards the intrinsic 64k method limit of Android applications.

```
android {
   buildTypes {
      dev {
          minifyEnabled true  // enables ProGuard
          proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
      }
}
```

##### Development
When using in development/debug testing, you may wish to turn on a few settings that may add to compile time as well as make it harder to troubleshoot. For instance, to ensure that no code optimizations or obfuscation is done, the following options should be declared in your ProGuard config:

```
# Workaround for ProGuard not recognizing dontobfuscate
# https://speakerdeck.com/chalup/proguard
-dontobfuscate
-dontoptimize
-optimizations !code/allocation/variable
```

##### Third-Party Libraries

Before you start adding any ProGuard rules, you should also check whether any of the libraries you use already come packaged with a `consumer-proguard-rules.profile`. This file gets added to the ProGuard definition list automatically. For instance, for the [LeakCanary] project, the definition listings are located [here] and added whenever you use this library with ProGuard enabled.
In addition, you can either check the GitHub source to see if this file exists, or you can navigate through Android Studio by clicking on the `Project` tab and navigating to `app -> build -> intermediates -> exploded-aar` and looking for the `proguard.txt` definition.

One limitation in ProGuard is that dynamically generated classes such as those used in Butterknife, Otto, or Dagger 2 need to be explicitly declared. In many cases, compilation will not continue until these issues are resolved. In other cases, if you do not specify it, ProGuard will often strip these methods from being used and your app will often crash at run-time.

##### keepattributes + [attribute_filter]

Specifies any optional attributes to be preserved. The attributes can be specified with one or more-keepattributes directives. The optional filter is a comma-separated list of [attribute names] that Java virtual machines and ProGuard support. Attribute names can contain `?, *,` and `**` wildcards, and they can be preceded by the ! negator. For example, you should at least keep the Exceptions, InnerClasses, and Signature attributes when [processing a library]. You should also keep the SourceFile and LineNumberTable attributes for [producing useful obfuscated stack traces]. Finally, you may want to [keep annotations] if your code depends on them. Only applicable when obfuscating.

LINK proguard third libs : https://github.com/krschultz/android-proguard-snippets/tree/master/libraries
Link proguard docs: http://proguard.sourceforge.net/manual/usage.html
Show butter proguard

##### Fabric and ProGuard

We’ve made it simple to set up ProGuard or [DexGuard] in your app and receive deobfuscated crash reports. First of all, Fabric uses annotations internally, so add the following line to your configuration file:

```
-keepattributes *Annotation*
```

Next, in order to provide the most meaningful crash reports, add the following line to your configuration file:

```
-keepattributes SourceFile,LineNumberTable
```
Crashlytics will still function without this rule, but your crash reports will not include proper file names or line numbers.

If you are using custom exceptions, add this line so that custom exception types are skipped during obfuscation:

```
-keep public class * extends java.lang.Exception
```

For Fabric to properly de-obfuscate your crash reports, you need to remove this line from your configuration file, or we won’t be able to automatically upload your mapping file:

```
-printmapping mapping.txt
```

##### Exclude Crashlytics with ProGuard

To skip running ProGuard on Crashlytics, just add the following to your ProGuard config file.

```
-keep class com.crashlytics.** { *; }
-dontwarn com.crashlytics.**
```

This will help speed up your builds so that you can ship and test even faster.
If you’re using a build tool, check out the following sections.

#### Dex Protector

DexProtector is the protector and obfuscator for Android platform. It helps you secure your Android applications and Android libraries (AARs) against unauthorized or illegal use, reverse engineering, and cracking.

##### Features
-	Encryption of strings
-	Encryption of classes
-	Support for multidex applications
-	Hiding method calls, field types and field access with use of the DexProtector's native invoke dynamic engine
-	Integrity control: certificate checks, APK's content checks
-	Tamper notifications
-	Native code obfuscation
-	Native code encryption
-	Native code anti-debugging (gdb)
-	Encryption of resources and assets
-	Resource name obfuscation (resources.arsc)
-	Obfuscation of AndroidManifest: Applications/ActivityNames/ContentProviders/Receivers class names mangling
-	Transparent SSL Pinning / HTTP Public Key Pinning (HPKP)
-	Environment checks: Emulator/Root/Debug/Hooks detection, custom firmware detection, wireless status monitoring


##### Environment checks and device attestation

DexProtector Enterprise allows using different environment and device checks in protected applications. The following checks are supported:

-	Emulator Detection
-	Root Detection
-	Root Cloaking Detection
-	Debug Detection
-	Hooks Detection (xposed, luckypatcher)
-	Custom Firmware Detection
-	Wireless Secure Status Monitoring


Every single check consists of two phases:

`Structure configuration`
```
<dexprotector> <verbose/> <licenseFile/> <optimize/> <signMode/> <keystore/> <storepass/> <alias/> <keypass/> <certificate/> <proguardMapFile/> <trialDeviceID/> <platformApplicationSupport/> <aar> <initMethod>...</initMethod> </aar> <stringEncryption> <filters> <filter>...</filter> </filters> </stringEncryption> <classEncryption> <filters> <filter>...</filter> </filters> </classEncryption> <hideAccess> <filters> <filter>...</filter> </filters> </hideAccess> <resourceEncryption> <assets> <filters> <filter>...</filter> </filters> </assets> <res> <filters> <filter>...</filter> </filters> </res> </resourceEncryption> <nativeLibraryEncryption> <filters> <filter>...</filter> </filters> </nativeLibraryEncryption> <jniObfuscation> <filters> <filter>...</filter> </filters> </jniObfuscation> <integrityControl> <checkCertificate/> </integrityControl> <publicKeyPinning> <reportUri>...</reportUri> <actions>...</actions> <reportMethod>...</reportMethod> <cacheTTL>...</cacheTTL> <network-security-config> ... </network-security-config> </publicKeyPinning> <detect> <root> <positiveCheckCallback>...</positiveCheckCallback> <negativeCheckCallback>...</negativeCheckCallback> <probeMethod>...</probeMethod> </root> <debug> <positiveCheckCallback>...</positiveCheckCallback> <negativeCheckCallback>...</negativeCheckCallback> <probeMethod>...</probeMethod> </debug> <emulator> <positiveCheckCallback>...</positiveCheckCallback> <negativeCheckCallback>...</negativeCheckCallback> <probeMethod>...</probeMethod> </emulator> <integrity> <positiveCheckCallback>...</positiveCheckCallback> <negativeCheckCallback>...</negativeCheckCallback> <probeMethod>...</probeMethod> </integrity> </detect> </dexprotector>
```

##### Transparent SSL Pinning / HTTP Public Key Pinning (HPKP)

DexProtector Enterprise allows you to securely and transparently protect your Android applications that use HTTPS communication against MITM attacks (Man-in-the-middle). It is not needed to modify the source code and implement SSL Pinning / HPKP (HTTP Public Key Pinning) manually. The following components and frameworks are supported: WebView, Cordova/PhoneGap, Http/sURLConnection.
In order to perform all the checks DexProtector Enterprise uses a clean room implementation of getting a server SSL certificate chain and performing its validation. It is important to highlight that OpenSSL and Android Security API are not used in these processes, thus your application will be resistive to attacksaimed to bypassing HTTPS certificate validation: modification of OpenSSL, replacing/adding forged CA certificates into TrustStore, replacing TrustManager in Android Security API, imposition of a forget certificate chain when Android Security API is used.
DexProtector Enterprise supports the standard approach of configuring SSL Pinning/HTTP Public Key Pinning - Network Security Configuration, which is available for Android N ([see details here]) What is crucial, DexProtector Enterprise works with a standard configuration and it works for all the Android versions that are supported by DexProtector, not only for Android N.

Environment checks and device attestation
DexProtector Enterprise allows using different environment and device checks in protected applications. The following checks are supported:

-	Emulator Detection
-	Root Detection
-	Root Cloaking Detection
-	Debug Detection
-	Hooks Detection (xposed, luckypatcher)
-	Custom Firmware Detection
-	Wireless Secure Status Monitoring

Every single check consists of two phases:
`Probe` - at this phase the device/environment data is being collected
`Callback` - processing of the check's results


For each check it is needed to set its own `Probe` and `Callback` methods and DexProtector will automatically handle them.
The `Probe` setting requires a method that has `android.content.Context` as a parameter. The function that collects and processes environment/device data will be automatically embedded in the beginning of the method.

***Note***: This method ***must be called*** in your application prior to using the checks' results.
In order to configure the `Callback` it is needed to set two methods: first one will be called when the check has been successful, for example the Root Detection detected that the device was rooted. Second one will be called when the check was unsuccessful, i.e. the Root Detection did not find that the device was rooted. These methods should have `public static` modifier and `(Object data)` signature. Depending on the types of checks the required data will be passed as data parameter.

For example:

```
  public static positiveCheckCallback(Object o){
        // store information or call network service
    }

    public static negativeCheckCallback(Object o){
        // store information or call network service
    }
```

Please see details of how to configure these checks in the [Configuration File Format] section.

***Note***: We recommend to process the results of the check functions both on the client side (device) and on the server side.

##### Integrity Control

Integrity control, or tamper resistanse is ***turned on automatically*** if you are using DexProtector's ***Class Encryption*** and/or ***Hide Access*** functions; it prevents the APK-file from modification. DexProtector Enterprise allows you to manually configure the integrity control function: enable/disable the certificate check, APK contents check and tamper detection/notification - how the protected application behaves after it was modified.

##### Tamper Notifications

DexProtector Enterprise allows you to set actions that will be performed when there have been attempts to modify applications' content and/or the signature.

Every single integrity check consists of two phases:
`Probe` - at this phase the integrity of the apk file is being checked
`Callback` - processing of the check's results

For each check it is needed to set its own `Probe` and `Callback` methods and DexProtector will automatically handle them.
The `Probe` setting requires a method that has `android.content.Context` as a parameter. The function that checks the integrity of the apk will be automatically embedded in the beginning of the method.

***Note***: This method ***must be called*** in your application prior to using the checks' results.
In order to configure the `Callback` it is needed to set two methods: first one will be called when the application has been tampered. Second one will be called when the integrity checks have passed successfully. These methods should have `public static` modifier and `(Object data)` signature.

For example:
```
   public static positiveIntegrityCheckCallbackApkTampered(Object o){
        // report the fact of tampering to corporate servers
    }

    public static negativeIntegrityCheckCallbackApkOk(Object o){
        // everything is fine
    }
```

Link Dex Protector https://dexprotector.com/docs#online-activation-via-gui

   
   [Gradle]: <http://tools.android.com/tech-docs/new-build-system>
   [cheatdroid]: <https://play.google.com/store/apps/details?id=com.felixheller.sharedprefseditor&hl=en_GB>
   [LeakCanary]: <https://github.com/square/leakcanary>
   [here]: <https://github.com/square/leakcanary/blob/master/leakcanary-android/consumer-proguard-rules.pro>
   [attribute_filter]: <http://proguard.sourceforge.net/manual/attributes.html>
   [attribute names]: <http://proguard.sourceforge.net/manual/attributes.html>
   [processing a library]: <http://proguard.sourceforge.net/manual/examples.html#library>
   [producing useful obfuscated stack traces]: <http://proguard.sourceforge.net/manual/examples.html#stacktrace>
   [keep annotations]: <http://proguard.sourceforge.net/manual/examples.html#annotations>
 [DexGuard]: <https://docs.fabric.io/android/crashlytics/dex-and-proguard.html#using-dexguard>
 [see details here]: <http://developer.android.com/preview/features/security-config.html>
 [Configuration File Format]: <https://dexprotector.com/docs#configuration-file-format>
