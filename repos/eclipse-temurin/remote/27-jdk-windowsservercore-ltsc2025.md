## `eclipse-temurin:27-jdk-windowsservercore-ltsc2025`

```console
$ docker pull eclipse-temurin@sha256:4e90c4227ec382550c047abf22814fa94fe0b0e8b01ab5efc3c0c60947219606
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34034; amd64

### `eclipse-temurin:27-jdk-windowsservercore-ltsc2025` - windows version 10.0.26100.34034; amd64

```console
$ docker pull eclipse-temurin@sha256:5d8ddd0179a6434dba66321a7ad8976f7615b182f196a1cbc30b5e7dab8f0ef4
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 GB (2675110689 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8f92f63d866df268deb4a81ae3b2a764b860d875ccedb4fcc41da13afd280722`
-	Default Command: `["jshell"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 09 Dec 2026 20:38:12 GMT
RUN Install update 10.0.26100.34034
# Fri, 11 Dec 2026 00:35:23 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 00:42:29 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Fri, 11 Dec 2026 00:43:01 GMT
RUN Write-Host ('Downloading https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_x64_windows_hotspot_27.0.1.1_4.msi ...');     curl.exe -LfsSo openjdk.msi https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_x64_windows_hotspot_27.0.1.1_4.msi ;     Write-Host ('Verifying sha256 (239ca99288443a844857fa06f61a4723297e1b89f060e7c1b79aca3b0f63f5ae) ...');     if ((Get-FileHash openjdk.msi -Algorithm sha256).Hash -ne '239ca99288443a844857fa06f61a4723297e1b89f060e7c1b79aca3b0f63f5ae') {         Write-Host 'FAILED!';         exit 1;     };         New-Item -ItemType Directory -Path C:\temp | Out-Null;         Write-Host 'Installing using MSI ...';     $proc = Start-Process -FilePath "msiexec.exe" -ArgumentList '/i', 'openjdk.msi', '/L*V', 'C:\temp\OpenJDK.log',     '/quiet', 'ADDLOCAL=FeatureEnvironment,FeatureJarFileRunWith,FeatureJavaHome', 'INSTALLDIR=C:\openjdk-27' -Wait -Passthru;     $proc.WaitForExit() ;     if ($proc.ExitCode -ne 0) {         Write-Host 'FAILED installing MSI!' ;         exit 1;     };         Remove-Item -Path C:\temp -Recurse | Out-Null;     Write-Host 'Removing openjdk.msi ...';     Remove-Item openjdk.msi -Force
# Fri, 11 Dec 2026 00:43:07 GMT
RUN Write-Host 'Verifying install ...';     Write-Host 'javac --version'; javac --version;     Write-Host 'java --version'; java --version;         Write-Host 'Complete.'
# Fri, 11 Dec 2026 00:43:08 GMT
CMD ["jshell"]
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
	-	`sha256:1162c5669f8e44c8552ba2e09a176465a0e1720cf81c257907046d1c499d3409`  
		Last Modified: Fri, 11 Dec 2026 00:35:45 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6121e735cf8d9ac3a5729e3f3283bdde98600adebb9ca86782cd6211b5009d09`  
		Last Modified: Fri, 11 Dec 2026 00:43:12 GMT  
		Size: 1.3 KB (1259 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:665e077e34d57b0b3e364b80980db3f0836158ee084a533a5abd0c0d6896c0e4`  
		Last Modified: Fri, 11 Dec 2026 00:43:25 GMT  
		Size: 256.9 MB (256884356 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c0d0ee0a4cf31fc047801ef28df44d19d82d5589229c99437c82a3f04409ad6a`  
		Last Modified: Fri, 11 Dec 2026 00:43:12 GMT  
		Size: 353.3 KB (353291 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:89a54b26502ab7deadbe9943a5ffa0a05da6d9aa12ccd5e60dcbfb63a4bbf078`  
		Last Modified: Fri, 11 Dec 2026 00:43:12 GMT  
		Size: 1.3 KB (1283 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
