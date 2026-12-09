### Known issues
{% if page.upstreamed %}
We strongly recommend using the latest upstream version of the driver as plenty of fixes are done to the drivers by the Linux kernel community and there is no database for all known issues. Issues spotted by us during development (like adding support for new hardware or improving feature coverage) may have been reported to the [issue tracker]({{ page.issuelink }}).
{%- else %}
{%- if page.expectupstreamed %}
We strongly recommend migrating to the upstream version when/if the submitted driver gets merged. Plenty of fixes are done to the drivers by the Linux kernel community and there is no database for all known issues.
{%- endif %}
Issues spotted by us during development (like adding support for new hardware or improving feature coverage) may have been reported to the [issue tracker]({{ page.issuelink }}).
{%- endif %}
