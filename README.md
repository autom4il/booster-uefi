# booster-uefi

Status: tested on Void Linux x86_64, on a laptop with an encrypted disk (LUKS2)
and in a UEFI virtual machine. There is no package yet.

Kernel hooks for Void Linux that build a Unified Kernel Image (UKI) with Booster and ukify each time a kernel is installed.

These hook scripts will help automate and generate a single UKI file to sign in case you would like to enable Secure Boot.
(These scripts don't sign anything)

## Files

- `kernel-uefi-hook-postinst`: builds the UKI when a kernel is installed
- `kernel-uefi-hook-postrm`: deletes it when the kernel is removed
- `booster-uefi-hook.confd`: settings, `KERNEL_CMDLINE` is required

## Credits

Based on the `dracut-uefi` hooks from:
- [void-packages](https://github.com/void-linux/void-packages). Thank you !

Tool they use:

- [booster](https://github.com/anatol/booster) to build the initramfs. Thank you !
- [ukify](https://github.com/systemd/systemd/tree/main/src/ukify) to build the UKI. Thank you !

## License

BSD 2-Clause. See [LICENSE](LICENSE).
