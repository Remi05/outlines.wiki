## Signing the app

1. Find your Windows SDK install location (typically C:\Program Files (x86)\Windows Kits\10\bin\<version>\x64\) and add it to your PATH environment variable.
2. Launch a command prompt as admin.
3. Run `makecert -r -pe -n "CN=Test Certificate - For Internal Use Only" -ss PrivateCertStore testcert.cer`
4. Run `certmgr.exe -add testcert.cer -s -r localMachine root`
5. Run `SignTool sign /v /s PrivateCertStore /n "Test Certificate - For Internal Use Only" /t http://timestamp.verisign.com/scripts/timestamp.dll <RedlinesApp.exe file path>`

## Installing the app in a secure location

1. Create a folder called `redlines` in `C:\Program Files (x86)\`.
2. Once signed, copy `RedlinesApp.exe`, `Redlines.dll`, and `Redlines.exe.config` to `C:\Program Files (x86)\redlines\`.