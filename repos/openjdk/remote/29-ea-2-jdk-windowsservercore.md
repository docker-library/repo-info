## `openjdk:29-ea-2-jdk-windowsservercore`

```console
$ docker pull openjdk@sha256:7762e4c2cbe535666395ed8001ea33d680e0569b45cd456bad7522b3bdb40809
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34034; amd64
	-	windows version 10.0.20348.6019; amd64

### `openjdk:29-ea-2-jdk-windowsservercore` - windows version 10.0.26100.34034; amd64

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

### `openjdk:29-ea-2-jdk-windowsservercore` - windows version 10.0.20348.6019; amd64

```console
$ docker pull openjdk@sha256:eee90d444e6c0f6801e0aaa815aae11a14acc7f06cf3e9dc65c42419633abe10
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2503242509 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:14a85694921d881025a3ea38d2d1453ef35a4c4927e35100dc48ef1e3c1d6c48`
-	Default Command: `["jshell"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Fri, 11 Dec 2026 23:54:31 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 23:55:44 GMT
RUN Write-Host 'Enabling TLS 1.2 (https://githubengineering.com/crypto-removal-notice/) ...'; 	$tls12RegBase = 'HKLM:\\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2'; 	if (Test-Path $tls12RegBase) { throw ('"{0}" already exists!' -f $tls12RegBase) }; 	New-Item -Path ('{0}/Client' -f $tls12RegBase) -Force; 	New-Item -Path ('{0}/Server' -f $tls12RegBase) -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	Write-Host 'Complete.'
# Fri, 11 Dec 2026 23:55:45 GMT
ENV JAVA_HOME=C:\openjdk-29
# Fri, 11 Dec 2026 23:55:51 GMT
RUN $newPath = ('{0}\bin;{1}' -f $env:JAVA_HOME, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	setx /M PATH $newPath; 	Write-Host 'Complete.'
# Fri, 11 Dec 2026 23:55:52 GMT
ENV JAVA_VERSION=29-ea+2
# Fri, 11 Dec 2026 23:55:53 GMT
ENV JAVA_URL=https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_windows-x64_bin.zip
# Fri, 11 Dec 2026 23:55:54 GMT
ENV JAVA_SHA256=7c0611f4248c348fae683ccd9fc0caa1a472c80f749e535da3a6572290941fca
# Fri, 11 Dec 2026 23:56:23 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JAVA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JAVA_URL -OutFile 'openjdk.zip'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $env:JAVA_SHA256); 	if ((Get-FileHash openjdk.zip -Algorithm sha256).Hash -ne $env:JAVA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	New-Item -ItemType Directory -Path C:\temp | Out-Null; 	Expand-Archive openjdk.zip -DestinationPath C:\temp; 	Move-Item -Path C:\temp\* -Destination $env:JAVA_HOME; 	Remove-Item C:\temp; 		Write-Host 'Removing ...'; 	Remove-Item openjdk.zip -Force; 		Write-Host 'Verifying install ...'; 	Write-Host '  javac --version'; javac --version; 	Write-Host '  java --version'; java --version; 		Write-Host 'Complete.'
# Fri, 11 Dec 2026 23:56:24 GMT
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
	-	`sha256:36391b17f902718b9fef6973dbbe68c895455bc42853d969b06872aeaf06e356`  
		Last Modified: Fri, 11 Dec 2026 23:56:30 GMT  
		Size: 1.3 KB (1318 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5dd575cbb1f4109000182da89783969835e1f1ffa3e5ab8876bf25db25525247`  
		Last Modified: Fri, 11 Dec 2026 23:56:30 GMT  
		Size: 352.4 KB (352432 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:da13e8823651ce153a35a10ada81ea5e1ade90523a53a6058f8a8cb955449a46`  
		Last Modified: Fri, 11 Dec 2026 23:56:30 GMT  
		Size: 1.3 KB (1325 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3ebb7afe892b636f1ad27cbd552c6428c13f3f6af85f8b6854f196cd5b6ec2bc`  
		Last Modified: Fri, 11 Dec 2026 23:56:31 GMT  
		Size: 292.1 KB (292122 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:735066c3e5b676e59fd0caccdf0824898bd09c9349da98269cdd7664ad877cb2`  
		Last Modified: Fri, 11 Dec 2026 23:56:29 GMT  
		Size: 1.3 KB (1316 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f67a198115b8ea8540b7ba7b86ca134f581a69997777025d03b809b9fbcb65a3`  
		Last Modified: Fri, 11 Dec 2026 23:56:29 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d8d9077c85836873824d6ba208ee04668a2ac1cef1a33e09c6766b5e2b214100`  
		Last Modified: Fri, 11 Dec 2026 23:56:28 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6e7ad3d0c0f33b5cb63856ae60c03fda5b2cc305102ce7cada473ee76acb008b`  
		Last Modified: Fri, 11 Dec 2026 23:56:45 GMT  
		Size: 241.2 MB (241227228 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f7ca4fd20ecf05e05562548556a1837a90fdec0f47f8790f393039bde5763189`  
		Last Modified: Fri, 11 Dec 2026 23:56:28 GMT  
		Size: 1.3 KB (1289 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
