## `mongo:8-windowsservercore-ltsc2022`

```console
$ docker pull mongo@sha256:bcb2d19e31d31fc772fd16ffbf824339837b737578a8be61b645836e14097d8a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `mongo:8-windowsservercore-ltsc2022` - windows version 10.0.20348.6019; amd64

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
