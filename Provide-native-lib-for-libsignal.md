# Native libraries

Signal-cli depends on a [libsignal-client](https://github.com/signalapp/libsignal-client) library. It is a rust library and needs to be compiled for a specific processor architecture and operating system that it will be used on.

Signal-cli releases include the pre-compiled binaries for x86_64 Linux (with a recent enough version of `glibc`, see [#643](https://github.com/AsamK/signal-cli/issues/643)). For other platforms the library needs to be compiled from source.

##### zkgroup

Note: prior to libsignal-client `v0.10.0` (i.e. prior to and including signal-cli `v0.9.2`) another rust library has been required - [zkgroup](https://github.com/signalapp/zkgroup/). See [older version of this page](https://github.com/AsamK/signal-cli/wiki/Provide-native-lib-for-libsignal/013fa8aeaf47cbc72750f0774ffc9880aa09fe0c#libzkgroup) for building instructions.


## Pre-built

Pre-compiled versions of signal-cli for most popular platforms are available in
https://github.com/exquo/signal-libs-build/

It is planned to eventually include them in this repository's releases ([#677](https://github.com/AsamK/signal-cli/issues/677)).

### Official
Starting with libsignal-client `v0.10.0` the Linux, MacOS and Windows builds of libsignal-client are available in the upstream [releases](https://github.com/signalapp/libsignal-client/releases/).


## Manual build

### Dependencies

- JDK
- gradle
- rust (Guide [here](https://www.rust-lang.org/tools/install))
- protocol buffer compiler ("apt install protobuf-compiler")

#### Download libsignal-client source

Clone [libsignal-client](https://github.com/signalapp/libsignal-client) with `git`, or download the "Source code" file from the [releases page](https://github.com/signalapp/libsignal-client/releases/) (see below for choosing the version from the releases).

##### Determine the required libsignal-client version

Every signal-cli release requires a specific version of libsignal-client. The version number is a part of a `signal-client-java-<VERSION>.jar` filename in signal-cli's `lib` directory. For instance, for signal-cli v0.9.2, the file is

	signal-cli-0.9.2/lib/signal-client-java-0.9.7.jar

This is the file path if you have downloaded a signal-cli release. If you have built signal-cli from source, the path will be

	signal-cli/build/install/signal-cli/lib/signal-client-java-0.9.7.jar
	

So the required libsignal-client version is `0.9.7`.


### Build

Once everything is setup, navigate to the root of the libsignal-client codebase:
```sh
$ cd java
$ # Prevent building the android library
$ sed -i "s/, ':android'//" settings.gradle
$ ./build_jni.sh desktop
```
Then the native lib can be found in the libsignal-client sub-directory: `target/release/libsignal_jni.so` (the file extension will be `.dylib` on MacOS and `.dll` on Windows, instead of `.so`).


### Using the new libsignal-client lib file

Once you have your library file, it can be bundled in the root of the `signal-client-java-*.jar` file (but only for one architecture at a time). 

First, the currently bundled file needs to be removed:

	zip -d signal-cli/lib/signal-client-java-*.jar libsignal_jni.so

For signal-cli to be able to use the newly compiled library file, it can either be bundled into the `.jar` file with

	zip signal-cli/lib/signal-client-java-*.jar libsignal_jni.so

or be placed on the Java library path (see below). Only if there is no bundled file will libsignal search the library path (`java.library.path`) for the `.dylib`/`.so`/`.dll` file.

Note: on Windows, bundling the compiled `signal_jni.dll` file does not seem to work: see [#517](https://github.com/AsamK/signal-cli/issues/517). (According a [comment](https://github.com/AsamK/signal-cli/issues/517#issuecomment-894677266) in that thread, bundling does work if the files are renamed).


#### Java library path

##### Finding the default `java.library.path`

This [Java program](https://stackoverflow.com/a/20498049) can output any system property, including `java.library.path`. Note that there may be multiple paths to choose from, they are separated with a colon.

##### Overriding `java.library.path`

If your `java.library.path` doesn't have any usable paths or you wish to not use the system defaults, then you can override the paths by modifying the final line of `build/install/signal-cli/bin/signal-cli`
```bash
JAVA_LIBRARY_PATH="-Djava.library.path=/your/java/library/path"
exec "$JAVACMD" "$JAVA_LIBRARY_PATH" "$@"
```
Make sure to place your `.dylib`/`.so`/`.dll` file in that folder. Be aware that this method isn't ideal since if you rebuild signal-cli, then the script may be regenerated and you'll need to set this again.
