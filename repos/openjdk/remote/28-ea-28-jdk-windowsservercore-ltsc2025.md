## `openjdk:28-ea-28-jdk-windowsservercore-ltsc2025`

```console
$ docker pull openjdk@sha256:16339ed01b27109dd2e6f2dcd83822dca7efef31ec08b25859184b54f0e55d26
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34034; amd64

### `openjdk:28-ea-28-jdk-windowsservercore-ltsc2025` - windows version 10.0.26100.34034; amd64

```console
$ docker pull openjdk@sha256:66de26489ec8e7ac5dc5d6a15697b16f697128720d1236865b930d9453cc076a
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 GB (2659823823 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:caddf0c74a0dcb1e4ba4845c0c155f3da35802ae69e6c7ec84c720b9e14a8d20`
-	Default Command: `["jshell"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 09 Dec 2026 20:38:12 GMT
RUN Install update 10.0.26100.34034
# Fri, 11 Dec 2026 23:50:25 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 23:51:51 GMT
RUN Write-Host 'Enabling TLS 1.2 (https://githubengineering.com/crypto-removal-notice/) ...'; 	$tls12RegBase = 'HKLM:\\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2'; 	if (Test-Path $tls12RegBase) { throw ('"{0}" already exists!' -f $tls12RegBase) }; 	New-Item -Path ('{0}/Client' -f $tls12RegBase) -Force; 	New-Item -Path ('{0}/Server' -f $tls12RegBase) -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	Write-Host 'Complete.'
# Fri, 11 Dec 2026 23:51:52 GMT
ENV JAVA_HOME=C:\openjdk-28
# Fri, 11 Dec 2026 23:52:02 GMT
RUN $newPath = ('{0}\bin;{1}' -f $env:JAVA_HOME, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	setx /M PATH $newPath; 	Write-Host 'Complete.'
# Fri, 11 Dec 2026 23:52:05 GMT
ENV JAVA_VERSION=28-ea+28
# Fri, 11 Dec 2026 23:52:06 GMT
ENV JAVA_URL=https://download.java.net/java/early_access/jdk28/28/GPL/openjdk-28-ea+28_windows-x64_bin.zip
# Fri, 11 Dec 2026 23:52:07 GMT
ENV JAVA_SHA256=7d7bac0f72727ded09039184d3947c6300d7f8a3cc2b03341d53cd91e9ca6700
# Fri, 11 Dec 2026 23:52:55 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JAVA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JAVA_URL -OutFile 'openjdk.zip'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $env:JAVA_SHA256); 	if ((Get-FileHash openjdk.zip -Algorithm sha256).Hash -ne $env:JAVA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	New-Item -ItemType Directory -Path C:\temp | Out-Null; 	Expand-Archive openjdk.zip -DestinationPath C:\temp; 	Move-Item -Path C:\temp\* -Destination $env:JAVA_HOME; 	Remove-Item C:\temp; 		Write-Host 'Removing ...'; 	Remove-Item openjdk.zip -Force; 		Write-Host 'Verifying install ...'; 	Write-Host '  javac --version'; javac --version; 	Write-Host '  java --version'; java --version; 		Write-Host 'Complete.'
# Fri, 11 Dec 2026 23:52:55 GMT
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
	-	`sha256:cded325e8e1120eb6fa453d4fc1e1474a9a3cfe6aa8b9b5e679ec6c32e9e84ec`  
		Last Modified: Fri, 11 Dec 2026 23:53:02 GMT  
		Size: 1.3 KB (1316 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c8ae972673aaf7c4917a0bbf61651d64ba4b16c1b5565a27fa74d2cde86f919a`  
		Last Modified: Fri, 11 Dec 2026 23:53:02 GMT  
		Size: 359.9 KB (359914 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e7baf8bd8809fac48c93e11c693be722697d168967dff70d0b8c1f93556db136`  
		Last Modified: Fri, 11 Dec 2026 23:53:02 GMT  
		Size: 1.3 KB (1298 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4f398f91c603151070d038d768f76aa17ba08228e1298db60c9af0f7e9f28913`  
		Last Modified: Fri, 11 Dec 2026 23:53:02 GMT  
		Size: 342.3 KB (342252 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b86b2447940bac767671bfe777dc69a50c7c6c8984178c4bdc9bc612377594be`  
		Last Modified: Fri, 11 Dec 2026 23:53:00 GMT  
		Size: 1.3 KB (1290 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1f75a088e4795b416b832cd26799fe3c6a51b69a4d56d0a2dfc7390003d9b148`  
		Last Modified: Fri, 11 Dec 2026 23:53:00 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:dcfe83a26847cdd1bcfaf70c7f8ed02a7dd79311e3081440a472fdc9f8a2764c`  
		Last Modified: Fri, 11 Dec 2026 23:53:00 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5b1daa92b915194754fa45deafe0c42ebb2728282e72736fc667b2c33a9994eb`  
		Last Modified: Fri, 11 Dec 2026 23:53:15 GMT  
		Size: 241.2 MB (241244659 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fecd4db40d011fcfeebcdc6d54af7cbf8bc642cc7e791be66a2e1b013128605f`  
		Last Modified: Fri, 11 Dec 2026 23:53:00 GMT  
		Size: 1.3 KB (1312 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
