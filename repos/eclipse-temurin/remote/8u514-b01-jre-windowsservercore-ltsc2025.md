## `eclipse-temurin:8u514-b01-jre-windowsservercore-ltsc2025`

```console
$ docker pull eclipse-temurin@sha256:ea3639c2ab8609d6e1a3033abb1503ea98cacaed2519106879e9a77a6fe804ca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34029; amd64

### `eclipse-temurin:8u514-b01-jre-windowsservercore-ltsc2025` - windows version 10.0.26100.34029; amd64

```console
$ docker pull eclipse-temurin@sha256:e49a681bd4a19aa2f6f8e9c9db36c2edab71ad50de92ce224e346e2fdf4235e5
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2489969325 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:38c8bdbc7929da690e5c8ebf00805e8df504421a4fc8a83ae6497e9db4ce30bd`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Sat, 05 Dec 2026 21:01:55 GMT
RUN Install update 10.0.26100.34029
# Tue, 08 Dec 2026 22:04:24 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 22:09:18 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Tue, 08 Dec 2026 22:09:28 GMT
RUN Write-Host ('Downloading https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_x64_windows_hotspot_8u514b01.msi ...');     curl.exe -LfsSo openjdk.msi https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_x64_windows_hotspot_8u514b01.msi ;     Write-Host ('Verifying sha256 (595e113a6e208b032c092c23c5527fc811ba9cf7e7d5fe61184ec7a163a305bc) ...');     if ((Get-FileHash openjdk.msi -Algorithm sha256).Hash -ne '595e113a6e208b032c092c23c5527fc811ba9cf7e7d5fe61184ec7a163a305bc') {         Write-Host 'FAILED!';         exit 1;     };         New-Item -ItemType Directory -Path C:\temp | Out-Null;         Write-Host 'Installing using MSI ...';     $proc = Start-Process -FilePath "msiexec.exe" -ArgumentList '/i', 'openjdk.msi', '/L*V', 'C:\temp\OpenJDK.log',     '/quiet', 'ADDLOCAL=FeatureEnvironment,FeatureJarFileRunWith,FeatureJavaHome', 'INSTALLDIR=C:\openjdk-8' -Wait -Passthru;     $proc.WaitForExit() ;     if ($proc.ExitCode -ne 0) {         Write-Host 'FAILED installing MSI!' ;         exit 1;     };         Remove-Item -Path C:\temp -Recurse | Out-Null;     Write-Host 'Removing openjdk.msi ...';     Remove-Item openjdk.msi -Force
# Tue, 08 Dec 2026 22:09:34 GMT
RUN Write-Host 'Verifying install ...';     Write-Host 'java -version'; java -version;         Write-Host 'Complete.'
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
	-	`sha256:b769655d237ee88964048d3f7c95ffed2847d281e59d53edfd2e3c9770f81b3c`  
		Last Modified: Tue, 08 Dec 2026 22:05:13 GMT  
		Size: 1.3 KB (1288 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1ac9d9fad8349d0ef4c2de813c1c8352f3f7c8aea6f4cf90bad9d48360f6d931`  
		Last Modified: Tue, 08 Dec 2026 22:09:38 GMT  
		Size: 1.3 KB (1305 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c67fe75b0c54922aed97edfbfb8ccbd4239d83714788255d0eaba1fff7d8f129`  
		Last Modified: Tue, 08 Dec 2026 22:09:43 GMT  
		Size: 72.1 MB (72055618 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6510f6f8d97c0d8f6eef6a9a76c736d6fab74024cbd58299f9ce606251fad0b3`  
		Last Modified: Tue, 08 Dec 2026 22:09:38 GMT  
		Size: 354.7 KB (354673 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
