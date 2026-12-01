## `eclipse-temurin:8u514-b01-jdk-windowsservercore`

```console
$ docker pull eclipse-temurin@sha256:d22b995ddb2bcd8c2d0e1bcbd06bd5e91de183887989668038312152141e1b69
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.33828; amd64
	-	windows version 10.0.20348.5873; amd64

### `eclipse-temurin:8u514-b01-jdk-windowsservercore` - windows version 10.0.26100.33828; amd64

```console
$ docker pull eclipse-temurin@sha256:a46652e36d4975b634d99927b6e1bc103d40d096fc3f13e922dac299bc18b323
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 GB (2598312442 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:52d0cb99fa8c32927ab53f857ddaecb48a7be6f18268cd43f739477e4a85fc56`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 11 Nov 2026 23:09:50 GMT
RUN Install update 10.0.26100.33828
# Mon, 30 Nov 2026 19:44:19 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Mon, 30 Nov 2026 19:44:21 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Mon, 30 Nov 2026 19:45:25 GMT
RUN Write-Host ('Downloading https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_windows_hotspot_8u514b01.msi ...');     curl.exe -LfsSo openjdk.msi https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_windows_hotspot_8u514b01.msi ;     Write-Host ('Verifying sha256 (6ac94e5559cda472e867800a18d56afbfb24d9f1220bed1d16bafe1849fa25ca) ...');     if ((Get-FileHash openjdk.msi -Algorithm sha256).Hash -ne '6ac94e5559cda472e867800a18d56afbfb24d9f1220bed1d16bafe1849fa25ca') {         Write-Host 'FAILED!';         exit 1;     };         New-Item -ItemType Directory -Path C:\temp | Out-Null;         Write-Host 'Installing using MSI ...';     $proc = Start-Process -FilePath "msiexec.exe" -ArgumentList '/i', 'openjdk.msi', '/L*V', 'C:\temp\OpenJDK.log',     '/quiet', 'ADDLOCAL=FeatureEnvironment,FeatureJarFileRunWith,FeatureJavaHome', 'INSTALLDIR=C:\openjdk-8' -Wait -Passthru;     $proc.WaitForExit() ;     if ($proc.ExitCode -ne 0) {         Write-Host 'FAILED installing MSI!' ;         exit 1;     };         Remove-Item -Path C:\temp -Recurse | Out-Null;     Write-Host 'Removing openjdk.msi ...';     Remove-Item openjdk.msi -Force
# Mon, 30 Nov 2026 19:45:32 GMT
RUN Write-Host 'Verifying install ...';     Write-Host 'javac -version'; javac -version;     Write-Host 'java -version'; java -version;         Write-Host 'Complete.'
```

-	Layers:
	-	`sha256:0938cf51b672b81c9804d1d5f0c57031c931f41b279270e84820c63642d6a3bd`  
		Last Modified: Tue, 10 Feb 2026 18:56:17 GMT  
		Size: 1.5 GB (1523059351 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9defc15cca887258ad49b1f75aa00c54b7a6a070717bc0cd09bcae97046b4b3c`  
		Last Modified: Fri, 13 Nov 2026 18:53:03 GMT  
		Size: 884.0 MB (884008369 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:dfe9d00b527bd2e0dd1dff16f5d66e556adf0d52f0cb5548dc8af2c2f1d251ba`  
		Last Modified: Mon, 30 Nov 2026 19:45:37 GMT  
		Size: 1.3 KB (1289 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a10c0b0cdefeebd01daf1482ab4c5b7a4cb3bc4f63a0d52d0c2e5cf1a6a0a643`  
		Last Modified: Mon, 30 Nov 2026 19:45:37 GMT  
		Size: 1.3 KB (1284 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cb321d9e6896e6bbb9885bfb8d84e15948a4928d5dd1e4056fbf4c69b3a1a07f`  
		Last Modified: Mon, 30 Nov 2026 19:45:46 GMT  
		Size: 190.9 MB (190910319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fc5b7012e2c491fa5b462723136ae079cf1dd638344f92a4c7fdbc9bc224ef6c`  
		Last Modified: Mon, 30 Nov 2026 19:45:37 GMT  
		Size: 331.8 KB (331830 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `eclipse-temurin:8u514-b01-jdk-windowsservercore` - windows version 10.0.20348.5873; amd64

```console
$ docker pull eclipse-temurin@sha256:3ee1ea006bda78a37eeeec9af9271a7560f5dcdbf1302ad6d842147db1dd19e9
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 GB (2437307057 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d419625a47a1f511484260743e3feaccd571e0863e0f85285989504f5a28ddd6`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Thu, 12 Nov 2026 02:40:01 GMT
RUN Install update 10.0.20348.5873
# Mon, 30 Nov 2026 19:44:40 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Mon, 30 Nov 2026 19:44:42 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Mon, 30 Nov 2026 19:46:34 GMT
RUN Write-Host ('Downloading https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_windows_hotspot_8u514b01.msi ...');     curl.exe -LfsSo openjdk.msi https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_windows_hotspot_8u514b01.msi ;     Write-Host ('Verifying sha256 (6ac94e5559cda472e867800a18d56afbfb24d9f1220bed1d16bafe1849fa25ca) ...');     if ((Get-FileHash openjdk.msi -Algorithm sha256).Hash -ne '6ac94e5559cda472e867800a18d56afbfb24d9f1220bed1d16bafe1849fa25ca') {         Write-Host 'FAILED!';         exit 1;     };         New-Item -ItemType Directory -Path C:\temp | Out-Null;         Write-Host 'Installing using MSI ...';     $proc = Start-Process -FilePath "msiexec.exe" -ArgumentList '/i', 'openjdk.msi', '/L*V', 'C:\temp\OpenJDK.log',     '/quiet', 'ADDLOCAL=FeatureEnvironment,FeatureJarFileRunWith,FeatureJavaHome', 'INSTALLDIR=C:\openjdk-8' -Wait -Passthru;     $proc.WaitForExit() ;     if ($proc.ExitCode -ne 0) {         Write-Host 'FAILED installing MSI!' ;         exit 1;     };         Remove-Item -Path C:\temp -Recurse | Out-Null;     Write-Host 'Removing openjdk.msi ...';     Remove-Item openjdk.msi -Force
# Mon, 30 Nov 2026 19:46:46 GMT
RUN Write-Host 'Verifying install ...';     Write-Host 'javac -version'; javac -version;     Write-Host 'java -version'; java -version;         Write-Host 'Complete.'
```

-	Layers:
	-	`sha256:3cc21a1b754848d23f00aa65cb94ec34c9a5dc6028b3aada42039c824738d02f`  
		Last Modified: Tue, 14 Oct 2025 18:58:34 GMT  
		Size: 1.5 GB (1489019076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:514cbd3dfae445158cf4fa5649b0749cf2aab51510ffee9cbb4a56b3d3adc7d4`  
		Last Modified: Fri, 13 Nov 2026 18:51:30 GMT  
		Size: 757.1 MB (757071602 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bdcb93c24a9d965c9e5800638708b8d4390f8b896b424f8897b8d22c29fe9631`  
		Last Modified: Mon, 30 Nov 2026 19:46:50 GMT  
		Size: 1.3 KB (1348 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:91cd4558486c9d92b6f31697abae8bf55a5b8362cca3a4a4aa0b6ae7af8aa7a5`  
		Last Modified: Mon, 30 Nov 2026 19:46:50 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:059fbf71886385418325921bfe9a60a0221c381f89499c444bb8b947352c5afc`  
		Last Modified: Mon, 30 Nov 2026 19:47:00 GMT  
		Size: 190.9 MB (190893214 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cb6a2cb462929b0a920e5851ce9b3be37d8e01c2ff2ab36d8dee7f636b0b7b39`  
		Last Modified: Mon, 30 Nov 2026 19:46:51 GMT  
		Size: 320.5 KB (320498 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
