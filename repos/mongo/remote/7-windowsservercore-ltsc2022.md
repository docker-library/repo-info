## `mongo:7-windowsservercore-ltsc2022`

```console
$ docker pull mongo@sha256:3a1ee530a1a482ee6c540653df3c57187f3d7e1c8e738a3bd006f91ab46ff739
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `mongo:7-windowsservercore-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull mongo@sha256:0b6ac8afb183dd74e36c95726d44f1106f6825e8c0831420efa8aecd27792349
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.9 GB (2890128174 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:87ee13a5f3c137a6553d79046bd72f69d7278f1b549b2a96ce2d1856794565f2`
-	Default Command: `["mongod","--bind_ip_all"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Fri, 11 Dec 2026 00:58:25 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop';]
# Fri, 11 Dec 2026 01:00:35 GMT
ENV MONGO_VERSION=7.0.50
# Fri, 11 Dec 2026 01:00:35 GMT
ENV MONGO_DOWNLOAD_URL=https://fastdl.mongodb.org/windows/mongodb-windows-x86_64-7.0.50-signed.msi
# Fri, 11 Dec 2026 01:00:37 GMT
ENV MONGO_DOWNLOAD_SHA256=e5ceb204396fa4008eb5814c11e9864b2818dd4ea68b7bba7d985d1cd602a057
# Fri, 11 Dec 2026 01:01:42 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:MONGO_DOWNLOAD_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	(New-Object System.Net.WebClient).DownloadFile($env:MONGO_DOWNLOAD_URL, 'mongo.msi'); 		if ($env:MONGO_DOWNLOAD_SHA256) { 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:MONGO_DOWNLOAD_SHA256); 		if ((Get-FileHash mongo.msi -Algorithm sha256).Hash -ne $env:MONGO_DOWNLOAD_SHA256) { 			Write-Host 'FAILED!'; 			exit 1; 		}; 	}; 		Write-Host 'Installing ...'; 	Start-Process msiexec -Wait 		-ArgumentList @( 			'/i', 			'mongo.msi', 			'/quiet', 			'/qn', 			'/l*v', 'install.log', 			'INSTALLLOCATION=C:\mongodb', 			'ADDLOCAL=MiscellaneousTools,Router,ServerNoService' 		); 	if (-Not (Test-Path C:\mongodb\bin\mongod.exe -PathType Leaf)) { 		Write-Host 'Installer failed!'; 		Get-Content install.log; 		exit 1; 	}; 	Remove-Item install.log; 		$env:PATH = 'C:\mongodb\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ...'; 	Write-Host '  mongod --version'; mongod --version; 		Write-Host 'Removing ...'; 	Remove-Item C:\windows\installer\*.msi -Force; 	Remove-Item mongo.msi -Force; 		Write-Host 'Complete.';
# Fri, 11 Dec 2026 01:01:45 GMT
VOLUME [C:\data\db C:\data\configdb]
# Fri, 11 Dec 2026 01:01:46 GMT
EXPOSE 27017
# Fri, 11 Dec 2026 01:01:46 GMT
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
	-	`sha256:d34efd82adc8ea10e5549e8a5a3a515830b5f86671dfd3239abf56730546185b`  
		Last Modified: Fri, 11 Dec 2026 01:00:19 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:988a07c1590b4f2e04183fe6c8dcf21a1cfe114cac6f34dfdb9ee7cd5564d43b`  
		Last Modified: Fri, 11 Dec 2026 01:01:52 GMT  
		Size: 1.3 KB (1291 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:302d230d61ea95a0cc2a4cbdea68a15b5684250ca9fd6b4d9c9d856f12b8a05a`  
		Last Modified: Fri, 11 Dec 2026 01:01:52 GMT  
		Size: 1.3 KB (1297 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:810fbfdaa7681c1ae10719b51846375c9b6e8a8406e63b7a78ece57e85b7e1b4`  
		Last Modified: Fri, 11 Dec 2026 01:01:50 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:844cadf135232d22533a0c46671758f47306b195f8eb4dd929fb02ecefbcabb2`  
		Last Modified: Fri, 11 Dec 2026 01:02:40 GMT  
		Size: 628.8 MB (628756119 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e3ebd22799271913fa8644a67b4208c80d8008b65a35995cc1e5264cb4ae8da6`  
		Last Modified: Fri, 11 Dec 2026 01:01:50 GMT  
		Size: 1.3 KB (1323 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3cdbfc8b15b565f5fab64f79f21b6646fcd52e6bbca1fe554c256d8b60486722`  
		Last Modified: Fri, 11 Dec 2026 01:01:50 GMT  
		Size: 1.3 KB (1320 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:958f3c5e246825d66ff001d8665651a04e29fd19700c86359d2ccb6f4547a702`  
		Last Modified: Fri, 11 Dec 2026 01:01:50 GMT  
		Size: 1.3 KB (1320 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
