\# FamilyTube 📺



A lightweight Android TV application that provides a fullscreen, remote-friendly YouTube web experience.



\## Features



\- Fullscreen Android TV interface

\- YouTube web playback using Android WebView

\- TV remote navigation

\- Back-button support

\- Fullscreen video handling

\- Lightweight Java implementation

\- Runs independently without a laptop after installation



\## Technology Stack



| Technology | Details |

|---|---|

| Language | Java |

| Platform | Android TV |

| Android SDK | API 34 |

| Build system | Gradle 8.9 |

| Android Gradle Plugin | 8.5.2 |

| Minimum Android version | Android 8.0 (API 26) |



\## Building



Clone the repository and run:



```bash

gradlew.bat assembleDebug

```



The debug APK will be generated at:



`app/build/outputs/apk/debug/app-debug.apk`



\## Installation



Install the APK using Android Debug Bridge (ADB):



```bash

adb install -r app/build/outputs/apk/debug/app-debug.apk

```



\## Current Limitations



\- Ad blocking is not implemented.

\- YouTube website behavior and playback depend on WebView compatibility.

\- Some Google account features may be restricted.

\- Display scaling and remote navigation may vary between televisions.



\## Disclaimer



FamilyTube is an independent, unofficial Android TV web application. It is not affiliated with, sponsored by, or endorsed by YouTube or Google.



YouTube and related trademarks belong to their respective owners.



\## Project Status



\*\*Experimental prototype:\*\* FamilyTube v1.1.



Further improvements are planned for interface scaling, playback reliability, remote navigation and performance.



