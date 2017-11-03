**Logfile location yum:**

In /var/log/yum.log you will find list of recent packages installed.

**To find what dependencies a specific package has run this command:**

    yum deplist python-sssdconfig
    package: python-sssdconfig.noarch 1.13.0-40.el7_2.1
      dependency: python(abi) = 2.7
      provider: python.x86_64 2.7.5-34.el7

Or you can use rpm command:

rpm -q --requires python-sssdconfig
python(abi) = 2.7
rpmlib(CompressedFileNames) <= 3.0.4-1
rpmlib(FileDigests) <= 4.6.0-1
rpmlib(PartialHardlinkSets) <= 4.0.4-1
rpmlib(PayloadFilesHavePrefix) <= 4.0-1
rpmlib(PayloadIsXz) <= 5.2-1

If you want to know what dependencies are fulfilled by a package use this command:

rpm -q --provides python
Distutils
python = 2.7.5-34.el7
python(abi) = 2.7
python(abi) = 2.7
python(x86-64) = 2.7.5-34.el7
python-abi = 2.7
python-argparse = 2.7.5-34.el7
python-ctypes = 1.0.1
python-hashlib = 20081120
python-sqlite = 2.3.2
python-uuid = 1.31
python2 = 2.7.5

**Another great feature is the ability to downgrade an installed package:**
yum downgrade package (the prevoious release) (or specify version)

Is possible to do with rpm also:

rpm -Uvj --oldpackage package
rpm -Uvh --force package earlier

 
**To lock a specific package to a specific version install version lock package:**

yum install yum-plugin-versionlock
yum versionlock list
yum versionlock add package(s)
yum versionlock delete package(s)
yum versionlock clear

You can now run yum update -y without this package beeing updated.

Identify and recover changed files from installed packages

rpm -V package

S(ize)M(ode)5(contents)...T(imestamp).. c(Config)

rpm -Va (all installed files with changed contents)

yum install yum-plugin-verify
yum verify package
yum verify-rpm package

rpm --setperms package (rights)
rpm --setugids package (ownership group)
yum reinstall package

S(ize)M(ode)5(contents)...T(imestamp).. c(Config)
