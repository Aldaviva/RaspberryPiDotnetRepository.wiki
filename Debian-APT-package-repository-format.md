*This document describes how developers can create new Debian packages and repositories. It is not needed if you only want to install existing packages from a repository, such as the [Raspberry Pi OS .NET APT Package Repository](https://github.com/Aldaviva/RaspberryPiDotnetRepository?tab=readme-ov-file#readme).*

To make a Debian APT repository with one package, you need at least **3** files. In this example, the package is named `dotnet-runtime-8.0` with version `8.0.8-0`, and it targets Debian 12 Bookworm on 32-bit ARM CPUs.

- [`.deb`](#deb) (e.g. `packages/dotnet-runtime-8.0.8-0-armhf.deb`)<br>↑ refers to
- [`Packages.gz`](#packagesgz) (e.g. `dists/bookworm/main/binary-armhf/Packages.gz`)<br>↑ refers to
- [`InRelease`](#inrelease) (e.g. `dists/bookworm/InRelease`)<br>↑ downloads
- [`apt-get`](#installation)

## `.deb`

- Purpose: contains files to install, scripts to run, and metadata for your package
- Quantity: one per package, version, CPU architecture, and possibly Debian version if there are differences
- Path: a `.deb` file in any subdirectory (possibly nested) of the repository's root directory, such as `packages` or `pool`
- File type: [AR archive](https://en.wikipedia.org/wiki/Ar_(Unix)) (Common variant)
- [Archive contents](https://en.wikipedia.org/wiki/Deb_(file_format))
    1. File `debian-binary`
        - Contents: `2.0\n` (ASCII encoded)
    1. File [`control.tar.gz`](https://en.wikipedia.org/wiki/Deb_(file_format)#Control_archive)
        - [`./control`](#control-package-metadata-file): text file containing the metadata for your package
        - `./conffiles`: text file that specifies which installed files in the package are configuration files, relevant during upgrades
        - `./postinst` and other scripts to run at different lifecycles of the package installation
        - The TAR archive can also be compressed with [XZ](https://arstechnica.com/security/2024/03/backdoor-found-in-widely-used-linux-utility-breaks-encrypted-ssh-connections/) or Zstd, instead of Gzip
    1. File `data.tar.gz`
        - Contents: a Gzipped TAR archive that contains all the files to extract to disk when your package is installed. May contain symlinks, subdirectories, file permissions, owners, and groups.
        - The TAR archive can also be compressed with [XZ](https://arstechnica.com/security/2024/03/backdoor-found-in-widely-used-linux-utility-breaks-encrypted-ssh-connections/), Bzip2, Zstd, or LZMA (Lzip), instead of Gzip

### `control` package metadata file
- Purpose: This text file contains metadata about your package.
- Format: linefeed-separated list of key-value pairs, where keys and values are separated by `: `
- See also [Debian Policy Manual: Control files and their fields: Debian binary package control files – `DEBIAN/control`](https://www.debian.org/doc/debian-policy/ch-controlfields.html#debian-binary-package-control-files-debian-control)

#### Fields
*❗ = required*

<dl>
<dt><a href="https://www.debian.org/doc/debian-policy/ch-controlfields.html#architecture">Architecture</a> ❗</dt><dd>The <a href="https://www.debian.org/doc/debian-policy/ch-customized-programs.html#architecture-specification-strings">CPU architecture</a> that this package runs on, or <code>all</code> if it is CPU-agnostic (like a script or metapackage). Common choices are <code>armhf</code>, <code>arm64</code>, <code>amd64</code>, and <code>i386</code>.</dd>
<dt><a href="https://www.debian.org/doc/debian-policy/ch-relationships.html">Depends</a></dt><dd>Comma-separated list of other packages that must also be installed along with this package. Can specify version inequalities in parentheses and alternatives separated by vertical pipes. Unknown alternatives are silently ignored.</dd>
<dt><a href="https://www.debian.org/doc/debian-policy/ch-relationships.html">Description</a> ❗</dt><dd>Free-form descriptive text explaining what this package is and does. The first line is a summary. The remaining lines are the body, prepended by spaces and separated by linefeeds. Each empty and whitespace-only line in the body is replaced with <code> .</code> (a space followed by a period). Non-empty lines in the body are not allowed to start with <code> .</code>, so replace leading periods with another character like <code>․</code> (U+2024 ONE DOT LEADER).</dd>
<dt><a href="https://www.debian.org/doc/debian-policy/ch-controlfields.html#homepage"">Homepage</a></dt><dd>URL of a web page related to this package</dd>
<dt><a href="https://www.debian.org/doc/debian-policy/ch-controlfields.html#installed-size">Installed-Size</a></dt><dd>Sum of the sizes of all the files that will be installed by this package, in kilobytes, rounded to the nearest integer of KB, with no separators or decimal places. Directories and symlinks each count as 1KB.</dd>
<dt><a href="https://www.debian.org/doc/debian-policy/ch-controlfields.html#maintainer">Maintainer</a> ❗</dt><dd>Name and email address of a person who works on this package, in the form <code>Name &lt;name@email.com&gt;</code></dd>
<dt><a href="https://www.debian.org/doc/debian-policy/ch-controlfields.html#package">Package</a> ❗</dt><dd>Name of the package. This is what users will type into <code>apt install</code>.</dd>
<dt><a href="https://www.debian.org/doc/debian-policy/ch-archive.html#s-priorities">Priority</a></dt><dd>How important this package is to a functioning system, usually <code>optional</code></dd>
<dt><a href="https://www.debian.org/doc/debian-policy/ch-relationships.html#virtual-packages-provides">Provides</a></dt><dd>Comma-separated list of virtual packages that this package implicitly fulfills. This allows users or downstream packages to install or depend on one virtual package, and as long as you have installed any of the concrete packages that Provide it, the dependency will be fulfilled. Useful if there are multiple package names that provide different versions or alternatives of the same functionality.</dd>
<dt><a href="https://www.debian.org/doc/debian-policy/ch-archive.html#s-subsections">Section</a></dt><dd>A topic or theme of the package. For a more up-to-date list than the Policy Manual's, see the <a href="https://packages.debian.org/stable/">official Debian section lists for different releases</a> (use the final URL path segment like <code>devel</code>, not the user-facing label like "Development").</dd>
<dt><a href="https://www.debian.org/doc/debian-policy/ch-controlfields.html#version">Version</a> ❗</dt><dd>The version number of this build of the package</dd>
</dl>

#### Example contents
```text
Architecture: armhf
Depends: dotnet-cli (>= 8.0.8-0), libc6, libgcc-s1 | libgcc1, libgssapi-krb5-2, libicu72 | libicu67 | libicu63, libssl3 | libssl1.1, libstdc++6, tzdata, zlib1g
Description: .NET CLI tools and runtime
 ․NET is a fast, lightweight, and modular platform for creating cross platform applications that work on GNU/Linux, Mac OS, and Windows.
 .
 It particularly focuses on creating console applications, web applications, and microservices.
 .
 ․NET contains a runtime conforming to .NET Standards, a set of framework libraries, an SDK containing compilers, and a 'dotnet' CLI application to drive everything.
Homepage: https://dot.net/
Installed-Size: 64815
Maintainer: Ben Hutchison <ben@aldaviva.com>
Package: dotnet-runtime-8.0
Priority: optional
Provides: dotnet-runtime-8.0-or-greater, dotnet-runtime-7.0-or-greater, dotnet-runtime-6.0-or-greater
Section: devel
Version: 8.0.8-0
```

### Verification
After building a `.deb` file, you can verify it using official tools to see if it's valid, especially if you're getting errors.
|command|description|
|-|-|
|`dpkg --info dotnet-runtime-8.0.8-0-armhf.deb`|show metadata of package file|
|`dpkg --contents dotnet-runtime-8.0.8-0-armhf.deb`|list files to install|
|`dpkg --extract dotnet-runtime-8.0.8-0-armhf.deb outDir`|extract files to directory|
|`dpkg-deb --raw-extract dotnet-runtime-8.0.8-0-armhf.deb outDir`|extract files and metadata to directory|
|`dpkg --install dotnet-runtime-8.0.8-0-armhf.deb`|install|
|`dpkg --status dotnet-runtime-8.0`|show metadata of installed package|
|`dpkg --remove dotnet-runtime-8.0`|uninstall, retains configuration files|
|`dpkg --purge dotnet-runtime-8.0`|uninstall, deletes configuration files|

## `Packages.gz`

- Purpose: list all the control metadata files' contents for each `.deb` package file
- Quantity: one per Debian version, CPU architecture, and component (`main`)
- Path: `dists/$distribution/$component/$arch/Packages.gz`
    - `$distribution` = Debian major version distribution, suite, or codename, such as `bookworm`, `bullseye`, `stable`, or `oldstable`
    - `$component` = usually `main`
    - `$arch` = CPU architecture, like `armhf`
- Format: blank line separated strings (two linefeeds between each entry)
- File type: Gzipped plaintext
    - Can also be compressed with [XZ](https://arstechnica.com/security/2024/03/backdoor-found-in-widely-used-linux-utility-breaks-encrypted-ssh-connections/), Bzip2, or LZMA
- Recommended additional files for older clients
    - `Packages`: this file but not Gzipped (if this file exists, it must also appear in [`InRelease`](#inrelease))


### Fields
The entries in this text file are a superset of the control metadata text from each `.deb` package file, with three extra fields added per file.

*❗ = required*

<dl>
<dt><a href="#control-package-metadata-file">All fields from <code>control</code></a> ❗</dt><dd>Include all of the fields from <a href="#control-package-metadata-file"><code>./control</code></a> inside each <code>.deb</code> file's <code>control.tar.gz</code></dd>
<dt><a href="https://wiki.debian.org/DebianRepository/Format#Filename">Filename</a> ❗</dt><dd>Path to the <code>.deb</code> file, relative to the repository root, separated by forward slashes (such as <code>packages/dotnet-runtime-8.0.8-0-armhf.deb</code>)</dd>
<dt><a href="https://wiki.debian.org/DebianRepository/Format#Size.2C_MD5sum.2C_SHA1.2C_SHA256.2C_SHA512">SHA256</a> ❗</dt><dd>Lowercase hexadecimal SHA-256 hash of the <code>.deb</code> file</dd>
<dt><a href="https://wiki.debian.org/DebianRepository/Format#Size.2C_MD5sum.2C_SHA1.2C_SHA256.2C_SHA512">Size</a> ❗</dt><dd>File size of the <code>.deb</code> file, in bytes, with no separators (unlike <code>Installed-Size</code>, which is in kilobytes)</dd>
</dl>

### Example contents
```text
Architecture: armhf
Depends: dotnet-cli (>= 8.0.8-0), libc6, libgcc-s1 | libgcc1, libgssapi-krb5-2, libicu72 | libicu67 | libicu63, libssl3 | libssl1.1, libstdc++6, tzdata, zlib1g
Description: .NET CLI tools and runtime
 ․NET is a fast, lightweight, and modular platform for creating cross platform applications that work on GNU/Linux, Mac OS, and Windows.
 .
 It particularly focuses on creating console applications, web applications, and microservices.
 .
 ․NET contains a runtime conforming to .NET Standards, a set of framework libraries, an SDK containing compilers, and a 'dotnet' CLI application to drive everything.
Homepage: https://dot.net/
Installed-Size: 64815
Maintainer: Ben Hutchison <ben@aldaviva.com>
Package: dotnet-runtime-8.0
Priority: optional
Provides: dotnet-runtime-8.0-or-greater, dotnet-runtime-7.0-or-greater, dotnet-runtime-6.0-or-greater
Section: devel
Version: 8.0.8-0
Filename: packages/dotnet-runtime-8.0.8-0-armhf.deb
Size: 29350430
SHA256: 96b9391674b36ddb5c9a3367058c6fd7c31501c336727cc95f3d014fedda4586

Architecture: armhf
Depends: dotnet-runtime-8.0 (= 8.0.8-0)
Description: ASP.NET Core runtime
 The ASP.NET Core runtime contains everything needed to run .NET web applications. It includes a high performance Virtual Machine as well as the framework libraries used by .NET applications.
 .
 ASP.NET Core is a fast, lightweight, and modular platform for creating cross platform applications that work on GNU/Linux, Mac OS, and Windows.
 .
 It particularly focuses on creating console applications, web applications, and microservices.
Homepage: https://dot.net/
Installed-Size: 24912
Maintainer: Ben Hutchison <ben@aldaviva.com>
Package: aspnetcore-runtime-8.0
Priority: optional
Provides: aspnetcore-runtime-8.0-or-greater, aspnetcore-runtime-7.0-or-greater, aspnetcore-runtime-6.0-or-greater
Section: devel
Version: 8.0.8-0
Filename: packages/aspnetcore-runtime-8.0.8-0-armhf.deb
Size: 10598480
SHA256: 83400e6c6105b4b9847c32331a77182716b965096d567e0476feef4697b1150e
```

## `InRelease`

- Purpose: list and hash the [per-architecture package metadata lists](#packagesgz) for a given Debian version
- Quantity: one per Debian major version
- Path: `dists/$distribution/InRelease`
    - `$distribution` = Debian major version distribution, suite, or codename, such as `bookworm`, `bullseye`, `stable`, or `oldstable`
- Format: linefeed-separated list of key-value pairs, where keys and values are separated by `: `
- File type: plaintext
    - [PGP](#pgp-signing) clearsigned using `gpg --sign --clearsign --armor` (file contents are wrapped inline with a PGP signature)
- Recommended additional files for older clients
    - `Release`: this file with no inline PGP signature
    - `Release.gpg`: [PGP](#pgp-signing) detached signature of `Release` generated using `gpg --sign --detach-sign --armor`

### Fields
*❗ = required*

<dl>
<dt><a href="https://wiki.debian.org/DebianRepository/Format#Architectures">Architectures</a> ❗</dt><dd>The union of CPU architecture names of all packages that target this Debian version, separated by spaces</dd>
<dt><a href="https://wiki.debian.org/DebianRepository/Format#Codename">Codename</a> ❗</dt><dd>Debian version codename, like <code>bookworm</code> or <code>bullseye</code>. Required if <code>Suite</code> is missing.</dd>
<dt><a href="https://wiki.debian.org/DebianRepository/Format#Components">Components</a> ❗</dt><dd>Usually just <code>main</code>, but sometimes <code>nonfree</code> or <code>testing</code> are used. Space-separated.</dd>
<dt><a href="https://wiki.debian.org/DebianRepository/Format#Date.2C_Valid-Until">Date</a> ❗</dt><dd>When this file was generated, in UTC and RFC 1123 format</dd>
<dt><a href="https://wiki.debian.org/DebianRepository/Format#A.22Release.22_files">Description</a></dt><dd>Free-form descriptive text about this repository</dd>
<dt><a href="https://wiki.debian.org/DebianRepository/Format#Label">Label</a></dt><dd>Free-form name of the repository</dd>
<dt><a href="https://wiki.debian.org/DebianRepository/Format#Origin">Origin</a></dt><dd>Your name or organization</dd>
<dt><a href="https://wiki.debian.org/DebianRepository/Format#MD5Sum.2C_SHA1.2C_SHA256">SHA256</a> ❗</dt><dd>List of per-architecture package list files for this Debian version (<code>Packages[.gz]</code>) on separate lines, in the following format (there is a leading space on each line). If <code>Packages.gz</code> and <code>Packages</code> both exist, they must each be listed on their own lines.
    <pre> $hash $size $path</pre>
    <dl>
        <dt><code>$hash</code> ❗</dt><dd>Lowercase hexadecimal SHA-256 hash of a <code>Packages[.gz]</code> package list file that targets this Debian version</dd>
        <dt><code>$size</code> ❗</dt><dd>Number of bytes of the package list file, without separators</dd>
        <dt><code>$path</code> ❗</dt><dd>Path to the package list file, relative to this <code>InRelease</code> file, using forward slash separators.</dd>
    </dl>
</dd>
<dt><a href="https://wiki.debian.org/DebianRepository/Format#Suite">Suite</a> ❗</dt><dd>The Debian stability indicator, like <code>unstable</code>, <code>testing</code>, <code>stable</code>, or <code>oldstable</code>. Required if <code>Codename</code> is missing.</dd>
</dl>

### Example contents
```text
-----BEGIN PGP SIGNED MESSAGE-----
Hash: SHA256

Origin: Ben Hutchison
Label: .NET for Raspberry Pi OS
Codename: bookworm
Suite: stable
Architectures: armhf arm64
Components: main
Description: ARM packages of .NET Runtimes and SDKs for Raspberry Pi OS
Date: Thu, 29 Aug 2024 04:35:54 GMT
SHA256:
 2c033756b9870d1dda6641028ccde7fa6009244a1340cd228d42426eac9cf084 3127 main/binary-armhf/Packages.gz
 c7538fe49a49f5c0663045d3f0734a7e9df049e1121569719368ed84d1c780f3 19810 main/binary-armhf/Packages
 8e8217243138f72e6f640f576f49d8cf6d7e126961f3dcdd3355f843855442b0 3127 main/binary-arm64/Packages.gz
 b75bd84c341437b1c6102412ed82b8915b386a980fd1432740fe79825d48c13a 19812 main/binary-arm64/Packages
-----BEGIN PGP SIGNATURE-----
Version: BouncyCastle.NET Cryptography (net6.0) v2.4.0+83ebf4a805

iQJgBAEBCABKBQJmz/qrQxxCZW4gSHV0Y2hpc29uIChSYXNwYmlhbiBERUIgcGFj
a2FnZSByZXBvc2l0b3J5KSA8YmVuQGFsZGF2aXZhLmNvbT4ACgkQRdZvBUq5pmrp
8BAAptQBxfxCSHQg0hYM8Vpq3noJL2Dz6fW80KE956KId5a3l7a6cr8fwrfXBQ5X
52D71mzMvYuJ+kgZlMfvYAeP5JId0THh92thcNIrzhUzQr6YZ4GLl+ySME2gHxRf
Wi+W60q3mKx8A6h3+e6Yy+EypOEdG/aE0ntIhVEl3p7dNb/YH0B6dExN8ulgwa/Z
QLWvFBTvcQZsJjA8QlQPYj7VAjVaaQJpFxdfNCGMxlQNcAsZ2VpiSPhd1h1SGbzi
juWSuzqLWJm+gpQQv72RoMWqscEFm9gXEX0g1bTTnechhaiA0Rfbo26IHZw72zXD
9FvUrf+fc+mFSnMlEqTPp8K9sHQA/o90tj6WhijOq4zCak6jNigiHJZMpjXOga8/
6E3m2tCLUb6ZE/KWAWajRinuH5rh3gp8eacDYX1Ww7hcwfBX/mpm08kE9YHD8BlM
JTJQl44ccqRcl/w7EP6S/LVib4C3wMSrISRtOnoBebZT+SJ5JhiXxC74ERWK/5mU
j4Eu+JmFlyjV/WO20dw0qFo+txYg3DjjWgSzxXQ95yBhm5F0175wgED96qhOR2GS
97vX8NzDEag+wYFAe8l0sA0byXXdinfhhcRjXDHUVf4PdPcp5QGcl8RZzBs1l3s4
c8ilkniDh/ARvdHVQqXkjsPZ+qmTCUjSCJ3cRkQwFb82eZ8=
=Z7zp
-----END PGP SIGNATURE-----
```

### PGP signing
To sign `InRelease` files, you need a PGP public and private keypair. You can generate and use one with [GnuPG](https://gnupg.org).

1. Create a keypair
    ```sh
    gpg --full-generate-key
    ```
1. Get the long alpha-numeric `$thumbprint` of the newly-generated key
    ```sh
    gpg --list-secret-keys
    ```
1. Export the public key to distribute to users to install on their computers and verify your repository.
    ```sh
    gpg --export $thumbprint > myrepo.gpg
    ```
1. If you use GnuPG to sign your `InRelease` files (`gpg --sign`), you don't have to export your private key.<br>
If you need to use an external tool like [BouncyCastle](https://www.bouncycastle.org/documentation/documentation-c/), you can export the private key to a file for use in the external tool.<br>
⚠ Do not share this file with ❝threat actors❞ or else they could impersonate you and create malicious packages.
    ```sh
    gpg --export-secret-keys --armor $thumbprint > myrepo.priv.asc
    ```

To back up and restore your GPG keys, see [How to Backup and Restore Your GPG Key (Risan Bagja)](https://risanb.com/code/backup-restore-gpg-key/) or [Backup and Restore a GPG Key (Jordan Williams)](https://www.jwillikers.com/backup-and-restore-a-gpg-key).

## Installation
### Repository
To add this repository to a Debian installation so that you can install packages from it, create a new text file `/etc/apt/sources.list.d/myrepo.list` with the following format.
```text
deb $repoBaseUrl $distribution $component
```
For example,
```text
deb http://domain.com/path/to/repo bookworm main
```
`/path/to/repo` should be the parent directory of `dists`. This tells `apt` where to download the [`InRelease`](#inrelease) file for your Debian version (it will automatically construct the full URL with `/dists/`).

### PGP public key
To add the [public PGP key](#pgp-signing) that signs this repository, download the binary DER-encoded public key file to `/etc/apt/trusted.gpg.d/myrepo.gpg`.

If you use a PEM-encoded ASCII-armored public key, some versions of APT will throw an error, so make sure the key is exported in DER format (without the `--armor` argument).

### Install packages
Now you can install a package using its name.
```sh
sudo apt update
sudo apt install dotnet-runtime-8.0
```

## Complete repository structure example
[`https://raspbian.aldaviva.com/`](https://raspbian.aldaviva.com/)
```text
│ 📄 aldaviva.gpg.key
│ 📄 readme
├─📁 dists
│  ├─📁 bookworm
│  │  │ 📄 InRelease
│  │  │ 📄 Release
│  │  │ 📄 Release.gpg
│  │  └─📁 main
│  │     ├─📁 binary-arm64
│  │     │    📄 Packages
│  │     │    📄 Packages.gz
│  │     └─📁 binary-armhf
│  │          📄 Packages
│  │          📄 Packages.gz
│  ├─📁 bullseye
│  │  │ 📄 InRelease
│  │  │ 📄 Release
│  │  │ 📄 Release.gpg
│  │  └─📁 main
│  │     ├─📁 binary-arm64
│  │     │    📄 Packages
│  │     │    📄 Packages.gz
│  │     └─📁 binary-armhf
│  │          📄 Packages
│  │          📄 Packages.gz
│  └─📁 buster
│     │ 📄 InRelease
│     │ 📄 Release
│     │ 📄 Release.gpg
│     └─📁 main
│        ├─📁 binary-arm64
│        │    📄 Packages
│        │    📄 Packages.gz
│        └─📁 binary-armhf
│             📄 Packages
│             📄 Packages.gz
└─📁 packages
     📄 aspnetcore-runtime-6.0.33-0-arm64.deb
     📄 aspnetcore-runtime-6.0.33-0-armhf.deb
     📄 aspnetcore-runtime-7.0.20-0-arm64.deb
     📄 aspnetcore-runtime-7.0.20-0-armhf.deb
     📄 aspnetcore-runtime-8.0-0-latest-lts.deb
     📄 aspnetcore-runtime-8.0-0-latest.deb
     📄 aspnetcore-runtime-8.0.8-0-arm64.deb
     📄 aspnetcore-runtime-8.0.8-0-armhf.deb
     📄 dotnet-cli-6.0.33-0-arm64.deb
     📄 dotnet-cli-6.0.33-0-armhf.deb
     📄 dotnet-cli-7.0.20-0-arm64.deb
     📄 dotnet-cli-7.0.20-0-armhf.deb
     📄 dotnet-cli-8.0.8-0-arm64.deb
     📄 dotnet-cli-8.0.8-0-armhf.deb
     📄 dotnet-runtime-6.0.33-0-arm64.deb
     📄 dotnet-runtime-6.0.33-0-armhf.deb
     📄 dotnet-runtime-7.0.20-0-arm64.deb
     📄 dotnet-runtime-7.0.20-0-armhf.deb
     📄 dotnet-runtime-8.0-0-latest-lts.deb
     📄 dotnet-runtime-8.0-0-latest.deb
     📄 dotnet-runtime-8.0.8-0-arm64.deb
     📄 dotnet-runtime-8.0.8-0-armhf.deb
     📄 dotnet-sdk-6.0.425-0-arm64.deb
     📄 dotnet-sdk-6.0.425-0-armhf.deb
     📄 dotnet-sdk-7.0.410-0-arm64.deb
     📄 dotnet-sdk-7.0.410-0-armhf.deb
     📄 dotnet-sdk-8.0-0-latest-lts.deb
     📄 dotnet-sdk-8.0-0-latest.deb
     📄 dotnet-sdk-8.0.401-0-arm64.deb
     📄 dotnet-sdk-8.0.401-0-armhf.deb
```

## References
- [Debian Repository Format](https://wiki.debian.org/DebianRepository/Format)
- [Binary packages](https://www.debian.org/doc/debian-policy/ch-binary.html)
- [Control files and their fields](https://www.debian.org/doc/debian-policy/ch-controlfields.html)
- [Declaring relationships between packages](https://www.debian.org/doc/debian-policy/ch-relationships.html)