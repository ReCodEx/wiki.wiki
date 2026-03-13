# THIS SECTION IS BEING REWRITTEN

Below is the old version, we are currently migrating the instructions.

---

Some runtimes require access to `/etc` directory since their compilers or
interprets have their configuration there (e.g., freepascal or PHP). It could be
a security risk to map entire `/etc` into sandbox (although, some environments
are having `/etc` mapped anyways, but only for the compilation step). Furthermore,
it might be helpful to have separate configuration files for the system and for
the sandbox. One possible solution is to prepare separated config directory
(e.g., `/usr/etc`) and place configs for the sandbox there (and add it to
`bound-directories` list).

Runtimes `bash` and `data-linux` should work out of the box. Other runtimes will
require additional installations and configurations:

#### C and C++

Simply install the GCC compiler.
```
dnf -y install gcc gcc-c++
```
Or (in case you need latest version), compile GCC from sources. Since we usually use the latter approach (as we want to have the latest version),
we have created unified path, where the GCC bins and libs should be located. After installing, create a symlink `	/usr/local/recodex-gcc` referring to the GCC directory. The compiler is invoked as `/usr/local/recodex-gcc/bin/gcc` (or `.../g++`). Also do not forget to add `/usr/local/recodex-gcc/lib64` into `LD_LIBRARY_PATH` in worker configuration.

If you wish to use packaged GCC, you need to alter configuration (`compiler-exec-path`) of GCC and G++ compilation pipelines.

#### C# and .NET Core

**We have recently migrated the configuration from Mono to .NET Core. This
configuration applies to `cs-dotnet-core` environment, `mono` is considered
deprecated.**

Install .NET core SDK:
```
# dnf -y install dotnet-sdk-6.0
```

Locate yout main `dotnet` directory (on Centos-like systems, it should be in `/usr/lib64/dotnet`).
Create a symlink `/opt/dotnet` that points to the main directory. This way we ensure the same
directory for different linux distributions.

Add `-src: "/opt/dotnet"` to `bound-directories` config section of the worker.

We also need to ensure the same paths for all .NET versions (actually, we are concerned only by builds, current pipeline requires .NET 6.0).
Create the following symlinks (preferably relative):
```
/opt/dotnet/sdk/latest -> /opt/dotnet/sdk/6.0.101
/opt/dotnet/shared/Microsoft.NETCore.App/latest -> /opt/dotnet/shared/Microsoft.NETCore.App/6.0.1
```
(the versions might change slightly in the last number).


#### Free Pascal

First you need to install Free Pascal compiler: 
```
# dnf -y install fpc
```

Copy `/etc/fpc.cfg` to `/usr/etc/fpc.cfg` (or your sandbox-only etc directory).
Set `PPC_CONFIG_PATH` environmental variable (`environ-variable` list) to
`/usr/etc` and make sure `/usr/etc` is mapped to sandbox as read-only (as
explained at the beginning of runtime environments section).

#### Go

Simply install the Go language package.
```
# dnf -y install golang
```


#### Groovy

This environment requires Java runtime to be installed as well (please do before
venturing forth).

Download latest stable binary of Apache Groovy from `https://groovy.apache.org/download.html`
(e.g., `https://dl.bintray.com/groovy/maven/apache-groovy-binary-3.0.5.zip`)
And unzip the content into `/opt/groovy`.

Add environmental variable in worker configuration (`environ-variable` list)
`GROOVY_HOME` with value `/opt/groovy` and enable access to this directory by
adding it into `bound-directories`.

Create a symlink `/opt/groovy/groovy.jar` referring to
`/opt/groovy/libs/groovy-3.0.5.jar` (where `3.0.5` is the actual version of
downloaded Groovy). 

Create the following symlinks in `/usr/bin`, each referring to the binary of the
same name in `/opt/groovy/bin`: `groovy`, `groovyc`, `groovyConsole`,
`groovydoc`, `groovysh`.


#### Haskell

Simply install the Haskell compiler.
```
# dnf -y install ghc
```


#### Java

Install latest OpenJDK including java compiler (packages are available in EPEL):
```
# dnf -y install java-latest-openjdk java-latest-openjdk-devel
```

