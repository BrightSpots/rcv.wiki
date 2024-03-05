## Steps to generate golden hash on Windows
On Windows, use the `hash.bat` at the end of this page to generate the Golden Hash.

All the commands below assume you are not on an airgapped machine. If you are, replace `./gradlew.bat` with `gradle.bat` in all commands provided.

### Grab a fresh copy of the source
Download a fresh copy of the repo from github.

If it's a release, download the Source Code zip from the release

If it's a tag or branch, select the tab or branch, then hit the green "Code" button, then hit "Download ZIP":

![image](https://github.com/BrightSpots/rcv/assets/537316/dc98b325-3f2a-4b5b-95c3-bccab5116751)

Do not use `git clone` or any other `git` tooling unless you are confident that your `git` preserves the Unix line endings, and does not have `core.autocrlf` set to `true`.

Extract the source code to any location on your filesystem.

### Clear all cache.

Delete any `./build` directory in the source folder (if you failed to follow the steps above), `~/.m2`, and `~/.gradle`.

### Double-check versions

In the extracted `rcv` source directory, run `./gradlew.bat --version` and ensure the correct java and gradle version

**RCTab versions before 2.0** Java is `17.0.2+8` and gradle is `7.5.1`.
**RCTab versions 2.0 and after** Java is `20.0.1+9` and gradle is `8.1.1`.

### Create the zip package

In the extracted `rcv` source directory, run `./gradlew.bat jlinkZip`, then extract `build/rcv.zip` to any directory on your filesystem.

### Create hash.bat

Copy `hash.bat` from below and create a file alongside the directory you just extracted. `hash.bat` and the just-created `rcv` directory should be neighbors on your filesystem.

### Run hash.bat

On `cmd` or `powershell`, `cd` alongside `hash.bat` and run `./hash.bat`. It should take around 45 minutes.

## hash.bat

Create hash.bat with the following contents:

```
:: hash.bat
@echo off

:: NOTE: This script must be placed one level up from the rcv directory

echo Initiating batch hash procedure…
echo %date% %time%

setlocal EnableExtensions EnableDelayedExpansion

set "HASHFILE=all_hashes.txt"
set "TEMPHASHFILE=all_hashes_temp.txt"
set "EXTRACTIONDIR=.\rcv\modules_extracted"
set "MODULESFILE=.\rcv\lib\modules"

if exist %HASHFILE% (
	echo Deleting existing hash file, %HASHFILE% ...
    del %HASHFILE%
)

if exist %EXTRACTIONDIR% (
	echo Deleting existing extracted modules directory, %EXTRACTIONDIR% ...
    rmdir /s /q %EXTRACTIONDIR%
)

echo Extracting contents of modules file...
mkdir %EXTRACTIONDIR%
cd %EXTRACTIONDIR%
jimage extract ..\..\%MODULESFILE%

echo Temporarily relocating modules file...
cd ..\..
copy %MODULESFILE% .
del %MODULESFILE%

:: Calculate the hash for every file here and in all subdirectories, appending to the file (format "(filename) = (hash)")
echo Calculating hashes...
for /r .\rcv %%f in (*) do (
    <NUL set /p ="%%f = " >> %HASHFILE%
    C:\Windows\System32\certutil.exe -hashfile "%%f" SHA512 | findstr /v ":" >> %HASHFILE%
)

echo Restoring modules file...
move .\modules %MODULESFILE%

:: Replace the absolute paths to each file with relative paths (e.g. C:\temp\rcv => .\rcv)

echo Replacing absolute paths with relative paths in hash file...
set "SEARCHTEXT=%cd%"
set "REPLACETEXT=."
for /f "delims=" %%A in ('type "%HASHFILE%"') do (
    set "string=%%A"
    set "modified=!string:%SEARCHTEXT%=%REPLACETEXT%!"
    echo !modified!>>"%TEMPHASHFILE%"
)
del "%HASHFILE%"
rename "%TEMPHASHFILE%" "%HASHFILE%"

echo Sorting the hash file...
sort "%HASHFILE%" > "%TEMPHASHFILE%"
del "%HASHFILE%"
rename "%TEMPHASHFILE%" "%HASHFILE%"

echo Calculating the hash of the entire sorted hash file...
C:\Windows\System32\certutil.exe -hashfile %HASHFILE% SHA512

endlocal
```