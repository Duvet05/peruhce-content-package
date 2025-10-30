# PeruHCE Content Package

This is the content package for the PeruHCE OpenMRS distribution.

## Overview

This package contains all the configuration data needed to set up the PeruHCE OpenMRS instance, including:

- Concepts
- Forms
- Locations
- Metadata mappings
- And more

## Building

To build this package:

```bash
mvn clean package
```

This will create a ZIP file in the `target` directory containing the configuration.

## Installation

The content package is automatically included in the main distro build via Maven dependency.

## Development

To modify the content:

1. Edit files in `src/main/resources/configuration/`
2. Run `mvn clean package` to test
3. Commit changes

## License

[Add license information]