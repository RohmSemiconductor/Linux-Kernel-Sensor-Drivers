# Linux sensor drivers for ROHM / Kionix&trade; sensors

ROHM has been collaborating with the Linux kernel community and sees
the value of open-source. Hence we want to contribute to community
and attempt to upstream the Linux drivers for our components.

## List of Linux drivers for ROHM sensors

### Upstreamed by ROHM

| Sensor                               | Type                        | Status           |
|--------------------------------------|-----------------------------|------------------|
| [BU79100G](Sensors/BU79100G)         | Analog to Digital Converter | Fully upstream   |
| [BD79100](Sensors/BD79100)           | Analog to Digital Converter | Fully upstream   |
| [BD79101](Sensors/BD79101)           | Analog to Digital Converter | Fully upstream   |
| [BD79102](Sensors/BD79102)           | Analog to Digital Converter | Fully upstream   |
| [BD79103](Sensors/BD79103)           | Analog to Digital Converter | Fully upstream   |
| [BD79104](Sensors/BD79104)           | Analog to Digital Converter | Fully upstream   |
| [BD79105](Sensors/BD79105)           | Analog to Digital Converter | Fully upstream   |
| [BD79111](Sensors/BD79111)           | Analog to Digital Converter | Being upstreamed |
| [BD79112](Sensors/BD79112)           | Analog to Digital Converter | Fully upstream   |
| [BD79124](Sensors/BD79124)           | Analog to Digital Converter | Fully upstream   |
| [BD79700](Sensors/BD79700)           | Digital to Analog Converter | Fully upstream   |
| [BD79701](Sensors/BD79701)           | Digital to Analog Converter | Fully upstream   |
| [BD79702](Sensors/BD79702)           | Digital to Analog Converter | Fully upstream   |
| [BD79703](Sensors/BD79703)           | Digital to Analog Converter | Fully upstream   |
| [BD79710](Sensors/BD79710)           | Digital to Analog Converter | Being upstreamed |
| [BD79711](Sensors/BD79711)           | Digital to Analog Converter | Being upstreamed |
| [BD79712](Sensors/BD79712)           | Digital to Analog Converter | Being upstreamed |
| [BD79713](Sensors/BD79713)           | Digital to Analog Converter | Being upstreamed |
| [BM1390](Sensors/BM1390)             | Pressure sensor             | Fully upstream   |
| [BU27034ANUC](Sensors/BU27034)       | Ambient Light Sensor        | Fully upstream   |
| [KX022ACR-Z](Sensors/KX022A)         | Accelerometer               | Fully upstream   |
| [KX132ACR-LBZ](Sensors/KX132ACR-LBZ) | Accelerometer               | Fully upstream   |
| [KX134ACR-LBZ](Sensors/KX134ACR-LBZ) | Accelerometer               | Fully upstream   |
| [KX134-1211](Sensors/KX134-1211)     | Accelerometer               | Fully upstream   |
| [RPR0521](Sensors/RPR0521)           | Ambient light/proximity     | Fully upstream   |
| [~~BU27034NUC~~](Sensors/BU27034)    | ~~Ambient Light Sensor~~    | Obsolete         |
| [~~BU27008~~](Sensors/BU27008)       | ~~RGBC Sensor~~             | Obsolete         |
| [~~BU27010~~](Sensors/BU27010)       | ~~RGBC/IR+ Sensor~~         | Obsolete         |

### Upstreamed by others
* [BH1710](Sensors/BH17XX) Ambient light sensor
* [BH1715](Sensors/BH17XX) Ambient light sensor
* [BH1721](Sensors/BH17XX) Ambient light sensor
* [BH1750](Sensors/BH17XX) Ambient light sensor
* [BH1745](Sensors/BH1745) RGBC Colour sensor
* [BH1751](Sensors/BH17XX) Ambient light sensor
* [KX132-1211](Sensors/KX132-1211) Accelerometer
* [KXCJK-1013](Sensors/KXCJK-1013) Accelerometer
* [KXSD9](Sensors/KXSD9) Accelerometer
* [BH1730](Sensors/BH1730) Ambient light sensor (Under review)

