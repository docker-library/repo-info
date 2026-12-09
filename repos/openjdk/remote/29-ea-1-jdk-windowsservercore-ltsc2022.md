## `openjdk:29-ea-1-jdk-windowsservercore-ltsc2022`

```console
$ docker pull openjdk@sha256:c90688bfb799f4eec17a179cc1a504447bbd9fd1a6a8ad78ea93baadad5d8376
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6016; amd64

### `openjdk:29-ea-1-jdk-windowsservercore-ltsc2022` - windows version 10.0.20348.6016; amd64

```console
$ docker pull openjdk@sha256:12bc7d76e453649aa2a6d9b8e7db6950087eb041a77ccd9b5eab29b6bf49a6ca
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2503254709 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:08ad22cf0b2b58696ee49ec30c91ec62b8c49e414844232803c5ecc9d8b0749d`
-	Default Command: `["jshell"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Mon, 07 Dec 2026 01:50:05 GMT
RUN Install update 10.0.20348.6016
# Tue, 08 Dec 2026 22:08:47 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 22:27:35 GMT
RUN Write-Host 'Enabling TLS 1.2 (https://githubengineering.com/crypto-removal-notice/) ...'; 	$tls12RegBase = 'HKLM:\\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2'; 	if (Test-Path $tls12RegBase) { throw ('"{0}" already exists!' -f $tls12RegBase) }; 	New-Item -Path ('{0}/Client' -f $tls12RegBase) -Force; 	New-Item -Path ('{0}/Server' -f $tls12RegBase) -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Client' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'DisabledByDefault' -PropertyType DWORD -Value 0 -Force; 	New-ItemProperty -Path ('{0}/Server' -f $tls12RegBase) -Name 'Enabled' -PropertyType DWORD -Value 1 -Force; 	Write-Host 'Complete.'
# Tue, 08 Dec 2026 22:27:35 GMT
ENV JAVA_HOME=C:\openjdk-29
# Tue, 08 Dec 2026 22:27:41 GMT
RUN $newPath = ('{0}\bin;{1}' -f $env:JAVA_HOME, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	setx /M PATH $newPath; 	Write-Host 'Complete.'
# Tue, 08 Dec 2026 22:27:41 GMT
ENV JAVA_VERSION=29-ea+1
# Tue, 08 Dec 2026 22:27:42 GMT
ENV JAVA_URL=https://download.java.net/java/early_access/jdk29/1/GPL/openjdk-29-ea+1_windows-x64_bin.zip
# Tue, 08 Dec 2026 22:27:43 GMT
ENV JAVA_SHA256=b251b41282eefe9f7634a229a96416a186d0aec4049a6ea868ef970eb3df57bc
# Tue, 08 Dec 2026 22:28:09 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JAVA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JAVA_URL -OutFile 'openjdk.zip'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $env:JAVA_SHA256); 	if ((Get-FileHash openjdk.zip -Algorithm sha256).Hash -ne $env:JAVA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	New-Item -ItemType Directory -Path C:\temp | Out-Null; 	Expand-Archive openjdk.zip -DestinationPath C:\temp; 	Move-Item -Path C:\temp\* -Destination $env:JAVA_HOME; 	Remove-Item C:\temp; 		Write-Host 'Removing ...'; 	Remove-Item openjdk.zip -Force; 		Write-Host 'Verifying install ...'; 	Write-Host '  javac --version'; javac --version; 	Write-Host '  java --version'; java --version; 		Write-Host 'Complete.'
# Tue, 08 Dec 2026 22:28:10 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:3cc21a1b754848d23f00aa65cb94ec34c9a5dc6028b3aada42039c824738d02f`  
		Last Modified: Tue, 14 Oct 2025 18:58:34 GMT  
		Size: 1.5 GB (1489019076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:59e1b28cb235d4a139933672e8845aaf1a3eb04e08fee3883654c068e747aff4`  
		Last Modified: Tue, 08 Dec 2026 18:20:08 GMT  
		Size: 772.3 MB (772258968 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f858d698ec269e8d8cb6d5f79a1b131c634098d830f642f45aa112e5fdeedaa5`  
		Last Modified: Tue, 08 Dec 2026 22:11:24 GMT  
		Size: 1.3 KB (1315 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b1b5dea43af42485a9c8792be0819369b1131710d01cf2e979f3629effc9b1dc`  
		Last Modified: Tue, 08 Dec 2026 22:28:17 GMT  
		Size: 351.3 KB (351307 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:43921a47c5898f195f16350ce78788547e437e8165f05f5721dda688eaba9fae`  
		Last Modified: Tue, 08 Dec 2026 22:28:17 GMT  
		Size: 1.3 KB (1327 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:56662d45e8bfefe704fd3534bd10ced3a8fdb2c8904c4b88757dade61f84196b`  
		Last Modified: Tue, 08 Dec 2026 22:28:17 GMT  
		Size: 325.9 KB (325860 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6bcf4e33a8a478f5150eb7bb19715e8dd87da54c118e32736ec6b5bcc3037a11`  
		Last Modified: Tue, 08 Dec 2026 22:28:15 GMT  
		Size: 1.3 KB (1333 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bf0a90a2595180aafccad70a8f68f4c31de43335bafbd0f6f751a16d519f6189`  
		Last Modified: Tue, 08 Dec 2026 22:28:15 GMT  
		Size: 1.3 KB (1286 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ce8bc9e9dc5f1284c5b5114c4707c82fccdd08a0e3eb9afb0f1d412287084c58`  
		Last Modified: Tue, 08 Dec 2026 22:28:15 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8f975e06b290b09ec7ec3066b187919bc20c42b13a58d3efcfd52e0476664b88`  
		Last Modified: Tue, 08 Dec 2026 22:28:30 GMT  
		Size: 241.3 MB (241291593 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d8ed6c21454bf97861e5e6bab5946316ed27fa29aadc753667ce461130e298b5`  
		Last Modified: Tue, 08 Dec 2026 22:28:15 GMT  
		Size: 1.3 KB (1325 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
