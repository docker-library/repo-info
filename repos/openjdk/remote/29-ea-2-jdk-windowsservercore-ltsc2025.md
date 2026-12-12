## `openjdk:29-ea-2-jdk-windowsservercore-ltsc2025`

```console
$ docker pull openjdk@sha256:1661d48cd6e2541cd4cf78d7bd52359c52b5eeddde39bc948d7d92b6522fb1b0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34034; amd64

### `openjdk:29-ea-2-jdk-windowsservercore-ltsc2025` - windows version 10.0.26100.34034; amd64

```console
$ docker pull openjdk@sha256:f2bef61c7ae346064d41e4db92526c73f6fcca0cc59adfa15bd940555afe798d
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 GB (2659853962 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4d92034728259734b244ff2250f471d737245f0695a5021b4358ea653d67274a`
-	Default Command: `["jshell"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 09 Dec 2026 20:38:12 GMT
RUN Install update 10.0.26100.34034
# Fri, 11 Dec 2026 23:53:54 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 23:55:16 GMT
RUN Write-Host 'Enabling TLS 1.2 (https://githubengineering.com/crypto-removal-notice/) ...'; 	$tls12RegBase = 'HKLM:\\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2'; 	if (Test-Path $tls12RegBase) { throw ('"{0}" already exists!' -f $tls12RegBase) }; 	New-Item -Path ('{0}/Client' -f $tls12RegBase) -Force; 	New-Item -Path ('{0}/Server' -f $tls12RegBase) -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	Write-Host 'Complete.'
# Fri, 11 Dec 2026 23:55:17 GMT
ENV JAVA_HOME=C:\openjdk-29
# Fri, 11 Dec 2026 23:55:27 GMT
RUN $newPath = ('{0}\bin;{1}' -f $env:JAVA_HOME, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	setx /M PATH $newPath; 	Write-Host 'Complete.'
# Fri, 11 Dec 2026 23:55:29 GMT
ENV JAVA_VERSION=29-ea+2
# Fri, 11 Dec 2026 23:55:30 GMT
ENV JAVA_URL=https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_windows-x64_bin.zip
# Fri, 11 Dec 2026 23:55:32 GMT
ENV JAVA_SHA256=7c0611f4248c348fae683ccd9fc0caa1a472c80f749e535da3a6572290941fca
# Fri, 11 Dec 2026 23:56:05 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JAVA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JAVA_URL -OutFile 'openjdk.zip'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $env:JAVA_SHA256); 	if ((Get-FileHash openjdk.zip -Algorithm sha256).Hash -ne $env:JAVA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	New-Item -ItemType Directory -Path C:\temp | Out-Null; 	Expand-Archive openjdk.zip -DestinationPath C:\temp; 	Move-Item -Path C:\temp\* -Destination $env:JAVA_HOME; 	Remove-Item C:\temp; 		Write-Host 'Removing ...'; 	Remove-Item openjdk.zip -Force; 		Write-Host 'Verifying install ...'; 	Write-Host '  javac --version'; javac --version; 	Write-Host '  java --version'; java --version; 		Write-Host 'Complete.'
# Fri, 11 Dec 2026 23:56:06 GMT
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
	-	`sha256:e1cac93409ede01a3be154732e980b58a970dde414ae6d8768e33ac3764b0a4c`  
		Last Modified: Fri, 11 Dec 2026 23:56:12 GMT  
		Size: 1.3 KB (1297 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:87fdb9d9a3c6534917796e631e40aa154c61aa7ec61f25f78a123542274efba8`  
		Last Modified: Fri, 11 Dec 2026 23:56:12 GMT  
		Size: 360.4 KB (360375 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c956f42924e2f7c54fb1cd3709f0b82857d42ece3313997faedf6af13b3b61e2`  
		Last Modified: Fri, 11 Dec 2026 23:56:12 GMT  
		Size: 1.3 KB (1295 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:32f6f6c98e0e7d70cd6c3112b18f94dd952cc4d32684c91e8096a87a8d25ab87`  
		Last Modified: Fri, 11 Dec 2026 23:56:12 GMT  
		Size: 342.6 KB (342592 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d134d6cb6f5b20c5e78e315ceb3f9ac6fdbe445768f7af0090bc389dca67a117`  
		Last Modified: Fri, 11 Dec 2026 23:56:10 GMT  
		Size: 1.3 KB (1291 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5ea73734f1a4c0331eed9b845b79b64af6e7437200a4d8495a432b17b8a5c248`  
		Last Modified: Fri, 11 Dec 2026 23:56:10 GMT  
		Size: 1.3 KB (1290 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fe72d1eb58b1ea83d8798996526c796852d12e8f50981ba75830bb0be856b810`  
		Last Modified: Fri, 11 Dec 2026 23:56:10 GMT  
		Size: 1.3 KB (1288 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:461d929ba5c54acfd9f310f7c39af9d17e2a2e2ade146acd55c6fd5841fc09f4`  
		Last Modified: Fri, 11 Dec 2026 23:56:27 GMT  
		Size: 241.3 MB (241274029 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cd7db85715401d51c79a2332aa5d44847141070d9daf212dc5531c4f2bcd54d2`  
		Last Modified: Fri, 11 Dec 2026 23:56:10 GMT  
		Size: 1.3 KB (1297 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
