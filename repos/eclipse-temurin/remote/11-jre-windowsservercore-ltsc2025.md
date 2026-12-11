## `eclipse-temurin:11-jre-windowsservercore-ltsc2025`

```console
$ docker pull eclipse-temurin@sha256:f4b80d2f2ee77b8fb352fc41c7882b419c900cd6e8bfe32c3dbf635fd7c6786c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34034; amd64

### `eclipse-temurin:11-jre-windowsservercore-ltsc2025` - windows version 10.0.26100.34034; amd64

```console
$ docker pull eclipse-temurin@sha256:81b18ade975327e77e13395a64431f094b61d64e1c80ea3899175d98655eee8d
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2493429767 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:63065bfe54f4c1cef135201e290fc6d6154f3d5dc450b724ed71f0c6d5c1a812`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 09 Dec 2026 20:38:12 GMT
RUN Install update 10.0.26100.34034
# Fri, 11 Dec 2026 00:35:08 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 00:41:34 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Fri, 11 Dec 2026 00:41:46 GMT
RUN Write-Host ('Downloading https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_x64_windows_hotspot_11.0.33.1_1.msi ...');     curl.exe -LfsSo openjdk.msi https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_x64_windows_hotspot_11.0.33.1_1.msi ;     Write-Host ('Verifying sha256 (e2b1104ddacaaf3482482ca3b7a52729b89cd51d074eb35173daf8c1133b66c5) ...');     if ((Get-FileHash openjdk.msi -Algorithm sha256).Hash -ne 'e2b1104ddacaaf3482482ca3b7a52729b89cd51d074eb35173daf8c1133b66c5') {         Write-Host 'FAILED!';         exit 1;     };         New-Item -ItemType Directory -Path C:\temp | Out-Null;         Write-Host 'Installing using MSI ...';     $proc = Start-Process -FilePath "msiexec.exe" -ArgumentList '/i', 'openjdk.msi', '/L*V', 'C:\temp\OpenJDK.log',     '/quiet', 'ADDLOCAL=FeatureEnvironment,FeatureJarFileRunWith,FeatureJavaHome', 'INSTALLDIR=C:\openjdk-11' -Wait -Passthru;     $proc.WaitForExit() ;     if ($proc.ExitCode -ne 0) {         Write-Host 'FAILED installing MSI!' ;         exit 1;     };         Remove-Item -Path C:\temp -Recurse | Out-Null;     Write-Host 'Removing openjdk.msi ...';     Remove-Item openjdk.msi -Force
# Fri, 11 Dec 2026 00:41:54 GMT
RUN Write-Host 'Verifying install ...';     Write-Host 'java --version'; java --version;         Write-Host 'Complete.'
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
	-	`sha256:921b4c3dbc6bbbc202af864b0613fbeb89444735ce886bd860b6e9fbcb3958be`  
		Last Modified: Fri, 11 Dec 2026 00:35:32 GMT  
		Size: 1.3 KB (1329 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:97b427d2dfab2189fd228987526e8d6d763a3e65345a1935ec93403f80c324c4`  
		Last Modified: Fri, 11 Dec 2026 00:41:58 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7dce34fdcc9c0dc3389d148333eddfd0b32a4ac7a5c993a39ff5de8dfe73c76c`  
		Last Modified: Fri, 11 Dec 2026 00:42:03 GMT  
		Size: 75.2 MB (75204092 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5cc3807f87844283903846f76e25f86f10e656d4eff7cbae2eec21d373cfdaf4`  
		Last Modified: Fri, 11 Dec 2026 00:41:58 GMT  
		Size: 353.9 KB (353851 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
