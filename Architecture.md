# Architecture

The guest finishes frames independently of host VBlank. A completed descriptor and the backing tile banks have different lifetimes. Follow the guest-to-host handoff in the [renderer architecture](https://github.com/GimoXagros/NitroSwan/blob/9a7c3f84644c3c606b20039a2ac919c3a1388253/Docs/Architecture.md).
