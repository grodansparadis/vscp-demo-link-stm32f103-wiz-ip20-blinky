# Changes in vscp-demo-stm32f103-wiz-ip20-blink

Every change that goes into a release is listed here, newest release first.
Add each change under **Unreleased** when it is made. When a release is
tagged, rename **Unreleased** to the version and date, and start a new
**Unreleased** section above it.

## Unreleased

- Docs: link to the documentation at the top of the README
- README: the duplicated title and intro of the old vscp-demo-link-stm32f103-wiz-ip20-blinky README are removed, and the README describes the STM32F103C8T6 the firmware is built for (64 KB flash, 62 KB firmware + 2 KB storage at 0x0800F800, 20 KB RAM) instead of the C6T6
- The vscp-firmware library is fetched with CMake FetchContent (vscp-firmware 8bc7c264) instead of the firmware/third-party/vscp-firmware submodule, from its new `src` folder (`common` was renamed); `VSCP_LINK_MSG_GOODBY` is now `VSCP_LINK_MSG_GOODBYE`
- Added initial MDF (83fac2b)
- Added persistent storage (c27e12c)
- Added third-part folder for VSCP firmware repo. files (f530918)
- Initial MDF (4ab92a9)
- Initial MDF (b671ef1)
- Initial connect/disconnect/command consume (6469985)
- Added initial state machine (5ab559a)
- Changed license to MIT (976bd56)
- Added reference schematics (d3e0e59)
- Initial commit (1978c55)

No release has been tagged yet.
