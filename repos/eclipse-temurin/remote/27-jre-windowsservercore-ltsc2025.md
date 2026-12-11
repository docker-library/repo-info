## `eclipse-temurin:27-jre-windowsservercore-ltsc2025`

```console
$ docker pull eclipse-temurin@sha256:b1f86dfb288ce12fbae332a765bc554b91778f296d4f6a703644a9b53c358b2e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34034; amd64

### `eclipse-temurin:27-jre-windowsservercore-ltsc2025` - windows version 10.0.26100.34034; amd64

```console
$ docker pull eclipse-temurin@sha256:476cf4e9b085cd879da6567d6ddaaec682fa16dd20c2c3a609106cbd0ffac25b
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2520607186 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:682f729910654b7d809ef387bb48fe3123f32ea7a8e914cd545f4f716155fd4c`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 09 Dec 2026 20:38:12 GMT
RUN Install update 10.0.26100.34034
# Fri, 11 Dec 2026 00:35:26 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 00:42:56 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Fri, 11 Dec 2026 00:43:12 GMT
RUN Write-Host ('Downloading https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_x64_windows_hotspot_27.0.1.1_4.msi ...');     curl.exe -LfsSo openjdk.msi https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_x64_windows_hotspot_27.0.1.1_4.msi ;     Write-Host ('Verifying sha256 (5ec9bd9d793e8db2c000d458966d17ea13d07bc8f1ad3f86da6252e2b4c80c9b) ...');     if ((Get-FileHash openjdk.msi -Algorithm sha256).Hash -ne '5ec9bd9d793e8db2c000d458966d17ea13d07bc8f1ad3f86da6252e2b4c80c9b') {         Write-Host 'FAILED!';         exit 1;     };         New-Item -ItemType Directory -Path C:\temp | Out-Null;         Write-Host 'Installing using MSI ...';     $proc = Start-Process -FilePath "msiexec.exe" -ArgumentList '/i', 'openjdk.msi', '/L*V', 'C:\temp\OpenJDK.log',     '/quiet', 'ADDLOCAL=FeatureEnvironment,FeatureJarFileRunWith,FeatureJavaHome', 'INSTALLDIR=C:\openjdk-27' -Wait -Passthru;     $proc.WaitForExit() ;     if ($proc.ExitCode -ne 0) {         Write-Host 'FAILED installing MSI!' ;         exit 1;     };         Remove-Item -Path C:\temp -Recurse | Out-Null;     Write-Host 'Removing openjdk.msi ...';     Remove-Item openjdk.msi -Force
# Fri, 11 Dec 2026 00:43:18 GMT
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
	-	`sha256:90fb29de979eb319e25a201987d8ee4fb83098598d31c180f57799ecd5aefc8c`  
		Last Modified: Fri, 11 Dec 2026 00:37:07 GMT  
		Size: 1.3 KB (1289 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1ff830f27b7914278058f9dea568b0e2fd540baeb7589ad9cdeab0e951d34829`  
		Last Modified: Fri, 11 Dec 2026 00:43:22 GMT  
		Size: 1.3 KB (1285 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:24864cb905e43b35c7c5dbd67e5064ad79423ed0ba07e81b9e10d03742280655`  
		Last Modified: Fri, 11 Dec 2026 00:43:31 GMT  
		Size: 102.4 MB (102382160 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f5fa1f5b7b11968a6e236f498513ab745c5ed9d5d2571dc12ca205e64c583740`  
		Last Modified: Fri, 11 Dec 2026 00:43:22 GMT  
		Size: 353.2 KB (353244 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
