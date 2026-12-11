## `openjdk:28-ea-27-jdk-windowsservercore-ltsc2025`

```console
$ docker pull openjdk@sha256:ac9687dd9f47918dd66db9436defebb2f6b96f4629f3cbb5c47c5c36e7934a82
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34034; amd64

### `openjdk:28-ea-27-jdk-windowsservercore-ltsc2025` - windows version 10.0.26100.34034; amd64

```console
$ docker pull openjdk@sha256:b4cdb5eb65a6a941cb243b88f31ba4fed4f61894dca288df26377553b6f473c8
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 GB (2659803909 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a472fb1dcb272f007feb6bb664aec3662368443a90d8076fb40b055ab53cf5e7`
-	Default Command: `["jshell"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 09 Dec 2026 20:38:12 GMT
RUN Install update 10.0.26100.34034
# Fri, 11 Dec 2026 00:35:40 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 00:45:27 GMT
RUN Write-Host 'Enabling TLS 1.2 (https://githubengineering.com/crypto-removal-notice/) ...'; 	$tls12RegBase = 'HKLM:\\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2'; 	if (Test-Path $tls12RegBase) { throw ('"{0}" already exists!' -f $tls12RegBase) }; 	New-Item -Path ('{0}/Client' -f $tls12RegBase) -Force; 	New-Item -Path ('{0}/Server' -f $tls12RegBase) -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	Write-Host 'Complete.'
# Fri, 11 Dec 2026 00:45:28 GMT
ENV JAVA_HOME=C:\openjdk-28
# Fri, 11 Dec 2026 00:45:33 GMT
RUN $newPath = ('{0}\bin;{1}' -f $env:JAVA_HOME, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	setx /M PATH $newPath; 	Write-Host 'Complete.'
# Fri, 11 Dec 2026 00:45:34 GMT
ENV JAVA_VERSION=28-ea+27
# Fri, 11 Dec 2026 00:45:35 GMT
ENV JAVA_URL=https://download.java.net/java/early_access/jdk28/27/GPL/openjdk-28-ea+27_windows-x64_bin.zip
# Fri, 11 Dec 2026 00:45:35 GMT
ENV JAVA_SHA256=2005a92b1366dcccd9eca11a37a00b620aca60f64e52bb3a97421ed145829109
# Fri, 11 Dec 2026 00:46:04 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JAVA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JAVA_URL -OutFile 'openjdk.zip'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $env:JAVA_SHA256); 	if ((Get-FileHash openjdk.zip -Algorithm sha256).Hash -ne $env:JAVA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	New-Item -ItemType Directory -Path C:\temp | Out-Null; 	Expand-Archive openjdk.zip -DestinationPath C:\temp; 	Move-Item -Path C:\temp\* -Destination $env:JAVA_HOME; 	Remove-Item C:\temp; 		Write-Host 'Removing ...'; 	Remove-Item openjdk.zip -Force; 		Write-Host 'Verifying install ...'; 	Write-Host '  javac --version'; javac --version; 	Write-Host '  java --version'; java --version; 		Write-Host 'Complete.'
# Fri, 11 Dec 2026 00:46:04 GMT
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
	-	`sha256:9fd060538f87f2f296af8725e9f64d9d356f5cab0ed42fffab29612a54e053b5`  
		Last Modified: Fri, 11 Dec 2026 00:36:50 GMT  
		Size: 1.3 KB (1318 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9eeefc9876efd45f5fb9114e606787a6505e24c93c489dfecd4e1a01a9fc2daa`  
		Last Modified: Fri, 11 Dec 2026 00:46:11 GMT  
		Size: 357.9 KB (357905 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6e671d604d76db03fe0417f35db72abea21a9fa893134aff7c5780879de0e0cd`  
		Last Modified: Fri, 11 Dec 2026 00:46:11 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e4437f0a48a260d3819ee2eaf4a5c28acba64d4e06371b56f39666a18ff967bb`  
		Last Modified: Fri, 11 Dec 2026 00:46:11 GMT  
		Size: 341.6 KB (341594 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bb5670dfd48f5e52015db945a50331aca8e48df2a95a0c9e2a33cf14aa06aa85`  
		Last Modified: Fri, 11 Dec 2026 00:46:09 GMT  
		Size: 1.3 KB (1304 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f631b2911365c77db68dad10dc5dd0545c40f28ab3e7609b17a7a1562428febb`  
		Last Modified: Fri, 11 Dec 2026 00:46:09 GMT  
		Size: 1.3 KB (1289 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d5c112735ea76e83396767b8c680b98214e44c61a8390a749092e1d004c4b031`  
		Last Modified: Fri, 11 Dec 2026 00:46:09 GMT  
		Size: 1.3 KB (1259 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:19b25d5afd0036369df1364fd651c338c5e651ae2fe5f2daa97e3f7249f0c6b9`  
		Last Modified: Fri, 11 Dec 2026 00:46:24 GMT  
		Size: 241.2 MB (241227486 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:37b523705adaafd47e5672ed4cdee33f2dd8a429c224cacf58e1f6d964a5f5b2`  
		Last Modified: Fri, 11 Dec 2026 00:46:09 GMT  
		Size: 1.3 KB (1259 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
