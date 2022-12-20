# UEFI Application Development

The scope of the `r-efi` project is rather limited. It provides access to the UEFI specification on the lower most layer, and implements the basic integrations with the Rust language. For application development, there are a lot of other more high-level suites that make UEFI development a pleasure. See each crate documentation for details.

* [**efw**](https://github.com/Richard-W/efw): *Framework for writing UEFI applications*

  The `efw` crate provides high-level rust interfaces that wrap common UEFI operations, while still offering low-level UEFI firmware access for protocols that are not yet implemented.

* [**uefi-rs**](https://github.com/rust-osdev/uefi-rs): *Rust wrapper for UEFI.*

  The `uefi-rs` crate is one of the earliest, if not the first, rust crates providing access to UEFI interfaces, ranging from high-level, ergonomic rust traits, to low-level direct hardware access. It is maintained by the *Rust OSDev* group, who also maintain other integral tools that make Rust integrate better with low-level OS development.

# UEFI Resources

* [**UEFI Spec**](https://www.uefi.org/specifications) ([*latest version*](https://uefi.org/sites/default/files/resources/UEFI_Spec_2_10_Aug29.pdf)): *Unified Extensible Firmware Interface Forum*
* [**UEFI Shell Spec**](https://www.uefi.org/specifications) ([*latest version*](https://uefi.org/sites/default/files/resources/UEFI_Shell_2_2.pdf)): *Unified Extensible Firmware Interface Forum*
* [**UEFI PI Spec**](https://www.uefi.org/specifications) ([*latest version*](https://uefi.org/sites/default/files/resources/PI_Spec_1_7_A_final_May1.pdf)): *Unified Extensible Firmware Interface Forum*

  The UEFI Forum provides free, direct access to the UEFI specifications. No registration is needed and the specification is available in PDF format, allowing limited redistribution.