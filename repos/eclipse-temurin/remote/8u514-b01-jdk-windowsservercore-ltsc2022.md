## `eclipse-temurin:8u514-b01-jdk-windowsservercore-ltsc2022`

```console
$ docker pull eclipse-temurin@sha256:4e779876b68ff63a5201cb26fa301509ebfc2539779f99e2981d573305f691eb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6016; amd64

### `eclipse-temurin:8u514-b01-jdk-windowsservercore-ltsc2022` - windows version 10.0.20348.6016; amd64

```console
$ docker pull eclipse-temurin@sha256:1ebc5f5a22459416eafaaef146551da5c32585e29b7b792574e08fc34a9e0433
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2452499354 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:80a7019fec675111daea6fb4f30a73f52c7b04c91a412568bc112cf2115a9131`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Mon, 07 Dec 2026 01:50:05 GMT
RUN Install update 10.0.20348.6016
# Tue, 08 Dec 2026 22:03:41 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 22:12:47 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Tue, 08 Dec 2026 22:13:04 GMT
RUN Write-Host ('Downloading https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_windows_hotspot_8u514b01.msi ...');     curl.exe -LfsSo openjdk.msi https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_windows_hotspot_8u514b01.msi ;     Write-Host ('Verifying sha256 (6ac94e5559cda472e867800a18d56afbfb24d9f1220bed1d16bafe1849fa25ca) ...');     if ((Get-FileHash openjdk.msi -Algorithm sha256).Hash -ne '6ac94e5559cda472e867800a18d56afbfb24d9f1220bed1d16bafe1849fa25ca') {         Write-Host 'FAILED!';         exit 1;     };         New-Item -ItemType Directory -Path C:\temp | Out-Null;         Write-Host 'Installing using MSI ...';     $proc = Start-Process -FilePath "msiexec.exe" -ArgumentList '/i', 'openjdk.msi', '/L*V', 'C:\temp\OpenJDK.log',     '/quiet', 'ADDLOCAL=FeatureEnvironment,FeatureJarFileRunWith,FeatureJavaHome', 'INSTALLDIR=C:\openjdk-8' -Wait -Passthru;     $proc.WaitForExit() ;     if ($proc.ExitCode -ne 0) {         Write-Host 'FAILED installing MSI!' ;         exit 1;     };         Remove-Item -Path C:\temp -Recurse | Out-Null;     Write-Host 'Removing openjdk.msi ...';     Remove-Item openjdk.msi -Force
# Tue, 08 Dec 2026 22:13:10 GMT
RUN Write-Host 'Verifying install ...';     Write-Host 'javac -version'; javac -version;     Write-Host 'java -version'; java -version;         Write-Host 'Complete.'
```

-	Layers:
	-	`sha256:3cc21a1b754848d23f00aa65cb94ec34c9a5dc6028b3aada42039c824738d02f`  
		Last Modified: Tue, 14 Oct 2025 18:58:34 GMT  
		Size: 1.5 GB (1489019076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:59e1b28cb235d4a139933672e8845aaf1a3eb04e08fee3883654c068e747aff4`  
		Last Modified: Tue, 08 Dec 2026 18:20:08 GMT  
		Size: 772.3 MB (772258968 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:655dcf0669aa4150f9ec604aaefa8753dea5f534103c1c794ed5bf58e35ec30a`  
		Last Modified: Tue, 08 Dec 2026 22:04:41 GMT  
		Size: 1.3 KB (1321 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8d5a4ff5376c7b241cb6ae0b233ce553aee8995000b2320e2ed7ee1e8eb05ed5`  
		Last Modified: Tue, 08 Dec 2026 22:13:14 GMT  
		Size: 1.3 KB (1324 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:14c309a93007a4eb105a5b60f95158b6d430649eab220d2e7ee5c1f7d7178e3a`  
		Last Modified: Tue, 08 Dec 2026 22:13:24 GMT  
		Size: 190.9 MB (190877825 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4fe1bb9bf02823253f1b91d794788b6993d416989808d111fd2ed95739e04848`  
		Last Modified: Tue, 08 Dec 2026 22:13:15 GMT  
		Size: 340.8 KB (340840 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
