1. download latest android-sdk version at https://github.com/opencv/opencv/releases
2. replace all file in directory
    * `/opencv-android/src/main/java` with `sdk/java/src`
    * `/opencv-android/src/main/jniLibs` with `sdk/native/libs`

3. test with `./gradlew clean assemble`
4. commit and push with new release tag and let [Travis-CI](https://travis-ci.org/piruin/opencv-android) work