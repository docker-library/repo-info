## `openjdk:28-ea-26-jdk-windowsservercore-ltsc2025`

```console
$ docker pull openjdk@sha256:e2fb3e92b562486376b52b123312e6c70b583bf406f987dcc5a3a8ae5ecf0db3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.33828; amd64

### `openjdk:28-ea-26-jdk-windowsservercore-ltsc2025` - windows version 10.0.26100.33828; amd64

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