Download the runner source file
```
https://raw.githubusercontent.com/ReCodEx/utils/master/runners/java/javarun.java
```

Compile the source file into `class` file (`javac ./javarun.java`).
Open your running ReCodEx instance in web browser and log in as administrator.
Open `Pipeline` page and do the following with both Java execution pipelines
(*Java execution & evaluation [outfile]* and *Java execution & evaluation [stdout]*):
Click on `Edit` button on the right, scroll down to *Supplementary files* box
and upload the compiled `javarun.class`.


#### Java Maven (for larger projects)

This environment requires OpenJDK to be installed (see Java environment), but
you do not have to have Java environment itself enabled in ReCodEx.

Install Apache Maven manually by extracting `tar.gz` binaries into `/opt/maven`.
Most manuals will have you install Maven into something like `/opt/apache-maven-3.8.4`,
but the version in the path would make it difficult for upgrades (and the pipelines
are already configured for `/opt/maven`).

Maven requires cache for dependencies pre-built, since the sandbox is not allowed
to modify it and it would be tedious to reload everything with every project.
Checkout/download [utility for building `.m2` cache](https://github.com/ReCodEx/utils/tree/master/maven-m2-builder).
There is a reference project (hello world), which is built and executed by the
`build.sh` script. It populates `.m2` directory and then moves it to `/opt/maven-repo`
(`sudo` is used for moving, so the current user must be a sudoer). The `pom.xml` of the reference
project contains some dependencies we find useful, feel free to add your own
(note that you need to edit the `pom.xml.template`).

Finally, add the following variables to `environ-variable` list in the worker configuration:
```
MAVEN_HOME: /opt/maven
M2_HOME: /opt/maven-repo
```


#### Kotlin

This environment requires OpenJDK to be installed (see Java environment), but
you do not have to have Java environment itself enabled in ReCodEx.

Download latest Kotlin compiler release from [GitHub](https://github.com/JetBrains/kotlin)
and unzip it to `/opt/kotlin`.

Create a symlink `/usr/bin/kotlinc` referring to `/opt/kotlin/bin/kotlinc` and
make sure `kotlinc` have executable flag set.

Make the `/opt/kotlin` directory accessible by the sandbox (add it to
`bound-directories` list).


#### Node.js (JavaScript)

Install Node.js (if you are running the worker on the same machine as frontend,
you have already done this).

```
# dnf -y install curl
# curl -sL https://rpm.nodesource.com/setup_18.x | bash -
# dnf -y install nodejs
```

You may check the right version is installed by typing `node -v`, which should
report version of Node.js (starting with 18).


#### PHP

Install PHP (if you are running the worker on the same machine as frontend,
you have already done this).

```
# dnf install dnf-utils http://rpms.remirepo.net/enterprise/remi-release-8.rpm
# dnf module enable php:remi-8.2
# dnf install php-cli
```

Copy `php.ini` to `/usr/etc` and update it (**especially make sure that all needed
modules are loaded explicitly**). Also make sure the `/usr/etc` is mapped to
sandbox as suggested at the beginning of this section.

Optionally, you might want to consider installing User Operations for Zend
(`uopz`) PECL package for PHP. This package could help you creating hooks or
mock existing functions, which is helpful when testing PHP assignments. If you
enable this module, it is important to re-allow the source code control over the
exit opcode by adding
```
uopz.exit = 1
```
Into `/usr/etc/php.ini`.

**If you share PHP installation between core API and worker, make sure the `uopz`
extension is either disabled or allows the exit code override for the API module!!!**


#### Prolog

Unfortunately, SWI Prolog has to be compiled manually. Do not forget to have EPEL and PowerTools/CRB repositories enabled.

Install dependencies:
```
# dnf install \
  cmake \
  ninja-build \
  libunwind \
  gperftools-devel \
  freetype-devel \
  gmp-devel \
  java-1.8.0-openjdk-devel \
  jpackage-utils \
  libICE-devel \
  libjpeg-turbo-devel \
  libSM-devel \
  libX11-devel \
  libXaw-devel \
  libXext-devel \
  libXft-devel \
  libXinerama-devel \
  libXmu-devel \
  libXpm-devel \
  libXrender-devel \
  libXt-devel \
  ncurses-devel \
  openssl-devel \
  pkgconfig \
  readline-devel \
  libedit-devel \
  unixODBC-devel \
  zlib-devel \
  uuid-devel \
  libarchive-devel \
  libyaml-devel
```

Download SWI-Prolog and compile it (it is recommended to do this in dedicated directory as regular user):
```
$ wget http://www.swi-prolog.org/download/stable/src/swipl-9.0.4.tar.gz
$ tar xvf ./swipl-9.0.4.tar.gz
$ cd ./swipl-9.0.4
$ mkdir build
$ cd ./build
$ cmake3 ..
$ make
$ sudo make install
```

For technical reasons, the ReCodEx requires that the `swipl` is present in
`/usr/bin`. The simplest way is to create symlink `/usr/bin/swipl` that refers
to `/usr/local/lib/swipl/bin/x86_64-linux/swipl`.

Download `recodex-init.pl`, `recodex-swipl-wrapper.sh`, and `recodex-wrapper.pl`
from
```
https://github.com/ReCodEx/utils/tree/master/runners/prolog-compilation
```
Open your running ReCodEx instance in web browser and log in as administrator.
Open `Pipeline` page, find the *Prolog Compilation* pipeline, and click on
the `Edit` button on the right. Scroll down to *Supplementary files* box
and upload all three downloaded files here.

#### Python

Python is executed in a wrapper script that handles exceptions and translates
them in exit codes (which is necessary for error reporting). Download
```
https://raw.githubusercontent.com/ReCodEx/utils/master/runners/py/runner.py
```
Open your running ReCodEx instance in web browser and log in as administrator.
Open `Pipeline` page and do the following with both Python pipelines
(*Python execution & evaluation [outfile]* and *Python execution & evaluation [stdout]*):
Click on `Edit` button on the right, scroll down to *Supplementary files* box
and upload the `runner.py` file.

Then we need to install and configure workers:
```
# dnf install python3.11
# python3.11 -m venv /var/recodex-worker-python-venv
```

Add the following variables to `environ-variable` list:
```
PYTHONHASHSEED: 0
PYTHONIOENCODING: utf-8
VIRTUAL_ENV: /var/recodex-worker-python-venv
```
and update the `PATH` variable by prepending `/var/recodex-worker-python-venv/bin:`.

Finally, register directory mapping in `bound-directories` list:
```
- src: "/var/recodex-worker-python-venv"
```

#### Rust

Simply install the Rust compiler:
```
# dnf -y install rust
```

#### Scala

Simply install Scala runtime and compiler:
```
# dnf -y install scala
```

Please note, that Scala requires Java runtime to work. In CentOS 8, Scala
currently installs Java-8 as a dependency, but Java runtime requires at least
Java 11 to work properly. However, if you install both Java's, you can easily
configure the system to use latest java as default:
```
# alternatives --config java
```

#### SYCL

We used Intel DPC++ compiler (with Intel OpenCL backend) in a CPU-only
configuration: https://www.intel.com/content/www/us/en/docs/oneapi/installation-guide-linux/2024-1/yum-dnf-zypper.html#GUID-9209A521-A17E-4253-B6AD-73666AB9E90C

After installing oneAPI (`dnf install intel-basekit`), which should be enough,
one needs to properly adjust configuration of workers. Namely, the intel and
config directories must be made available in the `bound-directories`:
```yaml
  - src: "/etc/OpenCL"
    mode: "r"
  - src: "/opt/intel"
```

And the `environ-variable`-s for path and libs path needs to be augmented:
```yaml
  LD_LIBRARY_PATH: /opt/intel/oneapi/compiler/latest/opt/oclfpga/host/linux64/lib:/opt/intel/oneapi/compiler/latest/opt/compiler/lib:/opt/intel/oneapi/compiler/latest/lib:/opt/intel/oneapi/tbb/latest/lib/intel64/gcc4.8:<whatever-was-in-ld-libraray-path-before>
  PATH: /opt/intel/oneapi/compiler/latest/bin/compiler:/opt/intel/oneapi/compiler/latest/bin:<whatever-was-in-path-before>
```
