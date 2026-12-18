# ThinBasic SDK module  

C-language ThinBasic module that loads **nanomsg.dll** at runtime and exposes a small
set of Nanomsg keywords. This complements the native `#INCLUDE` API in `ThinBasicNanoMsg\Core\`.

![C](https://img.shields.io/badge/language-c-blue.svg)
![Status](https://img.shields.io/badge/Status-Experimental-orange)

Builds `thinBasic_NanoMsg.dll` for `USES "NanoMsg"`.

- **Pelles C (x86):** `build_pelles.bat`
- **MinGW i686 (CI):** `build_mingw_ci.bat`

Output: `bin\thinBasic_NanoMsg.dll` — copy to `C:\thinBasic\Lib\`.  
Runtime loads `nanomsg.dll` from the directory passed to `NnLibraryInit` (package `Library\x86`, not `thinBasic\Lib`).

Examples (`examples\`, copy `bin\thinBasic_NanoMsg.dll` to `C:\thinBasic\Lib\`):

| Script | Purpose |
|--------|---------|
| `SdkInitPath.inc` | Shared `SdkNanoMsgInit` / `SdkNanoMsgShutdown` |
| `NanoMsgSdkSmoke.tbasic` | Load DLL + open socket |
| `NanoMsgSdkPairInproc.tbasic` | PAIR inproc ping-pong (single process) |
| `NanoMsgSdkReqRepServer.tbasic` | REP on `tcp://0.0.0.0:1700` |
| `NanoMsgSdkReqRepClient.tbasic` | REQ to `tcp://127.0.0.1:1700` (run server first) |
| `NanoMsgSdkPubServer.tbasic` | PUB on `tcp://0.0.0.0:1700` |
| `NanoMsgSdkSubClient.tbasic` | SUB + `NnSetsockoptStr` subscribe (run PubServer first) |
| `NanoMsgSdkPushServer.tbasic` | PUSH on `tcp://0.0.0.0:1701` |
| `NanoMsgSdkPullClient.tbasic` | PULL from `tcp://127.0.0.1:1701` (run PushServer first) |

Run with `C:\thinBasic\thinBasicc.exe` and path to the `.tbasic` file.

See repository root [README.md](../../../README.md) for native vs SDK comparison.

## License

Copyright (c) 2019-2026 Ji-Feng Tsai.  
ThinBasic Copyright (c) Eros Olmi [ThinBASIC Interpreter](https://github.com/ThinBASIC).  
Code released under the MIT license.  

## Donation

If this application help you reduce time to coding, you can give me a cup of coffee :)

[![paypal](https://www.paypalobjects.com/en_US/TW/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=3RNMD6Q3B495N&source=url)

[Paypal Me](https://paypal.me/jiowcl?locale.x=zh_TW)
