## `openjdk:28-ea-28-jdk-windowsservercore`

```console
$ docker pull openjdk@sha256:8a9846fd91596f938d74604051c4007e14de14d718a6a633af73a10347cf2dfa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34034; amd64
	-	windows version 10.0.20348.6019; amd64

### `openjdk:28-ea-28-jdk-windowsservercore` - windows version 10.0.26100.34034; amd64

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

### `openjdk:28-ea-28-jdk-windowsservercore` - windows version 10.0.20348.6019; amd64

```console
$ docker pull openjdk@sha256:fd2f1a805982ac77fed7f81f06c428e7466396142178876ab8e09939e01cbcb1
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2503209058 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3996e80a92ee9ba8d35a2bf381b69609f3ed6a00a7841e91cfc298c71ba7351d`
-	Default Command: `["jshell"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Fri, 11 Dec 2026 23:50:55 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 23:52:09 GMT
RUN Write-Host 'Enabling TLS 1.2 (https://githubengineering.com/crypto-removal-notice/) ...'; 	$tls12RegBase = 'HKLM:\\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2'; 	if (Test-Path $tls12RegBase) { throw ('"{0}" already exists!' -f $tls12RegBase) }; 	New-Item -Path ('{0}/Client' -f $tls12RegBase) -Force; 	New-Item -Path ('{0}/Server' -f $tls12RegBase) -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	Write-Host 'Complete.'
# Fri, 11 Dec 2026 23:52:11 GMT
ENV JAVA_HOME=C:\openjdk-28
# Fri, 11 Dec 2026 23:52:17 GMT
RUN $newPath = ('{0}\bin;{1}' -f $env:JAVA_HOME, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	setx /M PATH $newPath; 	Write-Host 'Complete.'
# Fri, 11 Dec 2026 23:52:18 GMT
ENV JAVA_VERSION=28-ea+28
# Fri, 11 Dec 2026 23:52:19 GMT
ENV JAVA_URL=https://download.java.net/java/early_access/jdk28/28/GPL/openjdk-28-ea+28_windows-x64_bin.zip
# Fri, 11 Dec 2026 23:52:20 GMT
ENV JAVA_SHA256=7d7bac0f72727ded09039184d3947c6300d7f8a3cc2b03341d53cd91e9ca6700
# Fri, 11 Dec 2026 23:52:54 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JAVA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JAVA_URL -OutFile 'openjdk.zip'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $env:JAVA_SHA256); 	if ((Get-FileHash openjdk.zip -Algorithm sha256).Hash -ne $env:JAVA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	New-Item -ItemType Directory -Path C:\temp | Out-Null; 	Expand-Archive openjdk.zip -DestinationPath C:\temp; 	Move-Item -Path C:\temp\* -Destination $env:JAVA_HOME; 	Remove-Item C:\temp; 		Write-Host 'Removing ...'; 	Remove-Item openjdk.zip -Force; 		Write-Host 'Verifying install ...'; 	Write-Host '  javac --version'; javac --version; 	Write-Host '  java --version'; java --version; 		Write-Host 'Complete.'
# Fri, 11 Dec 2026 23:52:55 GMT
CMD ["jshell"]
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
	-	`sha256:ed61ab86dbed36bb6db237f7f8a7004d1eb004f1713434e2c905e92b772af803`  
		Last Modified: Fri, 11 Dec 2026 23:53:01 GMT  
		Size: 1.3 KB (1315 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:86a2f45c595d9800b36c049cc2d3b284446e6696ab6ad8cbd3fe66f5ba745518`  
		Last Modified: Fri, 11 Dec 2026 23:53:01 GMT  
		Size: 352.4 KB (352436 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0263172a9f96dadc3d47e35835dfdf578a55ac6a26a6186a4e9ecb850b1a1079`  
		Last Modified: Fri, 11 Dec 2026 23:53:01 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a396a126a9325a18ac8c8e37639d4fe02f89621c94299b6ee1ea789bb3425200`  
		Last Modified: Fri, 11 Dec 2026 23:53:01 GMT  
		Size: 291.9 KB (291939 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7f9f40e90bd326269c7df7b61dcbbc321ca28f795cdf4cb10f6402b34d432fa2`  
		Last Modified: Fri, 11 Dec 2026 23:52:59 GMT  
		Size: 1.3 KB (1322 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cbc376f436606735e7be690fb1a5425f121e6f20bd75fc98e2231a3e391d4164`  
		Last Modified: Fri, 11 Dec 2026 23:52:59 GMT  
		Size: 1.3 KB (1290 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8582d5c83fb47097c06ac10c855770b420e9791511f57fdaaf2900078f09fed6`  
		Last Modified: Fri, 11 Dec 2026 23:52:59 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:57e35c4889535fbc7b5db311e22cb2e5e59df6970c07292de49991eaaa420b00`  
		Last Modified: Fri, 11 Dec 2026 23:53:14 GMT  
		Size: 241.2 MB (241193936 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fba1a677c8e06932b53e723f7a8db80bc059888cf24eca0a861b17ba4bad3b31`  
		Last Modified: Fri, 11 Dec 2026 23:52:59 GMT  
		Size: 1.3 KB (1317 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
