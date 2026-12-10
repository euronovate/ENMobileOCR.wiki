# Doctor Tool

`tools/enmobile-doctor.sh`, in both zips, checks your development machine, the Euronovate account and your project,
without changing anything, and tells you what to fix. Run it before you start and whenever something does not work.

It runs on macOS (Android and iOS) and Linux (Android only) and needs `bash` and `curl`; with `python3` and `openssl`
it also reads the license and checks the TLS chains.

| Area | What it checks |
|---|---|
| Tools | Xcode, iOS SDK and simulator; JDK 17, Android SDK with platform 36, connected Android devices |
| Network | Google Maven and Maven Central, where the Android dependencies come from (useful behind a proxy or firewall) |
| Back end | token endpoint and login, OCR service and its document list, Vision service, TLS chain for older Android devices, clock offset |
| License | expiry of the products the SDKs use, damaged or modified `.enlic` file |
| Your project | iOS: the two local packages side by side, linked products, no second copy of their libraries, camera and microphone usage descriptions. Android: dependency, local Maven repository, Hilt, `compileSdk`, `network_security_config` |

## Run it

```bash
cd tools
cp enmobile-doctor.conf.example enmobile-doctor.conf   # fill in your values, keep it out of git
./enmobile-doctor.sh --config enmobile-doctor.conf --ask-password
./enmobile-doctor.sh --help                           # all options
```

The password is never read from the configuration file: type it when asked (`--ask-password`) or pass it in the
`ENM_AUTH_PASSWORD` environment variable.

## Read the output

Every line is `[ OK ]`, `[WARN]`, `[FAIL]` or `[SKIP]`. Fix the `[FAIL]` lines first: each one breaks the build or
the SDK at runtime. The exit code is 1 when at least one check fails, so the script can also run in CI.

## Attach it to a support request

```bash
./enmobile-doctor.sh --config enmobile-doctor.conf --ask-password --report doctor-report.txt
```

The report contains no passwords, tokens or license content. Send it with the SDK log zip
([[Sending Logs to Support|Sending-Logs-to-Support]]).
