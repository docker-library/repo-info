## `mongo:8-windowsservercore`

```console
$ docker pull mongo@sha256:3a988d037ea6ddf9493a2f61e0086b4abde9ec9a6d1d3d9c584b508b8429b6cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34034; amd64
	-	windows version 10.0.20348.6019; amd64

### `mongo:8-windowsservercore` - windows version 10.0.26100.34034; amd64

```console
$ docker pull mongo@sha256:1ddd5b32ff51305c96bba38cc7d53a28cd55931e73e733155df787e6065f991f
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 GB (3342605400 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1796a0d2813c450b358ce4d396cbc0ef7394b48af9a4b2d30390d13dbff25718`
-	Default Command: `["mongod","--bind_ip_all"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 09 Dec 2026 20:38:12 GMT
RUN Install update 10.0.26100.34034
# Fri, 11 Dec 2026 00:43:12 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop';]
# Fri, 11 Dec 2026 00:45:18 GMT
ENV MONGO_VERSION=8.3.18
# Fri, 11 Dec 2026 00:45:19 GMT
ENV MONGO_DOWNLOAD_URL=https://fastdl.mongodb.org/windows/mongodb-windows-x86_64-8.3.18-signed.msi
# Fri, 11 Dec 2026 00:45:19 GMT
ENV MONGO_DOWNLOAD_SHA256=ebaad3296c707d58e7cfc9a17ca9bb730827a8fbf5158b4118e9998f97e17300
# Fri, 11 Dec 2026 00:47:17 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:MONGO_DOWNLOAD_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	(New-Object System.Net.WebClient).DownloadFile($env:MONGO_DOWNLOAD_URL, 'mongo.msi'); 		if ($env:MONGO_DOWNLOAD_SHA256) { 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:MONGO_DOWNLOAD_SHA256); 		if ((Get-FileHash mongo.msi -Algorithm sha256).Hash -ne $env:MONGO_DOWNLOAD_SHA256) { 			Write-Host 'FAILED!'; 			exit 1; 		}; 	}; 		Write-Host 'Installing ...'; 	Start-Process msiexec -Wait 		-ArgumentList @( 			'/i', 			'mongo.msi', 			'/quiet', 			'/qn', 			'/l*v', 'install.log', 			'INSTALLLOCATION=C:\mongodb', 			'ADDLOCAL=MiscellaneousTools,Router,ServerNoService' 		); 	if (-Not (Test-Path C:\mongodb\bin\mongod.exe -PathType Leaf)) { 		Write-Host 'Installer failed!'; 		Get-Content install.log; 		exit 1; 	}; 	Remove-Item install.log; 		$env:PATH = 'C:\mongodb\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ...'; 	Write-Host '  mongod --version'; mongod --version; 		Write-Host 'Removing ...'; 	Remove-Item C:\windows\installer\*.msi -Force; 	Remove-Item mongo.msi -Force; 		Write-Host 'Complete.';
# Fri, 11 Dec 2026 00:47:17 GMT
VOLUME [C:\data\db C:\data\configdb]
# Fri, 11 Dec 2026 00:47:18 GMT
EXPOSE 27017
# Fri, 11 Dec 2026 00:47:19 GMT
CMD ["mongod" "--bind_ip_all"]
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
	-	`sha256:a16e77fa1bbf52f9a49c50290f970cd7f22231c8f77b5b1a911bd17583f9a352`  
		Last Modified: Fri, 11 Dec 2026 00:45:03 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d503fb5e8400ab899caf0714da3b231dc961881063e7cd759d59e51a79cc512d`  
		Last Modified: Fri, 11 Dec 2026 00:47:27 GMT  
		Size: 1.3 KB (1303 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:18403a7f774579cbbad524113cc2259e1c5a7e75dd781daa83f9fcb74aabf782`  
		Last Modified: Fri, 11 Dec 2026 00:47:27 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9b03d22f83c0e605f010783e40e7860c6346631a6a033f98c6a47875302dc755`  
		Last Modified: Fri, 11 Dec 2026 00:47:25 GMT  
		Size: 1.3 KB (1264 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:519829ee8b00361a8875b6056ef3e47ea5e2f664ffa8805e03cdeee23b9313b8`  
		Last Modified: Fri, 11 Dec 2026 00:48:32 GMT  
		Size: 924.7 MB (924727225 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4d0ca2943388d6f8ec163a295dea04fb828e2209d1f96aea3c2caaab31d6b864`  
		Last Modified: Fri, 11 Dec 2026 00:47:25 GMT  
		Size: 1.3 KB (1258 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1d3904b2851d0614ca72d97b2c86a69141ab868bab3b06cf14c5141124800ce9`  
		Last Modified: Fri, 11 Dec 2026 00:47:25 GMT  
		Size: 1.3 KB (1286 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f3a4964e774c1aad87be9976f9e810bb7c724c0a25a78e8a9e207b37696c7fe3`  
		Last Modified: Fri, 11 Dec 2026 00:47:25 GMT  
		Size: 1.3 KB (1282 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `mongo:8-windowsservercore` - windows version 10.0.20348.6019; amd64

```console
$ docker pull mongo@sha256:76a925a5f8960a31b2e8097f4ae96a52df1b6feade7fe0c2f0c7df32cef344ca
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 GB (3186067981 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a2d697b38a5b5b4332699c6f0bdb0d6611ca9637031747694714421d1baec2ea`
-	Default Command: `["mongod","--bind_ip_all"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Fri, 11 Dec 2026 00:56:37 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop';]
# Fri, 11 Dec 2026 00:58:47 GMT
ENV MONGO_VERSION=8.3.18
# Fri, 11 Dec 2026 00:58:48 GMT
ENV MONGO_DOWNLOAD_URL=https://fastdl.mongodb.org/windows/mongodb-windows-x86_64-8.3.18-signed.msi
# Fri, 11 Dec 2026 00:58:48 GMT
ENV MONGO_DOWNLOAD_SHA256=ebaad3296c707d58e7cfc9a17ca9bb730827a8fbf5158b4118e9998f97e17300
# Fri, 11 Dec 2026 01:00:21 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:MONGO_DOWNLOAD_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	(New-Object System.Net.WebClient).DownloadFile($env:MONGO_DOWNLOAD_URL, 'mongo.msi'); 		if ($env:MONGO_DOWNLOAD_SHA256) { 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:MONGO_DOWNLOAD_SHA256); 		if ((Get-FileHash mongo.msi -Algorithm sha256).Hash -ne $env:MONGO_DOWNLOAD_SHA256) { 			Write-Host 'FAILED!'; 			exit 1; 		}; 	}; 		Write-Host 'Installing ...'; 	Start-Process msiexec -Wait 		-ArgumentList @( 			'/i', 			'mongo.msi', 			'/quiet', 			'/qn', 			'/l*v', 'install.log', 			'INSTALLLOCATION=C:\mongodb', 			'ADDLOCAL=MiscellaneousTools,Router,ServerNoService' 		); 	if (-Not (Test-Path C:\mongodb\bin\mongod.exe -PathType Leaf)) { 		Write-Host 'Installer failed!'; 		Get-Content install.log; 		exit 1; 	}; 	Remove-Item install.log; 		$env:PATH = 'C:\mongodb\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ...'; 	Write-Host '  mongod --version'; mongod --version; 		Write-Host 'Removing ...'; 	Remove-Item C:\windows\installer\*.msi -Force; 	Remove-Item mongo.msi -Force; 		Write-Host 'Complete.';
# Fri, 11 Dec 2026 01:00:23 GMT
VOLUME [C:\data\db C:\data\configdb]
# Fri, 11 Dec 2026 01:00:24 GMT
EXPOSE 27017
# Fri, 11 Dec 2026 01:00:24 GMT
CMD ["mongod" "--bind_ip_all"]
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
	-	`sha256:d58ccd7e8f8ff4f962c1c99f0ccf85d07e4a80988e1646fca840345828a5300c`  
		Last Modified: Fri, 11 Dec 2026 00:58:31 GMT  
		Size: 1.3 KB (1336 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:657f8b4b71d84d4311a7102ab5ed3b573473fc88e14452824220350d18da48f4`  
		Last Modified: Fri, 11 Dec 2026 01:00:32 GMT  
		Size: 1.3 KB (1331 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4c0ab0b7945d96241d9c5bf92da1bf2e23aaeefe5e48ba376ca0d77b521727c2`  
		Last Modified: Fri, 11 Dec 2026 01:00:32 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b2bd4b8ff50161521121b1e9c923986cc53c2d21366f816a77952975c9d8ec1f`  
		Last Modified: Fri, 11 Dec 2026 01:00:30 GMT  
		Size: 1.3 KB (1344 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ac0a9f87e39cdf6a1af019ea0b36a103943fa600e8b330eee32d1b0da1fe2dcf`  
		Last Modified: Fri, 11 Dec 2026 01:01:38 GMT  
		Size: 924.7 MB (924695905 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:705c62506a163ae3ad3113d0495804bc59b380a68fb1ee8eae4d6e60c0222960`  
		Last Modified: Fri, 11 Dec 2026 01:00:30 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b1e3816589116affc1a373bc92e78b06481bc176ef2f85a4993fd6f286824d8b`  
		Last Modified: Fri, 11 Dec 2026 01:00:30 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e06edea81dab0c5bb6c876f1872ee8dac25123ce3e81507c11475f339af9d2fd`  
		Last Modified: Fri, 11 Dec 2026 01:00:30 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
