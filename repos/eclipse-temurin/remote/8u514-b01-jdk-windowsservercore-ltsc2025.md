## `eclipse-temurin:8u514-b01-jdk-windowsservercore-ltsc2025`

```console
$ docker pull eclipse-temurin@sha256:fcfe32d5bfb20a1b8f502a17ca2089d60d4cd105b3ce4c7232f7d482e133e97a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34029; amd64

### `eclipse-temurin:8u514-b01-jdk-windowsservercore-ltsc2025` - windows version 10.0.26100.34029; amd64

```console
$ docker pull eclipse-temurin@sha256:ce2ce87008c5ac9344166ad40627809c783459ed92143416d4883ec621a8a599
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 GB (2608801023 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:706bb7c9c20a10c857af9b38d80c2c261df45dbe69271a0f87f3e55b7f933250`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Sat, 05 Dec 2026 21:01:55 GMT
RUN Install update 10.0.26100.34029
# Tue, 08 Dec 2026 22:11:43 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 22:11:44 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Tue, 08 Dec 2026 22:12:08 GMT
RUN Write-Host ('Downloading https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_windows_hotspot_8u514b01.msi ...');     curl.exe -LfsSo openjdk.msi https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_windows_hotspot_8u514b01.msi ;     Write-Host ('Verifying sha256 (6ac94e5559cda472e867800a18d56afbfb24d9f1220bed1d16bafe1849fa25ca) ...');     if ((Get-FileHash openjdk.msi -Algorithm sha256).Hash -ne '6ac94e5559cda472e867800a18d56afbfb24d9f1220bed1d16bafe1849fa25ca') {         Write-Host 'FAILED!';         exit 1;     };         New-Item -ItemType Directory -Path C:\temp | Out-Null;         Write-Host 'Installing using MSI ...';     $proc = Start-Process -FilePath "msiexec.exe" -ArgumentList '/i', 'openjdk.msi', '/L*V', 'C:\temp\OpenJDK.log',     '/quiet', 'ADDLOCAL=FeatureEnvironment,FeatureJarFileRunWith,FeatureJavaHome', 'INSTALLDIR=C:\openjdk-8' -Wait -Passthru;     $proc.WaitForExit() ;     if ($proc.ExitCode -ne 0) {         Write-Host 'FAILED installing MSI!' ;         exit 1;     };         Remove-Item -Path C:\temp -Recurse | Out-Null;     Write-Host 'Removing openjdk.msi ...';     Remove-Item openjdk.msi -Force
# Tue, 08 Dec 2026 22:12:16 GMT
RUN Write-Host 'Verifying install ...';     Write-Host 'javac -version'; javac -version;     Write-Host 'java -version'; java -version;         Write-Host 'Complete.'
```

-	Layers:
	-	`sha256:0938cf51b672b81c9804d1d5f0c57031c931f41b279270e84820c63642d6a3bd`  
		Last Modified: Tue, 10 Feb 2026 18:56:17 GMT  
		Size: 1.5 GB (1523059351 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e16d773b740479fd6c8a2c9f30ce11d52ad7f5584944894ef1df8e0a8d978c71`  
		Last Modified: Tue, 08 Dec 2026 18:59:56 GMT  
		Size: 894.5 MB (894497090 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:66ec04eaed6a66ac228a67432fd632fafc24dc5c56cfa6bf2c37d3b7fef2cc0b`  
		Last Modified: Tue, 08 Dec 2026 22:12:20 GMT  
		Size: 1.3 KB (1334 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9b5cdc92323e86d25854ffac397259417e687780f6ad9e68b2218010e2542670`  
		Last Modified: Tue, 08 Dec 2026 22:12:20 GMT  
		Size: 1.3 KB (1301 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:85832d60bb94658810117807a839ac7633d68e3de40745bcb588ca7f5705d2cf`  
		Last Modified: Tue, 08 Dec 2026 22:12:30 GMT  
		Size: 190.9 MB (190887508 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4f360169183b0853b65aa208fffe759662c8712dac246c94eb6bd3d3562add6b`  
		Last Modified: Tue, 08 Dec 2026 22:12:20 GMT  
		Size: 354.4 KB (354439 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
