---
permalink: /Sensors/BD79713/
markdownhint: If you're reading the raw-text, you can find the included stuff from the _includes folder. Or, you can head to the pages in https://rohmsemiconductor.github.io/Linux-Kernel-Sensor-Drivers/
sensorname: BD79713
bd7970xnumch: 6
bd797dacbits: 10
compatible: rohm,bd79713
devicetype: dac
spifreq: 30000000
dtsupply: [vcc, vfs]
datasheet: https://fscdn.rohm.com/en/products/databook/datasheet/ic/data_converter/dac/bd7971xfv-lb-e.pdf
productpage: https://www.rohm.com/products/data-converter/d-a-converters/10bit-d-a/bd79713fv-lb-product
upstreamlink: https://web.git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/drivers/iio/dac/rohm-bd79703.c
patchlink: https://lore.kernel.org/all/cover.1796049052.git.mazziesaccount@gmail.com/
expectupstreamed: v7.6
issuelink: https://github.com/RohmSemiconductor/Linux-Kernel-Sensor-Drivers/issues?q=is%3Aissue+repo%3ALinux-Kernel-Sensor-Drivers+BD79703+in%3Atitle
---

{% include bd7970x.md %}

## Linux Driver:

{% include source_upstream_status_new.md %}
The driver supports setting the output for each of the channels individually.

{% include subsys_iio.md %}

{% include simple_spi_dt_example.md %}

{% include upstream_support.md %}

{% include known_issues.md %}
