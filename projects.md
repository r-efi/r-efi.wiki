`r-efi` consists of multiple projects. This pages provides a summary of all projects and serves as an overview of what features are available. Please consult the documentation of each project for more details, tutorials, references, and examples how to use them.

### Projects

* [**r-efi**](https://github.com/r-efi/r-efi): The `r-efi` project provides the protocol constants and definitions of the UEFI Reference Specification as native rust code. This is as close to the official specification as possible, without any convenience helpers or wrappers.
* [**r-efi-alloc**](https://github.com/r-efi/r-efi-alloc): The `r-efi-alloc` crate provides rust memory allocators that integrate with the UEFI firmware. This allows using the official rust `alloc` crate (e.g., hashmaps, btrees, and other collections) on UEFI systems.
* [**r-efi-string**](https://github.com/r-efi/r-efi-string): The `r-efi-string` crate provides string types that represent the strings native to UEFI systems. Furthermore, it provides converters to the standard rust types.