## `openjdk:28-ea-29-jdk-windowsservercore`

```console
$ docker pull openjdk@sha256:a870dc691234ce1e5206edfad947380191e2e274b9a7eeacb251f17009745658
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34034; amd64
	-	windows version 10.0.20348.6019; amd64

### `openjdk:28-ea-29-jdk-windowsservercore` - windows version 10.0.26100.34034; amd64

```console
$ docker pull openjdk@sha256:924b5a548ebac627ebda9e74b2e001ae55cbdb719a23da54a1fb0dce0bdafcfe
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 GB (2659928033 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:08b09fa413b566b975f7a085d9abe2edf4129f9e48c1f0d600779ddf3ded5081`
-	Default Command: `["jshell"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 09 Dec 2026 20:38:12 GMT
RUN Install update 10.0.26100.34034
# Fri, 18 Dec 2026 22:34:26 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 18 Dec 2026 22:35:25 GMT
RUN Write-Host 'Enabling TLS 1.2 (https://githubengineering.com/crypto-removal-notice/) ...'; 	$tls12RegBase = 'HKLM:\\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2'; 	if (Test-Path $tls12RegBase) { throw ('"{0}" already exists!' -f $tls12RegBase) }; 	New-Item -Path ('{0}/Client' -f $tls12RegBase) -Force; 	New-Item -Path ('{0}/Server' -f $tls12RegBase) -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	Write-Host 'Complete.'
# Fri, 18 Dec 2026 22:35:25 GMT
ENV JAVA_HOME=C:\openjdk-28
# Fri, 18 Dec 2026 22:35:34 GMT
RUN $newPath = ('{0}\bin;{1}' -f $env:JAVA_HOME, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	setx /M PATH $newPath; 	Write-Host 'Complete.'
# Fri, 18 Dec 2026 22:35:36 GMT
ENV JAVA_VERSION=28-ea+29
# Fri, 18 Dec 2026 22:35:37 GMT
ENV JAVA_URL=https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_windows-x64_bin.zip
# Fri, 18 Dec 2026 22:35:38 GMT
ENV JAVA_SHA256=afac71b122dbe4b2ae9f98643c5521af334e4652902bdb2a8b026e48a2f2ac07
# Fri, 18 Dec 2026 22:37:06 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JAVA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JAVA_URL -OutFile 'openjdk.zip'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $env:JAVA_SHA256); 	if ((Get-FileHash openjdk.zip -Algorithm sha256).Hash -ne $env:JAVA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	New-Item -ItemType Directory -Path C:\temp | Out-Null; 	Expand-Archive openjdk.zip -DestinationPath C:\temp; 	Move-Item -Path C:\temp\* -Destination $env:JAVA_HOME; 	Remove-Item C:\temp; 		Write-Host 'Removing ...'; 	Remove-Item openjdk.zip -Force; 		Write-Host 'Verifying install ...'; 	Write-Host '  javac --version'; javac --version; 	Write-Host '  java --version'; java --version; 		Write-Host 'Complete.'
# Fri, 18 Dec 2026 22:37:07 GMT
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
	-	`sha256:20aa535f81c30d467b3a3beb1f501d0b4b735532c1f5297ccc26dc529cb1ec68`  
		Last Modified: Fri, 18 Dec 2026 22:37:13 GMT  
		Size: 1.3 KB (1303 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6747c423398d93434969fd1094a74b1cc7d8ea68e590a3bec3da62ba61bec624`  
		Last Modified: Fri, 18 Dec 2026 22:37:14 GMT  
		Size: 380.3 KB (380331 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:36e4da5b26ead7f7111c65befc57deeb4bcea4db3d5de261650dedb0b7add84b`  
		Last Modified: Fri, 18 Dec 2026 22:37:13 GMT  
		Size: 1.3 KB (1258 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:66e70af1c988f07d69f67050be33034df2951982170ed466a64dff73b0cd98cb`  
		Last Modified: Fri, 18 Dec 2026 22:37:13 GMT  
		Size: 367.1 KB (367113 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9f51a0e782713bc2f1158f62cc337118e04dc940a258b557b26eafcf6ab36b85`  
		Last Modified: Fri, 18 Dec 2026 22:37:12 GMT  
		Size: 1.3 KB (1280 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c67860041cfd832396328d57b8d97c601b11299b0688b25096c6222b869de6fd`  
		Last Modified: Fri, 18 Dec 2026 22:37:12 GMT  
		Size: 1.3 KB (1309 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:119a0062cc88b8a1ac7471365a875d11780948e07eb1c23506c3fd2f6eb52d27`  
		Last Modified: Fri, 18 Dec 2026 22:37:12 GMT  
		Size: 1.3 KB (1291 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:299ace1de58032bec0d3536ee0d966060d38fd65ebb4731e10b8db7da8e6b536`  
		Last Modified: Fri, 18 Dec 2026 22:37:28 GMT  
		Size: 241.3 MB (241303679 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:df0d8cec4f4295c78e699188ebef93ca17801f027c5308236c298890e11ec7c6`  
		Last Modified: Fri, 18 Dec 2026 22:37:12 GMT  
		Size: 1.3 KB (1261 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `openjdk:28-ea-29-jdk-windowsservercore` - windows version 10.0.20348.6019; amd64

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
