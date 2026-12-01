## `eclipse-temurin:27-jre-windowsservercore-ltsc2025`

```console
$ docker pull eclipse-temurin@sha256:90cdc0287a688de72e3babe505ebb8fbdbbf2c8743ddaa765d292c8541cbdf95
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.33828; amd64

### `eclipse-temurin:27-jre-windowsservercore-ltsc2025` - windows version 10.0.26100.33828; amd64

```console
$ docker pull eclipse-temurin@sha256:7c4d7a7078ab6796de863aa74169b7f7efe3862744c15efe5a8e821bcc44e309
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2509846474 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4645c7899d4b92c9476738b60ab043ef05d767e370c8cb1cfd6363b070800374`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 11 Nov 2026 23:09:50 GMT
RUN Install update 10.0.26100.33828
# Mon, 30 Nov 2026 19:53:50 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Mon, 30 Nov 2026 19:53:51 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Mon, 30 Nov 2026 19:54:47 GMT
RUN Write-Host ('Downloading https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_x64_windows_hotspot_27.0.1.1_4.msi ...');     curl.exe -LfsSo openjdk.msi https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_x64_windows_hotspot_27.0.1.1_4.msi ;     Write-Host ('Verifying sha256 (5ec9bd9d793e8db2c000d458966d17ea13d07bc8f1ad3f86da6252e2b4c80c9b) ...');     if ((Get-FileHash openjdk.msi -Algorithm sha256).Hash -ne '5ec9bd9d793e8db2c000d458966d17ea13d07bc8f1ad3f86da6252e2b4c80c9b') {         Write-Host 'FAILED!';         exit 1;     };         New-Item -ItemType Directory -Path C:\temp | Out-Null;         Write-Host 'Installing using MSI ...';     $proc = Start-Process -FilePath "msiexec.exe" -ArgumentList '/i', 'openjdk.msi', '/L*V', 'C:\temp\OpenJDK.log',     '/quiet', 'ADDLOCAL=FeatureEnvironment,FeatureJarFileRunWith,FeatureJavaHome', 'INSTALLDIR=C:\openjdk-27' -Wait -Passthru;     $proc.WaitForExit() ;     if ($proc.ExitCode -ne 0) {         Write-Host 'FAILED installing MSI!' ;         exit 1;     };         Remove-Item -Path C:\temp -Recurse | Out-Null;     Write-Host 'Removing openjdk.msi ...';     Remove-Item openjdk.msi -Force
# Mon, 30 Nov 2026 19:54:53 GMT
RUN Write-Host 'Verifying install ...';     Write-Host 'java --version'; java --version;         Write-Host 'Complete.'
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
	-	`sha256:bb5f9809c2856d8d16cc6d66671b7359674cd34a0b3a79ea89336cd9cd7b6f70`  
		Last Modified: Mon, 30 Nov 2026 19:54:57 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:752d530eec0c7ea043925cb4fc0a631737f2feef8aac22a57058937775ae739a`  
		Last Modified: Mon, 30 Nov 2026 19:54:57 GMT  
		Size: 1.3 KB (1260 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:67f9ab037404cbafd293b89c2141798e5d8e8059db5ff0ba970c52efb3a673c2`  
		Last Modified: Mon, 30 Nov 2026 19:55:06 GMT  
		Size: 102.4 MB (102404142 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0a9f6ebacf4f57c2159ab1a2c77318425ab303bb9d3aa7ec56e5ca49adbf86eb`  
		Last Modified: Mon, 30 Nov 2026 19:54:58 GMT  
		Size: 372.1 KB (372059 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
