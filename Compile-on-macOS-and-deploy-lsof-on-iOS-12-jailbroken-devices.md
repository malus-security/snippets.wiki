### Configure lsof on macOS

Download the source code and unarchive it.

```sh
$ wget http://opensource.apple.com/tarballs/lsof/lsof-53.tar.gz
$ tar zvxf lsof-53.tar.gz
```

Go to the the `lsof-53/lsof` directory where you can find the `Configure`
script and run it with the argument `darwin`, as below:

```sh
$ cd lsof-53/lsof/
$ ./Configure darwin
```

You will likely get an output such as the one below:

```sh
$ ./Configure darwin
Unknown Darwin release: 19.2.0
Assuming Darwin 13.0
FATAL: can't find libproc.h
```

That's because the `Configure` script is expecting the `LSOF_INCLUDE` environment variable to be set to the include directory of your iPhone SDK. To find the include directory you first need to find the path to the SDK directory by running the command below:

```sh
$ xcrun --sdk iphoneos --show-sdk-path
/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS13.2.sdk
```

Now you can run the `./Configure` script and set the `LSOF_INCLUDE` environment variable to its value as below:

```sh
$ LSOF_INCLUDE=$(xcrun --sdk iphoneos --show-sdk-path)/usr/include ./Configure darwin
```

You might be missing some headers. Copy all of them from the [`lsof-helpers/missing-headers` directory in the repository](https://github.com/malus-security/snippets/tree/master/lsof-helpers) buy running the:

```sh
$ sudo cp -r missing-headers/* $(xcrun --sdk iphoneos --show-sdk-path)/usr/include/
```

After this is solved you should be able to configure (and then compile) lsof. The custom settings I chose that work for me are:

```sh
Do you want to take inventory (y|n) [y]? y
```

```sh
Do you want to customize (y|n) [y]? y 
```

```sh
HASSECURITY is disabled.

Enable HASSECURITY (y|n) [n]? y

HASSECURITY will be enabled.
```

```sh
HASNOSOCKSECURITY is disabled.

Enable HASNOSOCKSECURITY (y|n) [n]? y

HASNOSOCKSECURITY will be enabled.
```

```sh
WARNINGSTATE is enabled.

Disable WARNINGSTATE? (y|n) [n]? n

WARNINGSTATE will not be changed.
```

```sh
WARNDEVACCESS is disabled.

Enable WARNDEVACCESS (y|n) [n]? n

WARNDEVACCESS will not be changed.
```

Here I chose no to avoid using `rereaddev`.

```sh
HASDCACHE is disabled.

Enable HASDCACHE (y|n) [n]? n 

HASDCACHE will not be changed.
```

```sh
HASKERNIDCK is enabled.

Disable HASKERNIDCK (y|n) [n]? y

HASKERNIDCK will be disabled.
```

```sh
A new machine.h file has been created in "new_machine.h".

Do you want to rename machine.h to machine.h.old and replace it with
new_machine.h (y|n) [y]? y
```

### Compile lsof on macOS

Now the configuration should be done and you can compile the code.
```sh
$ make CC="$(xcrun --sdk iphoneos --find clang) -isysroot $(xcrun --sdk iphoneos --show-sdk-path) -arch armv7 -arch armv7s -arch arm64 -miphoneos-version-min=8.1"
```

### Deploy lsof

The fat-binary we have now has to be signed with the certificate. You can find
your `CERT_ID` but running `security find-identity`

```sh
$ codesign -fs CERT_ID lsof
```

Extract the arm64 binary from the fat-binary using `jtool`.

```sh
$ jtool -arch arm64 -e arch lsof
$ mv lsof.arch_arm64 lsof_arm64
$ chmod a+x lsof_arm64
```

Add entitlement and self sign binary.
```sh
$ jtool -arch arm64 --sign --ent ent.xml lsof_arm64
$ mv out.bin lsof_ent
```

Now transfer `lsof_ent` to the iOS device. If it runs a version of iOS that is 12 or greater, you have to inject this binary to the Trust Cache to be able to run it.

```sh
$ #on the Apple device
$ inject lsof_ent
$ ./lsof_ent
(...)
```

#### Useful links and credits
1. https://www.talkain.com/2016/09/compiling-lsof-for-ios-device-on-mac-osx.html
2. https://github.com/emonti/iOS_app_re_tools/tree/master/missing_headers