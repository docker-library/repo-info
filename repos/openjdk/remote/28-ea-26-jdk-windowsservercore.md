## `openjdk:28-ea-26-jdk-windowsservercore`

```console
$ docker pull openjdk@sha256:57034ffd5ead2637f9668529e77bc47f9b6745a58abc6def82de022b806068ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.33828; amd64
	-	windows version 10.0.20348.5873; amd64

### `openjdk:28-ea-26-jdk-windowsservercore` - windows version 10.0.26100.33828; amd64

```console
$ docker pull openjdk@sha256:9a61a6655c9d862657f56d3cb49eea16eed0d5b30d6eead1731e2bd3f949acea
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 GB (2649046096 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dc9f20566b48a2312224f1d4af9479a83af2cdf311afc13d381df8a34f1d386b`
-	Default Command: `["jshell"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 11 Nov 2026 23:09:50 GMT
RUN Install update 10.0.26100.33828
# Mon, 30 Nov 2026 21:46:22 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Mon, 30 Nov 2026 21:46:47 GMT
RUN Write-Host 'Enabling TLS 1.2 (https://githubengineering.com/crypto-removal-notice/) ...'; 	$tls12RegBase = 'HKLM:\\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2'; 	if (Test-Path $tls12RegBase) { throw ('"{0}" already exists!' -f $tls12RegBase) }; 	New-Item -Path ('{0}/Client' -f $tls12RegBase) -Force; 	New-Item -Path ('{0}/Server' -f $tls12RegBase) -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	Write-Host 'Complete.'
# Mon, 30 Nov 2026 21:46:48 GMT
ENV JAVA_HOME=C:\openjdk-28
# Mon, 30 Nov 2026 21:46:53 GMT
RUN $newPath = ('{0}\bin;{1}' -f $env:JAVA_HOME, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	setx /M PATH $newPath; 	Write-Host 'Complete.'
# Mon, 30 Nov 2026 21:46:54 GMT
ENV JAVA_VERSION=28-ea+26
# Mon, 30 Nov 2026 21:46:54 GMT
ENV JAVA_URL=https://download.java.net/java/early_access/jdk28/26/GPL/openjdk-28-ea+26_windows-x64_bin.zip
# Mon, 30 Nov 2026 21:46:55 GMT
ENV JAVA_SHA256=ea4748c950c4d0d16bdb5044ab6a334f558c60ca19a479f6a761e261d7f6e147
# Mon, 30 Nov 2026 21:47:53 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JAVA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JAVA_URL -OutFile 'openjdk.zip'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $env:JAVA_SHA256); 	if ((Get-FileHash openjdk.zip -Algorithm sha256).Hash -ne $env:JAVA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	New-Item -ItemType Directory -Path C:\temp | Out-Null; 	Expand-Archive openjdk.zip -DestinationPath C:\temp; 	Move-Item -Path C:\temp\* -Destination $env:JAVA_HOME; 	Remove-Item C:\temp; 		Write-Host 'Removing ...'; 	Remove-Item openjdk.zip -Force; 		Write-Host 'Verifying install ...'; 	Write-Host '  javac --version'; javac --version; 	Write-Host '  java --version'; java --version; 		Write-Host 'Complete.'
# Mon, 30 Nov 2026 21:47:54 GMT
CMD ["jshell"]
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
	-	`sha256:8e1254715229de8797b1b85fb65f93765347c01bf54b161bf2594dee3f3445b8`  
		Last Modified: Mon, 30 Nov 2026 21:48:00 GMT  
		Size: 1.3 KB (1284 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2ebd4ffc30f5d05bb8b81e466a795fd3566a4d5ab50d2028877da01c96ab7698`  
		Last Modified: Mon, 30 Nov 2026 21:48:00 GMT  
		Size: 379.5 KB (379509 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:de29506baa27f4a415ae3189f5d1f7737c72fea42b8bd25d682bc3e5b7c9ae2f`  
		Last Modified: Mon, 30 Nov 2026 21:48:00 GMT  
		Size: 1.3 KB (1283 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:884077788fe98f507bcff75c1ecd3a5ff17e5bfd35f5562b01910135770f0ac5`  
		Last Modified: Mon, 30 Nov 2026 21:48:00 GMT  
		Size: 360.5 KB (360467 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:28842828c55e3ca8ce69b89fa5ea9d397561934dead6f0f8ebd579247bc5dc61`  
		Last Modified: Mon, 30 Nov 2026 21:47:58 GMT  
		Size: 1.3 KB (1259 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9df1977deb9468362fb7468fe855019245b3af630230274dae5306a4a4bb894d`  
		Last Modified: Mon, 30 Nov 2026 21:47:58 GMT  
		Size: 1.3 KB (1347 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c9ac68b1156805d2b88dd7debc2808cec40445eaf728aa342faaea1474bf2e3d`  
		Last Modified: Mon, 30 Nov 2026 21:47:58 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:081da2a3400f613f4909d2e7caf19d461ffd09dcc5ff38dc17a000ba3b667a76`  
		Last Modified: Mon, 30 Nov 2026 21:48:15 GMT  
		Size: 241.2 MB (241230674 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1b004cae3601577fd5d7e88b7676119c42dc702ebb6a592b6ae8e6d5f5096810`  
		Last Modified: Mon, 30 Nov 2026 21:47:58 GMT  
		Size: 1.3 KB (1260 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `openjdk:28-ea-26-jdk-windowsservercore` - windows version 10.0.20348.5873; amd64

```console
$ docker pull openjdk@sha256:a2549c00205ab4acac74610f847bfc676635cbcfde4bbb60d9ea4bc2fbf49cfa
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2488010290 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e1ef4cb21b4bb0a1d7fb861086c68ce020e662cc6fd00342a3c6d418b73c8b62`
-	Default Command: `["jshell"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Thu, 12 Nov 2026 02:40:01 GMT
RUN Install update 10.0.20348.5873
# Mon, 30 Nov 2026 21:47:54 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Mon, 30 Nov 2026 21:48:59 GMT
RUN Write-Host 'Enabling TLS 1.2 (https://githubengineering.com/crypto-removal-notice/) ...'; 	$tls12RegBase = 'HKLM:\\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2'; 	if (Test-Path $tls12RegBase) { throw ('"{0}" already exists!' -f $tls12RegBase) }; 	New-Item -Path ('{0}/Client' -f $tls12RegBase) -Force; 	New-Item -Path ('{0}/Server' -f $tls12RegBase) -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	Write-Host 'Complete.'
# Mon, 30 Nov 2026 21:49:01 GMT
ENV JAVA_HOME=C:\openjdk-28
# Mon, 30 Nov 2026 21:49:09 GMT
RUN $newPath = ('{0}\bin;{1}' -f $env:JAVA_HOME, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	setx /M PATH $newPath; 	Write-Host 'Complete.'
# Mon, 30 Nov 2026 21:49:10 GMT
ENV JAVA_VERSION=28-ea+26
# Mon, 30 Nov 2026 21:49:11 GMT
ENV JAVA_URL=https://download.java.net/java/early_access/jdk28/26/GPL/openjdk-28-ea+26_windows-x64_bin.zip
# Mon, 30 Nov 2026 21:49:13 GMT
ENV JAVA_SHA256=ea4748c950c4d0d16bdb5044ab6a334f558c60ca19a479f6a761e261d7f6e147
# Mon, 30 Nov 2026 21:51:15 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JAVA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JAVA_URL -OutFile 'openjdk.zip'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $env:JAVA_SHA256); 	if ((Get-FileHash openjdk.zip -Algorithm sha256).Hash -ne $env:JAVA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	New-Item -ItemType Directory -Path C:\temp | Out-Null; 	Expand-Archive openjdk.zip -DestinationPath C:\temp; 	Move-Item -Path C:\temp\* -Destination $env:JAVA_HOME; 	Remove-Item C:\temp; 		Write-Host 'Removing ...'; 	Remove-Item openjdk.zip -Force; 		Write-Host 'Verifying install ...'; 	Write-Host '  javac --version'; javac --version; 	Write-Host '  java --version'; java --version; 		Write-Host 'Complete.'
# Mon, 30 Nov 2026 21:51:16 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:3cc21a1b754848d23f00aa65cb94ec34c9a5dc6028b3aada42039c824738d02f`  
		Last Modified: Tue, 14 Oct 2025 18:58:34 GMT  
		Size: 1.5 GB (1489019076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:514cbd3dfae445158cf4fa5649b0749cf2aab51510ffee9cbb4a56b3d3adc7d4`  
		Last Modified: Fri, 13 Nov 2026 18:51:30 GMT  
		Size: 757.1 MB (757071602 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8acf81318b4f124bee5a6ae4070cf9c60ead4b0c7b4e83b2ba214524508b32aa`  
		Last Modified: Mon, 30 Nov 2026 21:51:31 GMT  
		Size: 1.3 KB (1333 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:851f1cf9637023a463e63e44a89dc62ea99d3ca4b55c5160a823c21f340dfb13`  
		Last Modified: Mon, 30 Nov 2026 21:51:31 GMT  
		Size: 362.0 KB (361986 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:000835169995339672184dff48f2bd64778d32e5228d6e9c430ea4e1e90be3ab`  
		Last Modified: Mon, 30 Nov 2026 21:51:31 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0ae211694b323b0cfc18c193062b1eb16eedc9f1162fb4658714aa827202d683`  
		Last Modified: Mon, 30 Nov 2026 21:51:31 GMT  
		Size: 339.3 KB (339306 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3ca667d9f5df763b7ff943d0d75a6c744f0dac2030907979e537e235f8662fdd`  
		Last Modified: Mon, 30 Nov 2026 21:51:29 GMT  
		Size: 1.3 KB (1330 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:936abad81a504d97c07c0058651eba1d9657fff5166db216ba17d90fe807fb29`  
		Last Modified: Mon, 30 Nov 2026 21:51:29 GMT  
		Size: 1.3 KB (1325 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bfa8f6bfcf496ec67996e39f2563e15fdd412e0429baa7361c674c719c50578b`  
		Last Modified: Mon, 30 Nov 2026 21:51:29 GMT  
		Size: 1.3 KB (1336 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:08bd46a7de60b3ec1326428056f51984d962333c7772238b51ed59a7782dc479`  
		Last Modified: Mon, 30 Nov 2026 21:51:46 GMT  
		Size: 241.2 MB (241210410 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4278973d3ea4bb9cbfedc8ae93a1013a06230532197cc343147a18e76d576883`  
		Last Modified: Mon, 30 Nov 2026 21:51:29 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
