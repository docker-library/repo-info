## `openjdk:28-ea-29-jdk-windowsservercore-ltsc2022`

```console
$ docker pull openjdk@sha256:5db2a688eca64f2a63dfd9062f236a3d6161013ef5e65387a3453f726b2d9eac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `openjdk:28-ea-29-jdk-windowsservercore-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull openjdk@sha256:bab209a11704da90f0c6b211e91e5e88ac22ef2dfb9a0f1116ab92a58e641688
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2503289009 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:21db7ddcdd1d1f32e9b4298c92cc1899d8556ffaf163f8f6275a179c7d684deb`
-	Default Command: `["jshell"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Fri, 18 Dec 2026 22:34:46 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 18 Dec 2026 22:36:01 GMT
RUN Write-Host 'Enabling TLS 1.2 (https://githubengineering.com/crypto-removal-notice/) ...'; 	$tls12RegBase = 'HKLM:\\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2'; 	if (Test-Path $tls12RegBase) { throw ('"{0}" already exists!' -f $tls12RegBase) }; 	New-Item -Path ('{0}/Client' -f $tls12RegBase) -Force; 	New-Item -Path ('{0}/Server' -f $tls12RegBase) -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	Write-Host 'Complete.'
# Fri, 18 Dec 2026 22:36:02 GMT
ENV JAVA_HOME=C:\openjdk-28
# Fri, 18 Dec 2026 22:36:11 GMT
RUN $newPath = ('{0}\bin;{1}' -f $env:JAVA_HOME, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	setx /M PATH $newPath; 	Write-Host 'Complete.'
# Fri, 18 Dec 2026 22:36:12 GMT
ENV JAVA_VERSION=28-ea+29
# Fri, 18 Dec 2026 22:36:13 GMT
ENV JAVA_URL=https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_windows-x64_bin.zip
# Fri, 18 Dec 2026 22:36:14 GMT
ENV JAVA_SHA256=afac71b122dbe4b2ae9f98643c5521af334e4652902bdb2a8b026e48a2f2ac07
# Fri, 18 Dec 2026 22:38:05 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JAVA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JAVA_URL -OutFile 'openjdk.zip'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $env:JAVA_SHA256); 	if ((Get-FileHash openjdk.zip -Algorithm sha256).Hash -ne $env:JAVA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	New-Item -ItemType Directory -Path C:\temp | Out-Null; 	Expand-Archive openjdk.zip -DestinationPath C:\temp; 	Move-Item -Path C:\temp\* -Destination $env:JAVA_HOME; 	Remove-Item C:\temp; 		Write-Host 'Removing ...'; 	Remove-Item openjdk.zip -Force; 		Write-Host 'Verifying install ...'; 	Write-Host '  javac --version'; javac --version; 	Write-Host '  java --version'; java --version; 		Write-Host 'Complete.'
# Fri, 18 Dec 2026 22:38:07 GMT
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
	-	`sha256:fa0d5ba6d790914d40d49a28e910023d938cccc6520ea439fb590f2479c05b19`  
		Last Modified: Fri, 18 Dec 2026 22:38:16 GMT  
		Size: 1.3 KB (1340 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:03fd4207b595005b314767f298e7303b7ecb9509c6c9f666c465074ac36598c5`  
		Last Modified: Fri, 18 Dec 2026 22:38:16 GMT  
		Size: 365.1 KB (365128 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a61a4ba98eb15b62fc4d22cb9160c879605d95871fdc3e16d5f85d0d967fb86b`  
		Last Modified: Fri, 18 Dec 2026 22:38:16 GMT  
		Size: 1.3 KB (1291 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b76ccac6a43ee8edb5a3ebe886124c230766ac01660ee1e4f6bb24969c36643b`  
		Last Modified: Fri, 18 Dec 2026 22:38:16 GMT  
		Size: 305.5 KB (305511 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a6b88715c8cf2506ac6dedcd89d08d071fa846f2fab5ed3a50c756ec93b5ab0e`  
		Last Modified: Fri, 18 Dec 2026 22:38:14 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bc00decf2c9c72a2d447858d9e535d82d4861f0b2d1cb4f6d1ad6cfb3cbfab3f`  
		Last Modified: Fri, 18 Dec 2026 22:38:14 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:91adf10caa9605b4719924cb20ff4587c9276912335cdd5f239015b536fe4b8f`  
		Last Modified: Fri, 18 Dec 2026 22:38:14 GMT  
		Size: 1.3 KB (1328 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ebdc323e92892dace79c9b1de1350f2cd07c3381f8a25cca18156742157696fb`  
		Last Modified: Fri, 18 Dec 2026 22:38:30 GMT  
		Size: 241.2 MB (241247642 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:987d3875f9bc5cca097b82f337329773083c97656c1d07c34d4816273b960f13`  
		Last Modified: Fri, 18 Dec 2026 22:38:14 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
