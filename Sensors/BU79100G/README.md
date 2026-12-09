---
permalink: /Sensors/BU79100G/
markdownhint: If you're reading the raw-text, you can find the included stuff from the _includes folder. Or, you can head to the pages in https://rohmsemiconductor.github.io/Linux-Kernel-Sensor-Drivers/
sensorname: BU79100G
iiodevname: bd79100
compatible: rohm,bu79100g
devicetype: adc
spifreq: 20000000
dtsupply: [vcc]
patchlink: https://lore.kernel.org/all/aDk2qNE9LTVnfAFM@mva-rohm/
upstreamlink: https://web.git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/drivers/iio/adc/ad7476.c
datasheet: https://fscdn.rohm.com/en/products/databook/datasheet/ic/data_converter/dac/bu79100g-la-e.pdf
productpage: https://www.rohm.com/products/data-converter/a-d-converters/12bit-a-d/bu79100g-la-product#productDetail
upstreamed: v6.17-rc1
issuelink: https://github.com/RohmSemiconductor/Linux-Kernel-Sensor-Drivers/issues?q=is%3Aissue+repo%3ALinux-Kernel-Sensor-Drivers+BU79100G+in%3Atitle
---

# ROHM BU79100G Analog to Digital Converter (ADC)

The ROHM BU79100G ADC is a single-channel, 12-bit ADC which can be read over SPI.

{% include resources.md %}

## Linux Driver:

### Source Code:

The ROHM BU79100G can be operated using the upstream ad7476 driver. Support for BU79100G like devices should be found from the Linux v5.1-rc1 onwards, but the compatible string for the BU79100G is added to the Linux {{ page.upstreamed }} 

NOTE: Ideally the device-tree should use ti,ads7866 as a fallback compatible for the BU79100G, because some of the device drivers may use ti,ads7866 code-branch to avoid code duplication. Due to historical reasons the above ID patch is still needed on Linux. Please, see the device-tree example below for the details.

The driver supports reading the ADC channels via the Linux IIO subsystem.

{% include subsys_iio.md %}

{% include quickstart_adc.md %}

### Devicetree example:

```
    spi {
        adc: adc@0 {
            compatible = "rohm,bd79100g", "ti,ads7866";
            reg = <0>;
            vcc-supply = <&dummyreg>; 
            spi-max-frequency = <20000000>;
        };
    };
```

Please note the compatible:
```
compatible = "rohm,bd79100g", "ti,ads7866";
```
Using the ti,ads7866 as a fallback ensures that the sensor is working even when driver is optimized to avoid code duplication. (Device-tree validation was failing until [this patch](https://lore.kernel.org/all/4907a096eee1f54afae834213cf721b551382d4e.1747203712.git.mazziesaccount@gmail.com/) was merged).

{% include upstream_support.md %}

{% include known_issues.md %}
