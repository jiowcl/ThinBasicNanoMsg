# ThinBasic SDK module  

C-language ThinBasic module that loads **nng.dll** at runtime and exposes a small
set of NNG (nanomsg-next-gen) keywords. This complements the native `#INCLUDE` API in `ThinBasicNNG\Core\`.

![C](https://img.shields.io/badge/language-c-blue.svg)
![Status](https://img.shields.io/badge/Status-Experimental-orange)

Builds `thinBasic_NNG.dll` for `USES "NNG"`.

- **Pelles C (x86):** `build_pelles.bat`
- **MinGW i686 (CI):** `build_mingw_ci.bat`

Output: `bin\thinBasic_NNG.dll` — copy to `C:\thinBasic\Lib\`.  
`NngLibraryInit` loads `nng.dll` from the path you pass (package `Library\x86`) and calls `nng_init`.

Examples (`examples\`, copy `bin\thinBasic_NNG.dll` to `C:\thinBasic\Lib\`):

| Script | Purpose |
|--------|---------|
| `SdkInitPath.inc` | `SdkNngInit` / `SdkNngShutdown` / `SdkNngErrTimedOut` |
| `NngSdkSmoke.tbasic` | Load + `NngRep0Open` |
| `NngSdkReqRepServer.tbasic` / `NngSdkReqRepClient.tbasic` | REQ/REP on port 1700 |
| `NngSdkPubServer.tbasic` / `NngSdkSubClient.tbasic` | PUB/SUB + `NngSubscribe` |
| `NngSdkPairInproc.tbasic` | PAIR1 inproc ping-pong (single process) |

SDK keywords: `NngRecvStr`, `NngPub0Open`, `NngSub0Open`, `NngSubscribe`, `NngPair1Open`, `NngLastErr`, `%NNG_ETIMEDOUT`.

See repository root [README.md](../../../README.md).  

## License

Copyright (c) 2019-2026 Ji-Feng Tsai.  
ThinBasic Copyright (c) Eros Olmi [ThinBASIC Interpreter](https://github.com/ThinBASIC).  
Code released under the MIT license.  

## Donation

If this application help you reduce time to coding, you can give me a cup of coffee :)

[![paypal](https://www.paypalobjects.com/en_US/TW/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=3RNMD6Q3B495N&source=url)

[Paypal Me](https://paypal.me/jiowcl?locale.x=zh_TW)
