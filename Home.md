# Getting Started
These instructions will get you a copy of the project up and be running on your local machine for development and testing purposes.

### Prerequisites
- [Android Studio][android-studio], with a recent version of the Android SDK.

### Installation
- Download the application from play store from [here](https://play.google.com/store/apps/details?id=io.github.project_travel_mate)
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

### Checkstyle violations error
We have added checkstyle file to maintain a coding standard throughout the application.
If you face any checkstyle errors, check out the html file at `Android/app/build/reports/checkstyle/checkstyle.html`. It will give you a complete report of where the checkstyle is failing.

## License

This project is licensed under the MIT License - see the [LICENSE.md](https://github.com/project-travel-mate/Travel-Mate/blob/master/LICENSE) file for details


[android-studio]: http://developer.android.com/sdk/

