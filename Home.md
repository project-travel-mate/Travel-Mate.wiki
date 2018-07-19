# Welcome to the Travel-Mate Android App wiki!

# Getting Started
These instructions will get you a copy of the project up and running on your local machine for development and testing purposes.

### Prerequisites
- [Android Studio][android-studio], with a recent version of the Android SDK.

### Installation
- Clone this repository and import into **Android Studio**
```bash
git clone git@github.com:project-travel-mate/Travel-Mate.git
```
- Import the `Android` directory in **Android Studio**
- Build & run the project in emulator or any real android device.

### Running the tests
We have added checkstyle rules to the application. Run the following command to run the checkstyle.
```
./gradlew checkstyle
```
Run the following command to check for any build failure.
```
./gradlew assembleDebug assembleRelease
```

## License

This project is licensed under the MIT License - see the [LICENSE.md](https://github.com/project-travel-mate/Travel-Mate/blob/master/LICENSE) file for details


[android-studio]: http://developer.android.com/sdk/

