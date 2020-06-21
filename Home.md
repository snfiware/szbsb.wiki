# Usage
Since this software (by license) can be used in the area of Munich, Germany only we decided to not put it to GooglePlay. To install it to your device you have to trust us by downloading a prepackaged  [APK](https://github.com/snfiware/szbsb/releases) or you build it from source on your own.<p/>
As we do not provide our signing keys to public your build will be different from ours.
# Build from source
- You need [Android Studio](https://developer.android.com/studio) (we use 4.0) - download and install it
     - On Ubuntu (we use 18.04LTS) you may prefer: <code>sudo snap install android-studio</code>
     - Using Android Studio checkout sources by: File / New / Project From Version Control: https://github.com/snfiware/szbsb.git
- With [Chaquopy 7.0.2](https://chaquo.com/chaquopy/chaquopy-version-7-0-2/) you need Python 3.8
    - On Linux: <code>sudo snap install python38</code>
    - On Windows: [follow these instructions](https://www.python.org/downloads/release/python-380/)
# Pitfalls
- On Linux you may encounter weird errors building from source due to missing distutils, try:
    - <code>sudo apt-get install python3-distutils</code>
- We do not provide our signing keys nor our chaquopy license keys to public. This impacts  
    - your release builds will not work
    - your debug builds will work if you choose the product flavor "public" (see toolbar build variants) or you may provide own signing configuration
    - Chaquopy will show a toast indicating this issue on startup
