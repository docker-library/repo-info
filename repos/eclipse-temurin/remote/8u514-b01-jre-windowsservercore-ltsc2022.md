## `eclipse-temurin:8u514-b01-jre-windowsservercore-ltsc2022`

```console
$ docker pull eclipse-temurin@sha256:46f71f2bfb627ef87902a1823182f43e16c715d6acf8714315dcc9e2a43af69c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `eclipse-temurin:8u514-b01-jre-windowsservercore-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull eclipse-temurin@sha256:f02d0ebf5522e22504f6f90ec19e037a7ce7f49ecae256017243bbda9065bebe
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2333760505 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cbe73af3d23a84933b9f368ada5ea7b943d78aeec7ec887f059799818d2be326`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Fri, 11 Dec 2026 00:36:26 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 00:52:52 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Fri, 11 Dec 2026 00:53:07 GMT
RUN Write-Host ('Downloading https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_x64_windows_hotspot_8u514b01.msi ...');     curl.exe -LfsSo openjdk.msi https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_x64_windows_hotspot_8u514b01.msi ;     Write-Host ('Verifying sha256 (595e113a6e208b032c092c23c5527fc811ba9cf7e7d5fe61184ec7a163a305bc) ...');     if ((Get-FileHash openjdk.msi -Algorithm sha256).Hash -ne '595e113a6e208b032c092c23c5527fc811ba9cf7e7d5fe61184ec7a163a305bc') {         Write-Host 'FAILED!';         exit 1;     };         New-Item -ItemType Directory -Path C:\temp | Out-Null;         Write-Host 'Installing using MSI ...';     $proc = Start-Process -FilePath "msiexec.exe" -ArgumentList '/i', 'openjdk.msi', '/L*V', 'C:\temp\OpenJDK.log',     '/quiet', 'ADDLOCAL=FeatureEnvironment,FeatureJarFileRunWith,FeatureJavaHome', 'INSTALLDIR=C:\openjdk-8' -Wait -Passthru;     $proc.WaitForExit() ;     if ($proc.ExitCode -ne 0) {         Write-Host 'FAILED installing MSI!' ;         exit 1;     };         Remove-Item -Path C:\temp -Recurse | Out-Null;     Write-Host 'Removing openjdk.msi ...';     Remove-Item openjdk.msi -Force
# Fri, 11 Dec 2026 00:53:15 GMT
RUN Write-Host 'Verifying install ...';     Write-Host 'java -version'; java -version;         Write-Host 'Complete.'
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
	-	`sha256:b6ceaf2e713f8a49d81aba527b9c749d072f005530b8c79a5b7baf4d489be805`  
		Last Modified: Fri, 11 Dec 2026 00:40:52 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6bab2a612f5bea73d0b8413dcf18651a5e767d153feb30532feb4603eaca134e`  
		Last Modified: Fri, 11 Dec 2026 00:53:19 GMT  
		Size: 1.3 KB (1316 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:594e53dafbb60aa59b5cc8398a93edd65e90c47a9e6e3a3788b808ca7ecc5b87`  
		Last Modified: Fri, 11 Dec 2026 00:53:25 GMT  
		Size: 72.1 MB (72054012 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6e824620f92cc0765bd794d90958f8c9ba9a0732ee672fa6a90ccefbaf81e91d`  
		Last Modified: Fri, 11 Dec 2026 00:53:20 GMT  
		Size: 341.0 KB (340967 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
