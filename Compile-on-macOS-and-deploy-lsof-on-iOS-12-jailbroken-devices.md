These are instructions to build and deploy `lsof` tool (_list open files_) on iOS. Building is done on macOS. The resulting executable (Mach-O format running on ARM64) is to be deployed on a jailbroken iOS device. It can then be used to list open files and sockets for iOS processes.

### Configure lsof (on macOS)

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

That's because the `Configure` script is expecting the `LSOF_INCLUDE` environment variable to be set to the include directory of your iPhone SDK. The include directory is shown by the `xcrun` command such asn below:

```sh
$ xcrun --sdk iphoneos --show-sdk-path
/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS13.2.sdk
```

Now run `./Configure` script and set the `LSOF_INCLUDE` environment variable:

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

### Build lsof (on macOS)

Now the configuration should be done and you can compile the code:
```sh
$ make CC="$(xcrun --sdk iphoneos --find clang) -isysroot $(xcrun --sdk iphoneos --show-sdk-path) -arch armv7 -arch armv7s -arch arm64 -miphoneos-version-min=8.1"
```

This results in the creation of the `lsof` Mach-O fat binary (dubbed _universal binary_) running on ARMv7, ARMv7s and ARM64:

```
$ file lsof
lsof: Mach-O universal binary with 3 architectures: [armv7:Mach-O armv7 executable, flags:<NOUNDEFS|DYLDLINK|TWOLEVEL>] [armv7s:Mach-O armv7s executable, flags:<NOUNDEFS|DYLDLINK|TWOLEVEL>] [arm64:Mach-O 64-bit arm64 executable, flags:<NOUNDEFS|DYLDLINK|TWOLEVEL|PIE>]
```

### Prepare lsof for deployment (on macOS)

Prior to deployment, the `lsof` universal binary must be signed with a developer certificate. You can find your certificate ID by running:

```sh
$ security find-identity
[...]
1) XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX "iPhone Developer: Malus Security (ZZZZZZZZZZ)"
[...]
```

The certificate ID is the 10 character string at the end of the line, marked with `ZZZZZZZZZZ` above. Use `codesign` and the certificate ID in the command below (replace `ZZZZZZZZZZ` with the actual ID):
```sh
$ codesign -fs ZZZZZZZZZZ lsof
```

When running the command above, you will likely be prompted multiple times for the user login password to access the password chain.

Download [http://newosxbook.com/tools/jtool.tar](jtool) (the link points to `jtool` **not** `jtool2`, and that's OK). Use `jtool` to process then universal binary `lsof` and extract the ARM64-only version of a binary in `lsof_arm64` such as below:

```sh
$ jtool -arch arm64 -e arch lsof
Selected architecture (arm64) starts at 344064 and spans 168304 bytes - written to lsof.arch_arm64
$ chmod a+x lsof.arch_arm64
```

Add the [CLI run entitlement](https://github.com/malus-security/snippets/tree/master/ios-hello-cli) (named `ent.xml`) to the `lsof.arch_arm64` binary and then self sign binary using the commands:
```sh
$ jtool --inplace -arch arm64 --sign --ent ent.xml lsof.arch_arm64
```

You can check the entitlement in the `lsof.arch_arm64` executable by running:
```sh
$ jtool --ent lsof.arch_arm64
```

### Deploy lsof (on iOS)

Now transfer the `lsof.arch_rm64` executable file to the iOS device. You will most likely use SSH (the `scp` command). If the device runs iOS >= 12, you have to inject the binary to the Trust Cache:

```sh
$ #on the iOS device
$ inject lsof.arch_arm64
```

Now you can run the `lsof.arch_arm64` executable:

```sh
$ #on the iOS device
$ ./lsof.arch_arm64
(...)
```

### Useful links and credits
1. https://www.talkain.com/2016/09/compiling-lsof-for-ios-device-on-mac-osx.html
2. https://github.com/emonti/iOS_app_re_tools/tree/master/missing_headers