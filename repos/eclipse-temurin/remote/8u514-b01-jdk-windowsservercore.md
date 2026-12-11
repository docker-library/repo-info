## `eclipse-temurin:8u514-b01-jdk-windowsservercore`

```console
$ docker pull eclipse-temurin@sha256:dea4e80e55d2a8c6163d032953036ecc7d5cf8e0727715d746de8efac90dc19f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34034; amd64
	-	windows version 10.0.20348.6019; amd64

### `eclipse-temurin:8u514-b01-jdk-windowsservercore` - windows version 10.0.26100.34034; amd64

```console
$ docker pull eclipse-temurin@sha256:4da7fe9438e3c8228bc35a3859fffadeae2de46565122b429ab901f9ffa4fd33
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 GB (2609110036 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ef5cf53f92f30f580588f30f62c28e23a599098b4f68a7ed2dfb1fc2bca78a29`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 09 Dec 2026 20:38:12 GMT
RUN Install update 10.0.26100.34034
# Fri, 11 Dec 2026 00:35:59 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 00:36:00 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Fri, 11 Dec 2026 00:36:27 GMT
RUN Write-Host ('Downloading https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_windows_hotspot_8u514b01.msi ...');     curl.exe -LfsSo openjdk.msi https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_windows_hotspot_8u514b01.msi ;     Write-Host ('Verifying sha256 (6ac94e5559cda472e867800a18d56afbfb24d9f1220bed1d16bafe1849fa25ca) ...');     if ((Get-FileHash openjdk.msi -Algorithm sha256).Hash -ne '6ac94e5559cda472e867800a18d56afbfb24d9f1220bed1d16bafe1849fa25ca') {         Write-Host 'FAILED!';         exit 1;     };         New-Item -ItemType Directory -Path C:\temp | Out-Null;         Write-Host 'Installing using MSI ...';     $proc = Start-Process -FilePath "msiexec.exe" -ArgumentList '/i', 'openjdk.msi', '/L*V', 'C:\temp\OpenJDK.log',     '/quiet', 'ADDLOCAL=FeatureEnvironment,FeatureJarFileRunWith,FeatureJavaHome', 'INSTALLDIR=C:\openjdk-8' -Wait -Passthru;     $proc.WaitForExit() ;     if ($proc.ExitCode -ne 0) {         Write-Host 'FAILED installing MSI!' ;         exit 1;     };         Remove-Item -Path C:\temp -Recurse | Out-Null;     Write-Host 'Removing openjdk.msi ...';     Remove-Item openjdk.msi -Force
# Fri, 11 Dec 2026 00:36:34 GMT
RUN Write-Host 'Verifying install ...';     Write-Host 'javac -version'; javac -version;     Write-Host 'java -version'; java -version;         Write-Host 'Complete.'
```

-	Layers:
	-	`sha256:0938cf51b672b81c9804d1d5f0c57031c931f41b279270e84820c63642d6a3bd`  
		Last Modified: Tue, 10 Feb 2026 18:56:17 GMT  
		Size: 1.5 GB (1523059351 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:afaa0cf733bbf0f56db97f47c2740231c9f99d7656a0032313ea07650747bc3d`  
		Last Modified: Thu, 10 Dec 2026 19:04:04 GMT  
		Size: 894.8 MB (894809857 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0eea699247c30696a855cee876cde2aa487918cc7515572d642892232abcc43f`  
		Last Modified: Fri, 11 Dec 2026 00:36:38 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fae5adb95e8967fb7da98504cf58849280983551eeab77c5fa7c16655ff6e6ed`  
		Last Modified: Fri, 11 Dec 2026 00:36:38 GMT  
		Size: 1.3 KB (1282 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:276e18272f44751adaa6cca7dd13dad0fd2a35ffa61003aee2b981c5bfa7cd48`  
		Last Modified: Fri, 11 Dec 2026 00:36:48 GMT  
		Size: 190.9 MB (190884698 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1b36441a9732df699dfbf2a46a72713e61e293de821e2d82414e7fd516c6de83`  
		Last Modified: Fri, 11 Dec 2026 00:36:38 GMT  
		Size: 353.6 KB (353561 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `eclipse-temurin:8u514-b01-jdk-windowsservercore` - windows version 10.0.20348.6019; amd64

```console
$ docker pull eclipse-temurin@sha256:cced33dc1388f649546e78e2a5ef3b0b794987e24242e2e7963048bf69d72aff
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2452578446 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d3ed46703e97c60d5eae71dc68cb1cb20279f8fdb6d483a01f41f32ae19b20c2`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Fri, 11 Dec 2026 00:35:03 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 00:52:32 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Fri, 11 Dec 2026 00:53:11 GMT
RUN Write-Host ('Downloading https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_windows_hotspot_8u514b01.msi ...');     curl.exe -LfsSo openjdk.msi https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_windows_hotspot_8u514b01.msi ;     Write-Host ('Verifying sha256 (6ac94e5559cda472e867800a18d56afbfb24d9f1220bed1d16bafe1849fa25ca) ...');     if ((Get-FileHash openjdk.msi -Algorithm sha256).Hash -ne '6ac94e5559cda472e867800a18d56afbfb24d9f1220bed1d16bafe1849fa25ca') {         Write-Host 'FAILED!';         exit 1;     };         New-Item -ItemType Directory -Path C:\temp | Out-Null;         Write-Host 'Installing using MSI ...';     $proc = Start-Process -FilePath "msiexec.exe" -ArgumentList '/i', 'openjdk.msi', '/L*V', 'C:\temp\OpenJDK.log',     '/quiet', 'ADDLOCAL=FeatureEnvironment,FeatureJarFileRunWith,FeatureJavaHome', 'INSTALLDIR=C:\openjdk-8' -Wait -Passthru;     $proc.WaitForExit() ;     if ($proc.ExitCode -ne 0) {         Write-Host 'FAILED installing MSI!' ;         exit 1;     };         Remove-Item -Path C:\temp -Recurse | Out-Null;     Write-Host 'Removing openjdk.msi ...';     Remove-Item openjdk.msi -Force
# Fri, 11 Dec 2026 00:53:21 GMT
RUN Write-Host 'Verifying install ...';     Write-Host 'javac -version'; javac -version;     Write-Host 'java -version'; java -version;         Write-Host 'Complete.'
```

-	Layers:
	-	`sha256:3cc21a1b754848d23f00aa65cb94ec34c9a5dc6028b3aada42039c824738d02f`  
		Last Modified: Tue, 14 Oct 2025 18:58:34 GMT  
		Size: 1.5 GB (1489019076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:781e36545d6f08e33a84789a6f358b9dfa4f7cef6f2a7b71e85cd631a86d24b6`  
		Last Modified: Thu, 10 Dec 2026 19:19:15 GMT  
		Size: 772.3 MB (772343815 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bf5792b8f92467f7c1346412e895eae6a03fd3389ce6e0d2ba6a7a1df84ebd7e`  
		Last Modified: Fri, 11 Dec 2026 00:37:06 GMT  
		Size: 1.3 KB (1323 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3c182e1e05d40cf411af569574a842248e6fd7b4a731ddafdb105f019ee73e1c`  
		Last Modified: Fri, 11 Dec 2026 00:53:25 GMT  
		Size: 1.3 KB (1322 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:65575ee01f176ebe789e5c6a4539d23e2061de7f0d647df0e95bdafd98befa96`  
		Last Modified: Fri, 11 Dec 2026 00:53:35 GMT  
		Size: 190.9 MB (190872317 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0d1a2ca848dcb462bf95ff7ce7c0050c7a2c338bf64e47099ce41cce67f54bb5`  
		Last Modified: Fri, 11 Dec 2026 00:53:25 GMT  
		Size: 340.6 KB (340593 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
