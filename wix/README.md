# Requirements for build environment

1. [Windows Installer XML (WiX) toolset, 6.0.0 or later](https://wixtoolset.org/docs/intro/#nettool)
1. Install ["Windows SDK for Desktop C++ amd64 Apps" feature from Windows SDK](https://learn.microsoft.com/windows/apps/windows-sdk/) for building multi-lingual setups.
1. Digital signature service if the MSI should be signed (optional). If you plan to sign the MSI, you need to install the Windows SDK feature "Windows SDK Signing Tools for Desktops Apps".
1. For reviewing the MSI setup or creating custom MST transforms you can install feature "MSI Tools" from Windows SDK (optional).
1. Visual Studio Build Tools with the "Desktop development with C++" workload when building with runtime adverts (optional).

## How to upgrade to a new OpenJDK version

1. Download latest OpenJDK zip to the SourceDir directory.

1. Extract the content and setup the expected file structure:

```batch
call powershell.exe ./CreateSourceFolder.AdoptOpenJDK.ps1
```

If your file structure/names are different than expected, we now support user-input regexes:

- Note: the wix_version should be set to whichever version of wix is available on the buld machine
- default values shown below. Note: `-jvm` flag also available, used in place of `-jvm_regex` result

```batch
call powershell.exe ./CreateSourceFolder.AdoptOpenJDK.ps1 ^
  -openjdk_filename_regex "^OpenJDK(?<major>\d*)" ^
  -platform_regex "(?<platform>x86-32|x64|aarch64)" ^
  -jvm_regex "(?<jvm>hotspot|openj9|dragonwell)" ^
  -wix_version "6.0.2"
```

3. Export the following environment variables:

  Example:

  ```batch
  SET PRODUCT_MAJOR_VERSION=11
  SET PRODUCT_MINOR_VERSION=0
  SET PRODUCT_MAINTENANCE_VERSION=18
  SET PRODUCT_PATCH_VERSION=0
  SET PRODUCT_BUILD_NUMBER=10
  SET MSI_PRODUCT_VERSION=11.0.18.10
  SET ARCH=x64|x86-32|x86|arm64 or all "x64 x86-32 arm64"
  SET JVM=hotspot|openj9|dragonwell or both JVM=hotspot openj9
  SET PRODUCT_CATEGORY=jre|jdk (only one at a time)
  SET WIX_VERSION=6.0.2 (make sure this is the same version that is installed on the build machine)
  ```

  ```batch
  @REM optional
  SET TAG=jdk-11.0.18+10
  ```

  For Java 10 and later, you can optionally set `PRODUCT_PATCH_UPDATE_VERSION`
  to include a fifth version component. For example, to build `25.0.5.0.2+1`:

  ```batch
  SET PRODUCT_MAJOR_VERSION=25
  SET PRODUCT_MINOR_VERSION=0
  SET PRODUCT_MAINTENANCE_VERSION=5
  SET PRODUCT_PATCH_VERSION=0
  SET PRODUCT_PATCH_UPDATE_VERSION=2
  SET PRODUCT_BUILD_NUMBER=1
  SET MSI_PRODUCT_VERSION=25.0.5.1
  ```

  This produces `PRODUCT_SHORT_VERSION=25.0.5.0.2+1` for installer display
  names (including translations) and `PRODUCT_FULL_VERSION=25.0.5.0.2.1` for
  the default MSI filename. Source-folder lookup also supports
  `jdk-25.0.5.0.2+1` (or `jdk-25.0.5.0.2+1-jre` for a JRE).
  `MSI_PRODUCT_VERSION` remains a separate Windows Installer version and does
  not gain a fifth component.

  Leave `PRODUCT_PATCH_UPDATE_VERSION` unset (or clear it with
  `SET PRODUCT_PATCH_UPDATE_VERSION=`) to preserve the existing version output
  exactly. An explicitly supplied `0` includes `.0` as the fifth component.

  To customize branding information you can export the following environment variables to override the default values. The default values are listed below:

  ```batch
  set VENDOR=Eclipse Adoptium
  set VENDOR_BRANDING=Eclipse Temurin
  set PRODUCT_HELP_LINK=https://github.com/adoptium/adoptium-support/issues/new/choose
  set PRODUCT_SUPPORT_LINK=https://adoptium.net/support
  set PRODUCT_UPDATE_INFO_LINK=https://adoptium.net/temurin/releases
  set VENDOR_BRANDING_LOGO=$(var.SetupResourcesDir)\logo.ico
  set VENDOR_BRANDING_BANNER=$(var.SetupResourcesDir)\wix-banner.png
  set VENDOR_BRANDING_DIALOG=$(var.SetupResourcesDir)\wix-dialog.png
  set OUTPUT_BASE_FILENAME=%PRODUCT_SKU%%PRODUCT_MAJOR_VERSION%-%PRODUCT_CATEGORY%_%FOLDER_PLATFORM%_windows_%PACKAGE_TYPE%-%PRODUCT_FULL_VERSION%F
  ```

### Optional runtime advert

Set `ADVERT_API_URL` while building to request an advert from the Eclipse
Newsroom API during full, interactive, first-time installs:

```batch
set ADVERT_API_URL=https://newsroom.eclipse.org/api/ads
call Build.OpenJDK_generic.cmd
```

The installer posts one request to the API, which selects an eligible campaign
and records its impression. It then downloads the returned image and displays it
beneath the progress bar while installation is running. When the response also
contains a `url`, the banner becomes a button that opens that URL unchanged in
the user's default browser, so the API's tracking link records the click. A
missing or invalid `url` leaves the banner displayed without a link. Campaigns
can be changed without rebuilding the MSI. A timeout, network failure, empty
campaign response, invalid response, or disabled custom action leaves the
standard progress dialog unchanged and cannot fail the installation.

The API request defaults are:

```batch
set ADVERT_API_HOST=adoptium.net
set ADVERT_API_SOURCE=temurin-msi-installer
set ADVERT_API_PUBLISH_TO=adoptium_msi_installer
set ADVERT_API_FORMAT=ads_banner_880x240
```

The default JSON POST body is:

```json
{"host":"adoptium.net","source":"temurin-msi-installer","publish_to":"adoptium_msi_installer","format":{"ads_banner_880x240":1}}
```

An empty array response means that no campaign is eligible for this placement;
the installer continues without an advert.

These values can be overridden at build time. When `ADVERT_API_URL` is unset,
`ADVERT_IMAGE_URL` provides a direct-image override for controlled testing.

Endpoint requirements:

- The API and returned production image must use HTTPS with valid certificates
  and TLS 1.2.
- For local testing only, plain HTTP is accepted for the literal loopback hosts
  `localhost`, `127.0.0.1`, and `::1`. HTTP is rejected for every other host.
- A direct HTTP 200 response; redirects and URLs containing credentials are rejected.
- The click `url` follows the same rules as the image URL: HTTPS (or loopback
  HTTP for local testing), no credentials, fragments, whitespace or control
  characters, and at most 2048 characters. It may redirect after it is opened
  in the browser.
- A JPEG, BMP, or PNG response no larger than 1 MiB. JPEG or BMP is required for
  Windows 7 compatibility; PNG is supported by the Windows Installer bitmap
  control on Windows 8 and later.
- Images should be 880 x 240 pixels (11:3). They are centered and scaled
  proportionally into the available progress dialog area.
- Do not require cookies or include user-specific identifiers in the URL. The
  API records the request host, source and client IP. Servers receive the fixed
  user agent `Eclipse-Adoptium-MSI-Advert/1.0`.

The downloaded file is deleted after its bytes are added to a temporary MSI
Binary-table row. It is not installed or cached on the target machine. Because
runtime content is not covered by the MSI signature, use an endpoint controlled
by the same trusted publisher as the MSI.

Administrators can suppress the request and dialog without changing the MSI:

```batch
msiexec /i OpenJDK.msi DISABLE_ADVERT=1
```

 `Build.OpenJDK_generic.cmd` depends on the windows SDK. The default version used is `10.0.26100.0`, but you can set the following variables if you have a different + compatible version installed:

  ```batch
  SET WIN_SDK_MAJOR_VERSION=10
  SET WIN_SDK_FULL_VERSION=10.0.22621.0
  ```

4. Run `Build.OpenJDK_generic.cmd` to create the MSI setup in "ReleaseDir":

```batch
call Build.OpenJDK_generic.cmd
```

## Custom end-user license agreement behavior

If a vendor would like to implement custom end-user license agreement behavior for a hotspot JVM:
```
Note: default behavior is to use the GPLv2 license and to skip past the license agreement page. This license does not affect end users, only software redistribution.
```
1. If using a new license agreement, copy the desired plaintext license into the wix/Resources folder (with the .rtf file extension).
1. Go to `wix/Includes/OpenJDK.Variables.wxi.template` and find the line `<?elseif $(var.JVM)="hotspot" ?>`.

    a. Create an inner `<?if $(env.VENDOR)="<INSERT_VENDOR_HERE>"?>` statement.

    b. Set `<?define license=...` to be the name of your license agreement file.

    c. Set `<?define license_shown=...` to be `1` if the user needs to read and agree to this license before installing (most licenses require this), set 0 if this is not desired (ex: this is optional for GPLv2).
## Deploy via Active Directory GPO

Installation optional parameters:

### `INSTALLLEVEL`

- 1 = (Add to PATH + Associate jar)
- 2 = (Add to PATH + Associate jar) + define JAVA_HOME + JavaSoft reg keys

usage sample:

```batch
msiexec /i OpenJDK8-jdk_xxx.msi INSTALLLEVEL=1
msiexec /i OpenJDK8-jdk_xxx.msi INSTALLLEVEL=2
```

### Features available

- FeatureMain (Required) Install Adoptium files ( To use with property : INSTALLDIR to set directory where to install for unattended install )
- FeatureEnvironment (PATH)
- FeatureJavaHome (JAVA_HOME)
- FeatureJarFileRunWith (associate .jar)
- FeatureOracleJavaSoft (Registry keys HKLM\SOFTWARE\JavaSoft\) (break Oracle java start launch from PATH when Adoptium is uninstalled, reinstall Oracle if needed to restore Oracle registry keys) (Only available for admin users / machine setup ( normal users can't write to HKLM ))
- FeatureIcedTeaWeb (Install IcedTea-Web)
- FeatureJNLPFileRunWith (associate .jnlp with IcedTea-Web javaws.exe)

usage sample:

```batch
msiexec /i OpenJDK8-jdk_xxx.msi ADDLOCAL=FeatureMain,FeatureJavaHome,FeatureJarFileRunWith INSTALLDIR=D:\testAdopt
```

#### Embedded transform for language

see list for full/partial language translation available [here](https://github.com/adoptium/installer/blob/master/wix/Lang/LanguageList.config) (Feel free to make pull request to add/complete translation).

Set property `TRANSFORMS` with `:<code>` where `<code>` is the ID available in `LanguageList.config`.

```batch
msiexec /i OpenJDK8-jdk_xxx.msi ADDLOCAL=FeatureMain,FeatureJavaHome,FeatureJarFileRunWith INSTALLDIR=D:\testAdopt TRANSFORMS=:1036
```

#### Language with GPO

 You must keep only the language you want use in the MSI.
 Use ORCA and remove all except one language : under view --> Summary Information go to the Languages input field and remove all but one. Okay and save.

### Per user install

Note:

- FeatureOracleJavaSoft can't and must not be used per user install as it only write to HKLM. ([see details](https://docs.oracle.com/javase/9/install/installation-jdk-and-jre-microsoft-windows-platforms.htm#JSJIG-GUID-47C269A3-5220-412F-9E31-4B8C37A82BFB)
- Machine PATH is always loaded before User PATH (FeatureEnvironment) ( If another java is installed per machine it will be the default one when using the PATH )

[See Details](https://learn.microsoft.com/windows/win32/msi/allusers)

Windows 7 and later : use MSIINSTALLPERUSER=1

```batch
msiexec /i OpenJDK8-jdk_xxx.msii INSTALLDIR=D:\testAdopt ADDLOCAL=FeatureMain,FeatureEnvironment,FeatureJavaHome,FeatureJarFileRunWith MSIINSTALLPERUSER=1
```

#### Reinstall option

[CF](https://learn.microsoft.com/windows/win32/msi/reinstallmode)

usage sample:

```batch
msiexec /i OpenJDK11-jdk_x64_windows_hotspot-11.0.3.9.msi REINSTALL=ALL /quiet
msiexec /i OpenJDK11-jdk_x64_windows_hotspot-11.0.3.9.msi REINSTALL=ALL REINSTALLMODE=amus /quiet
```

## MSI upgrade limitation

Upgradable MSI work only for first 3 digit from the build number (due to MSI limitation) : [Details](https://learn.microsoft.com/windows/win32/msi/productversion)

- Upgradable : 8.0.2.1 -> 8.0.3.1 Yes
- Upgradable : 8.0.2.1 -> 8.0.2.2 Yes ( same-version upgrade, see below )
- Upgradable : 8.0.2.1 -> 8.1.2.1 Yes
- Upgradable : 8.0.2.1 -> 11.0.2.1 No ( Adoptium does not provide upgrade for different major version ( jdk 8 -> jdk 11 ) (You can keep both or uninstall older jdk yourself )

### Same-version upgrades (package re-spins)

The MSI is authored with `<MajorUpgrade AllowSameVersionUpgrades="yes" />` so that a re-spin of the same OpenJDK release (for example `25.0.5.102` -> `25.0.5.103`, where only the 4th field differs) replaces the installed package instead of installing side by side.

Things to be aware of:

- An `UPGRADE_CODE_SEED` must be set consistently at build time so that packages of a product line share the same `UpgradeCode`; otherwise no upgrade happens. The repository's `wix\Jenkinsfile` already supplies a default seed, so no change is needed when using that default. Direct or custom builds must supply the same seed.
- Because Windows Installer ignores the 4th version field, packages that differ only in the 4th field are treated as equal. Installing an older re-spin (e.g. `25.0.5.102` over `25.0.5.103`) also replaces the installed package and is **not** blocked as a downgrade. Downgrades across the first 3 fields (e.g. `25.0.6` -> `25.0.5`) are still blocked.
- A rebuild with a different `ProductCode` but the same version removes and reinstalls the product. Rerunning the same MSI follows the usual maintenance behavior instead.
- `wix msi validate` reports an ICE61 warning for this authoring. It is expected and does not fail the build.

## Troubleshooting

Log files created by `msiexec.exe` help diagnosing problems with our MSI installers.

If you are installing an Adoptium MSI using the command line, pass `/l*v %temp%\Adoptium-MSI.log` to write a log to `%temp%\Adoptium-MSI.log`. Example command:

```cmd
C:\WINDOWS\System32\msiexec.exe /i "C:\Users\Administrator\Downloads\OpenJDK11U-jdk_x64_windows_hotspot_11.0.6_10.msi" MSIINSTALLPERUSER=1 INSTALLDIR="C:\Users\Administrator\AppData\Local\Programs\Adoptium" ADDLOCAL=FeatureJavaHome,FeatureEnvironment,FeatureJarFileRunWith /passive /l*v %temp%\Adoptium-MSI.log
```

If you have trouble with the GUI installer, changes to the registry are needed to enable logging (copy into `cmd.exe`):

```cmd
reg add "HKLM\SOFTWARE\Policies\Microsoft\Windows\Installer" /v Debug /t REG_DWORD /d 7 /f
reg add "HKLM\SOFTWARE\Policies\Microsoft\Windows\Installer" /v Logging /t REG_SZ /d voicewarmupx! /f
```

The log files are written to `%temp%\msi*.log` (`*` denotes a randomly generated string consisting of letters and numbers).

To undo the changes to the registry:

```cmd
reg delete "HKLM\SOFTWARE\Policies\Microsoft\Windows\Installer" /v Debug /f
reg delete "HKLM\SOFTWARE\Policies\Microsoft\Windows\Installer" /v Logging /f
```
