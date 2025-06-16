# Build

The build is based on [bndtools][10]. All projects are in a single directory that also holds the .git configuration directory. Gradle is used to build the project via the `bnd` plugin. Using Eclipse or Intellij have plugins that do this automatically. After a build, the JAR files can be found in each project in the `target` directory.

The `org.alloytools.alloy.dist` project handles the assembly for a _fat_ JAR. It copies the output from the different projects into a single JAR and provides the manifest. This jar can be passed to java with `java -jar target/org.alloytools.alloy.dist.jar`. The JAR is the primary deliverable and will work on any system with a Java VM installed.

# Release

The process of releasing Alloy is as follows

* Make the release branch identical to the master branch.
* In the master branch
  * change the `base.version` in `cnf/build.bnd` to the next release
* In the release branch
  * remove the `-SNAPSHOT` suffix at the `-pom` property.
* Execute the workflow `release`. Select the `release` branch and provide the password(s) for the signing key. This will create a draft release that is only visible to administrators. After verifying that the draft works and is correct, release it via the Github UI.

If a fix must be made, make the fix in the `master` branch and cherry pick it on the `release` branch. The release workflow can be executed any number of times. 

# Signing

## Apple

Codesigning with Apple is extremely complex. An app for MacOS is a directory that contains lots of files. Code signing primarily means that all binaries in this directory recursively) must be signed. Signing creates a binary signature but it also adds _entitlements_ since many binaries run under the VM process. These entitlements are needed because the VM is generating code on the fly (JIT). The signing also seems to set a file that fixes the content of all other resources. After signing, the code needs to be notarized. This uploads the app directory as a zip file to Apple. Apple will then verify the application and inspect for bad stuff. If it is ok, it creates a ticket that can be added to the binary. When the app is started on a new Apple computer, this information is used to verify its trustworthiness.

In the Alloy build, these details are handled through the [Hydraulic Conveyor][3] app from the `org.alloytools.alloy.dist/conveyor` directory, see the [configuration file][4].

The `release` workflow uses the `release` environment. The release environment has the following secrets:

* `CONVEYOR_SIGNING_KEY` – The key for the Hydraulic Conveyor release tool. This key is used to default self sign binaries. If it needs to be replaced, follow the instructions at https://conveyor.hydraulic.dev/18.1/running/. After the new root key is created, set it in the `release` environment.
* `MACOS_SIGNING_KEY` – This is a p12 file that contains the signing certificate. This file can be [created][1] as an Apple Developer, which is about $100 per year.
* `MACOS_NOTARY_KEY` – Binaries must be notarized by Apple during the build process. The MacOS notary key is the [secret key][2] that is used to authenticate the developer. The actual authentication requires an issuer and id and a key id: these are hard coded in the `conveyor.conf` file. 

The Apple signing certificate is hard code to a developer (initially Peter Kriens). If it is necessary to replace this:

* Create an Apple Developer Account
* Use Keychain Access Certificate Assistant (under About) to create a certificate request file (CSR)
* Create a `Developer ID Application` certificate ![image](https://github.com/user-attachments/assets/cbc4d278-c786-4520-8bf3-22a83b283d7d)
* Add the new certificate to keychain. This will automatically associate with the private key from the CSR
* Export the new private key (under the certificate entry) to a p12 file and use a secret password.
* Convert the p12 file to base64 and set this text as the `release` environment MACOS_SIGNING_KEY secret.
* Create a an access key on https://appstoreconnect.apple.com/access/users
* Change the issuer id and key id in org.alloytools.alloy.dist/conveyor/conveyor.conf
* Change the `MACOS_NOTARY_KEY` secret in the `release` environment. It is already a text file.

## Windows

TBD

# Native Code

All native code is stored in the [org.alloytools.pardinus.native][6] project. The binaries are directly stored in the Git repository, they are not created on the fly during a build. There is a workflow `trigger-native` that will build the binaries for all platforms, merge the outputs and create a PR for the `master` branch.

The build process for the binaries is complicated. For each SAT solver, we have a clone of their Github repository in the Alloytools organization. If a new version is available, synchronize the clone via the Github UI. See for example [minisat][5]. Every repository has an `alloy` branch that contains Alloy specific changes from the base repository. This is often empty when there are no changes. However, this `alloy` branch needs to be set to the new main or master branch.

* For [electrod][7] binaries, the workflow `subflow-electrod` builds the `alloytools/electrod` repository and uploads the binaries.
* All other binaries are build via the workflow `subflow-native`.
* All binaries end up in a tree that is used from NativeCode like:
```
    native/
      darwin/
        amd64/
              ...
        arm64/
      windows/
        amd64/
      linux/
        amd64/
```

The [native-code][9] is build on a MacOS computer to be able to generate the MacOS binaries. The other binaries are created using Docker> A single [Makefile][8] drives the process for all platforms.

[1]: https://developer.apple.com/account/resources/certificates/list
[2]: https://appstoreconnect.apple.com/access/users
[3]: https://www.hydraulic.dev
[4]: https://github.com/AlloyTools/org.alloytools.alloy/blob/master/org.alloytools.alloy.dist/conveyor/conveyor.conf
[5]: https://github.com/AlloyTools/minisat
[6]: https://github.com/AlloyTools/org.alloytools.alloy/tree/master/org.alloytools.pardinus.native
[7]: https://github.com/grayswandyr/electrod/
[8]: https://github.com/AlloyTools/org.alloytools.alloy/blob/master/org.alloytools.pardinus.native/native-code/Makefile
[9]: https://github.com/AlloyTools/org.alloytools.alloy/blob/master/org.alloytools.pardinus.native/native-code/
[10]: https://github.com/bndtools/bnd