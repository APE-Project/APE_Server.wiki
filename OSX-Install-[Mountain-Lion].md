# From source

### First steps
To install APE Server from source on OSX, you must install the latest version of **XCode** from the Mac App Store. Installing Xcode will allow you to easily install the necessary tools. Once Xcode is installed, goto **Xcode -> Preferences -> Downloads** and install the **Command Line Tools**.

![Xcode](http://i.imgur.com/0hlX5KX.png)

Spidermonkey requires gcc-4.2 and g++-4.2 commands to compile. Run those two lines as root to create a symlink to the right files:

```
ln -s /usr/bin/gcc /usr/bin/gcc-4.2
ln -s /usr/bin/g++ /usr/bin/g++-4.2
```

### MySQL Support
In order to enable MySQL support in APE Server, you first need to install the latest version of MySQL. You'll find a DMG package on [the official MySQL website](http://dev.mysql.com/downloads/mysql/5.0.html#macosx-dmg). 

Once installed, you need to copy or link some libraries where MySAC will be able to find it. As root, do:

```
mkdir /usr/include/mysql/
cp -R /usr/local/mysql/include/* /usr/include/mysql
cp /usr/local/mysql/lib/libmysqlclient_r.* /usr/lib
```
You can omit these step if you don't wish to build Ape with MySQL support.

### Compile APE
You should now be able to compile APE using `./build.sh` command inside the APE Server source folder. 


# From binaries
For MySQL support, Ape requires the `libmysqlclient_r.15.dylib` library. First, copy `dist/libmysqlclient_r.15.dylib` to `/usr/local/mysql/lib/` or install MySQL using the DMG from the MySQL website. 

Ape can then be run as usual using the `./aped` command inside `./bin`. If the library is missing, errors will be thrown and Ape won't be able to work. 