### Input drivers (not upstream)
Please see the [ROHM/Kionix&trade; input drivers](https://github.com/RohmSemiconductor/Linux-Kernel-Input-Drivers) for:
* BH1749 color sensor
* BH1792GLC optical sensor for heart rate monitor
* KMX62 accelerometer + magnetometer
* KX112 accelerometer
* KX122 accelerometer
* KX126 accelerometer + pedometer

## Upstream driver questions
If you have questions related to the Linux community drivers - please
use the linux community mail-lists and maintainer information. Once the
drivers are upstreamed the code changes are no longer in our hands - and the
best experts for those drivers can be found from the commnity. This does not
mean ROHM is out of the game - we have our personnel in Linux driver reviewers/
maintainers - but we don't "own" these components or frameworks anymore. You
get the best possible contacts via the [MAINTAINERS](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/MAINTAINERS) file and [get_maintainer.pl](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/scripts/get_maintainer.pl) script.

## Upstream driver testing
A few automated tests are being ran for some of the upstreamed ROHM Sensor drivers. The tests are ran for tags created from the:
- Torvald's main Linux repository
- Linux-Next integration testing repository
- Linux stable repository
The test results are upload to the [Sensor branch](https://github.com/RohmSemiconductor/rohm-linux-test-results/tree/Sensor) of the rohm-linux-test-results repository.

## Contents of these repositories

- [ROHM/Kionix&trade; IIO drivers](https://github.com/RohmSemiconductor/Linux-Kernel-sensor-Drivers)
- [ROHM/Kionix&trade; input drivers](https://github.com/RohmSemiconductor/Linux-Kernel-Input-Drivers)

We do also occasionally develop something which does not perfectly fit into
the upstream Linux frameworks or policies. This content may include something
which is too product specific or something which requires functionality not
present in upstream kernels.

Sensor drivers are a special example of this. Many of the device vendors use
"legacy" Linux subsystems for their sensors. Typically this is the Linux input
subsystem. The upstream kernel community has not been accepting new sensor
drivers for input subsystem in a while. In order to serve our customers we have
been actively developing drivers for the input subsystem - with the cost of
maintainig them ourself and having no community support. This means a few of our
sensor drivers are not in the upstream kernel but are hosted in our own
repositories.

So, this is the place to look for ROHM/Kionix&trade; Sensor IC specific Linux drivers/
extensions. Please be aware that these drivers / extensions are provided as
reference implementation only, without warranty, and they may not be actively
developed/maintained.

### Generic upstream effort
ROHM aims giving back to the community. We know it's two-way road, really. We get
from the community a working platform, bug fixes, porting to new versions,
discussions, education and a chance to impact the direction Linux is heading
to. We value all of this and want to give back innovations and improvements
which may be small or big and aren't always directly relaed to our products.
This helps us all.

### Help!
#### Revceived a .patch file? What should I do with this?

A patch file is describing changes. Typoically used to deliver fixes or new code features as a set of changes that should be applied to some known 'base' release of the code. In case of our driver patch this is usually some Linux release which can be found from cover-letter patch (line like base-commit: 5e99f692d4e32e3250ab18d511894ca797407aec at the bottom), or can be said in email/website/whatever you found the patch from. Most usual way of applying the patch in a Linux is to use 'git' tool. Often the work-flow goes like:
1. Clone the upstream Linux kernel repository (or, if you work with git and linux, add the upstream repository as a remote for your work repository).
2. Fetch the sources and check-out the base-commit (or tag).
3. use git am filename.patch to apply the chanes.

After this you can use the usual git functionality to view the changes, merge them to other branches, diff them, review why some lines were changed and by whom etc.

#### I added the source but it does not seem to build?

The Linux kernel supports huge set of features. In order to keep the binary size sane, not all of the features are enabled at the same time. Also, some features can be mutually exclusive. Selecting what to build is done by the config system. You can add/remove features to build using tools like menuconfig to enable/disable features. It is possible your newly added code is not enabled to be compiled. Usually you can easily track if your file is compiled by opening the Makefile in folder where your code file is, and finding the respective config name from this file. Then you can search for the config using '/' in menuconfig tool. Please note that some configs have dependencies which need to also be enabled before the specific feature can be enabled.
