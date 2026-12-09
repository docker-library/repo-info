## `mongo:9-windowsservercore-ltsc2022`

```console
$ docker pull mongo@sha256:b80f85373a1dee6b94e80acdf98b5d49f29429bf0d206960a04a8a578376e3d0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6016; amd64

### `mongo:9-windowsservercore-ltsc2022` - windows version 10.0.20348.6016; amd64

```console
$ docker pull mongo@sha256:278fb5cbec1e0e36c6fb888cfa079bc16cccaeffebad0e47dc0194bfbdf11148
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 GB (3263170040 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8e95d9b8d97ad4846df3f50964a7add2f7042557b3e15f4e120d9c5e7ce78bd6`
-	Default Command: `["mongod","--bind_ip_all"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Mon, 07 Dec 2026 01:50:05 GMT
RUN Install update 10.0.20348.6016
# Tue, 08 Dec 2026 22:20:42 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop';]
# Tue, 08 Dec 2026 22:23:03 GMT
ENV MONGO_VERSION=9.0.9
# Tue, 08 Dec 2026 22:23:04 GMT
ENV MONGO_DOWNLOAD_URL=https://fastdl.mongodb.org/windows/mongodb-windows-x86_64-9.0.9-signed.msi
# Tue, 08 Dec 2026 22:23:04 GMT
ENV MONGO_DOWNLOAD_SHA256=0400f920eb5ef3c187cc9ba8a95680049c4b97de8a03bc8673c435db3128da4e
# Tue, 08 Dec 2026 22:25:02 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:MONGO_DOWNLOAD_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	(New-Object System.Net.WebClient).DownloadFile($env:MONGO_DOWNLOAD_URL, 'mongo.msi'); 		if ($env:MONGO_DOWNLOAD_SHA256) { 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:MONGO_DOWNLOAD_SHA256); 		if ((Get-FileHash mongo.msi -Algorithm sha256).Hash -ne $env:MONGO_DOWNLOAD_SHA256) { 			Write-Host 'FAILED!'; 			exit 1; 		}; 	}; 		Write-Host 'Installing ...'; 	Start-Process msiexec -Wait 		-ArgumentList @( 			'/i', 			'mongo.msi', 			'/quiet', 			'/qn', 			'/l*v', 'install.log', 			'INSTALLLOCATION=C:\mongodb', 			'ADDLOCAL=MiscellaneousTools,Router,ServerNoService' 		); 	if (-Not (Test-Path C:\mongodb\bin\mongod.exe -PathType Leaf)) { 		Write-Host 'Installer failed!'; 		Get-Content install.log; 		exit 1; 	}; 	Remove-Item install.log; 		$env:PATH = 'C:\mongodb\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ...'; 	Write-Host '  mongod --version'; mongod --version; 		Write-Host 'Removing ...'; 	Remove-Item C:\windows\installer\*.msi -Force; 	Remove-Item mongo.msi -Force; 		Write-Host 'Complete.';
# Tue, 08 Dec 2026 22:25:03 GMT
VOLUME [C:\data\db C:\data\configdb]
# Tue, 08 Dec 2026 22:25:04 GMT
EXPOSE 27017
# Tue, 08 Dec 2026 22:25:04 GMT
CMD ["mongod" "--bind_ip_all"]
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
	-	`sha256:24c6f61a33c072677f33e6ffbbcca2b3e7ba203ed905a4584595810992ebf884`  
		Last Modified: Tue, 08 Dec 2026 22:22:44 GMT  
		Size: 1.3 KB (1323 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d9e38cb61d358e0beddf68c01b6b54a30df0b22324083a2575b215acaed45bf5`  
		Last Modified: Tue, 08 Dec 2026 22:25:22 GMT  
		Size: 1.3 KB (1320 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0d148c0e4fe93f103fc4dacc9f6d72c50aa867aa676c50cbdb7adce203841759`  
		Last Modified: Tue, 08 Dec 2026 22:25:22 GMT  
		Size: 1.3 KB (1317 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a6b2bbc5641741125170cac92bce1b61de9c7559037a7a5abcc93d2c00899982`  
		Last Modified: Tue, 08 Dec 2026 22:25:20 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ab0b17290d78458aad7e0384794eaff6f248278865fe0871a722bbe1f81de023`  
		Last Modified: Tue, 08 Dec 2026 22:26:41 GMT  
		Size: 1.0 GB (1001882741 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:97d4840213d89beb7134a3a9a6338634cfa3ef28c7ea50a832660722166754f4`  
		Last Modified: Tue, 08 Dec 2026 22:25:20 GMT  
		Size: 1.3 KB (1325 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:10dd09923bebd8a9dcec93f13a21a85994779bafa09e3551c83e5fc758b6e02c`  
		Last Modified: Tue, 08 Dec 2026 22:25:20 GMT  
		Size: 1.3 KB (1317 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bb851fcd62e71140b79994aba98ee29a1cfbd5544e2c593e1d3bee18f7cb1910`  
		Last Modified: Tue, 08 Dec 2026 22:25:20 GMT  
		Size: 1.3 KB (1334 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
