## `mongo:7-windowsservercore`

```console
$ docker pull mongo@sha256:436c5a7529deb37bc9b2cc3644db579b727e95ddb5cbf2ec618a094af5444e54
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34034; amd64
	-	windows version 10.0.20348.6019; amd64

### `mongo:7-windowsservercore` - windows version 10.0.26100.34034; amd64

```console
$ docker pull mongo@sha256:d93e8cad20069dd6662f7b97507575910bedb7f997327d122e854b1381bb9da0
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 GB (3046632465 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d49ae83c412bbc1ec826e5266839128b1059863a99ee103b2dc9939aa2bf8a31`
-	Default Command: `["mongod","--bind_ip_all"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 09 Dec 2026 20:38:12 GMT
RUN Install update 10.0.26100.34034
# Fri, 11 Dec 2026 00:43:16 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop';]
# Fri, 11 Dec 2026 00:45:19 GMT
ENV MONGO_VERSION=7.0.50
# Fri, 11 Dec 2026 00:45:20 GMT
ENV MONGO_DOWNLOAD_URL=https://fastdl.mongodb.org/windows/mongodb-windows-x86_64-7.0.50-signed.msi
# Fri, 11 Dec 2026 00:45:21 GMT
ENV MONGO_DOWNLOAD_SHA256=e5ceb204396fa4008eb5814c11e9864b2818dd4ea68b7bba7d985d1cd602a057
# Fri, 11 Dec 2026 00:46:50 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:MONGO_DOWNLOAD_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	(New-Object System.Net.WebClient).DownloadFile($env:MONGO_DOWNLOAD_URL, 'mongo.msi'); 		if ($env:MONGO_DOWNLOAD_SHA256) { 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:MONGO_DOWNLOAD_SHA256); 		if ((Get-FileHash mongo.msi -Algorithm sha256).Hash -ne $env:MONGO_DOWNLOAD_SHA256) { 			Write-Host 'FAILED!'; 			exit 1; 		}; 	}; 		Write-Host 'Installing ...'; 	Start-Process msiexec -Wait 		-ArgumentList @( 			'/i', 			'mongo.msi', 			'/quiet', 			'/qn', 			'/l*v', 'install.log', 			'INSTALLLOCATION=C:\mongodb', 			'ADDLOCAL=MiscellaneousTools,Router,ServerNoService' 		); 	if (-Not (Test-Path C:\mongodb\bin\mongod.exe -PathType Leaf)) { 		Write-Host 'Installer failed!'; 		Get-Content install.log; 		exit 1; 	}; 	Remove-Item install.log; 		$env:PATH = 'C:\mongodb\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ...'; 	Write-Host '  mongod --version'; mongod --version; 		Write-Host 'Removing ...'; 	Remove-Item C:\windows\installer\*.msi -Force; 	Remove-Item mongo.msi -Force; 		Write-Host 'Complete.';
# Fri, 11 Dec 2026 00:46:51 GMT
VOLUME [C:\data\db C:\data\configdb]
# Fri, 11 Dec 2026 00:46:51 GMT
EXPOSE 27017
# Fri, 11 Dec 2026 00:46:52 GMT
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
	-	`sha256:c31752d540ef097f50c15b07d33fc38c33afff2846471e08e7502dd0093e1b38`  
		Last Modified: Fri, 11 Dec 2026 00:45:04 GMT  
		Size: 1.3 KB (1295 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:60e72926579305b59592562354e47637b79b1826104a249725b87cdaf4b526a8`  
		Last Modified: Fri, 11 Dec 2026 00:46:58 GMT  
		Size: 1.3 KB (1299 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:09fe63e85ca15ae46735c7a84b57c95a12fbf4364216bef0ed73ed449312ef40`  
		Last Modified: Fri, 11 Dec 2026 00:46:58 GMT  
		Size: 1.3 KB (1283 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0427179144edc75477869a0ff0fa45053db11a4ba64b83d10f456fa78d140bec`  
		Last Modified: Fri, 11 Dec 2026 00:46:56 GMT  
		Size: 1.3 KB (1283 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c368a65776f33183e7b20e8102b7e3c02c9516d5eed1d40e47d5d33b7d01c97a`  
		Last Modified: Fri, 11 Dec 2026 00:47:45 GMT  
		Size: 628.8 MB (628754223 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:24061963117b2d4fbcfeb86873bef248665517db8b14862c6e501684ef88ac25`  
		Last Modified: Fri, 11 Dec 2026 00:46:56 GMT  
		Size: 1.3 KB (1264 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:256f675c96638da3a00fde4ce476f5ef2374358327215123830d19b702d381de`  
		Last Modified: Fri, 11 Dec 2026 00:46:56 GMT  
		Size: 1.3 KB (1301 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:888542ee87cc34f2844e4c81d758113ddb70071bcf45182bd3e97945687d08f1`  
		Last Modified: Fri, 11 Dec 2026 00:46:56 GMT  
		Size: 1.3 KB (1309 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `mongo:7-windowsservercore` - windows version 10.0.20348.6019; amd64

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
