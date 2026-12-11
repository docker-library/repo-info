## `mongo:9-windowsservercore-ltsc2022`

```console
$ docker pull mongo@sha256:8720c27caa9f483d04c5118cc2f4a1a11d44980adbb8a5f4e9c7a73e8dd7786c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `mongo:9-windowsservercore-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull mongo@sha256:6379b2273219b285256e8ac23152b9f328f664eef09f3bee548121b34d1da872
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 GB (3263253575 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7cd8b68948ab1c06fd912ac8adcbfa7d037fb882db2ebaaa0f03c305911a3c33`
-	Default Command: `["mongod","--bind_ip_all"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Fri, 11 Dec 2026 00:48:58 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop';]
# Fri, 11 Dec 2026 00:58:40 GMT
ENV MONGO_VERSION=9.0.9
# Fri, 11 Dec 2026 00:58:41 GMT
ENV MONGO_DOWNLOAD_URL=https://fastdl.mongodb.org/windows/mongodb-windows-x86_64-9.0.9-signed.msi
# Fri, 11 Dec 2026 00:58:42 GMT
ENV MONGO_DOWNLOAD_SHA256=0400f920eb5ef3c187cc9ba8a95680049c4b97de8a03bc8673c435db3128da4e
# Fri, 11 Dec 2026 01:00:40 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:MONGO_DOWNLOAD_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	(New-Object System.Net.WebClient).DownloadFile($env:MONGO_DOWNLOAD_URL, 'mongo.msi'); 		if ($env:MONGO_DOWNLOAD_SHA256) { 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:MONGO_DOWNLOAD_SHA256); 		if ((Get-FileHash mongo.msi -Algorithm sha256).Hash -ne $env:MONGO_DOWNLOAD_SHA256) { 			Write-Host 'FAILED!'; 			exit 1; 		}; 	}; 		Write-Host 'Installing ...'; 	Start-Process msiexec -Wait 		-ArgumentList @( 			'/i', 			'mongo.msi', 			'/quiet', 			'/qn', 			'/l*v', 'install.log', 			'INSTALLLOCATION=C:\mongodb', 			'ADDLOCAL=MiscellaneousTools,Router,ServerNoService' 		); 	if (-Not (Test-Path C:\mongodb\bin\mongod.exe -PathType Leaf)) { 		Write-Host 'Installer failed!'; 		Get-Content install.log; 		exit 1; 	}; 	Remove-Item install.log; 		$env:PATH = 'C:\mongodb\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ...'; 	Write-Host '  mongod --version'; mongod --version; 		Write-Host 'Removing ...'; 	Remove-Item C:\windows\installer\*.msi -Force; 	Remove-Item mongo.msi -Force; 		Write-Host 'Complete.';
# Fri, 11 Dec 2026 01:00:41 GMT
VOLUME [C:\data\db C:\data\configdb]
# Fri, 11 Dec 2026 01:00:41 GMT
EXPOSE 27017
# Fri, 11 Dec 2026 01:00:41 GMT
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
	-	`sha256:26963b86418e6c34a6120b18943c712af655051431a5e90a8a6089e3584f9254`  
		Last Modified: Fri, 11 Dec 2026 00:49:46 GMT  
		Size: 1.3 KB (1320 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:647e91057f0e38370c75bf368a9c77e8e0151b642a8c0f6d62f02248ebb0c2b7`  
		Last Modified: Fri, 11 Dec 2026 01:00:56 GMT  
		Size: 1.3 KB (1326 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:56e4f2665cd21265a56154db7f7be0017b76c23e71ce8f3d5649ab94eb5a2475`  
		Last Modified: Fri, 11 Dec 2026 01:00:56 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9d040084b5502a3443516166217f8059c9b0950c9f7bd63a8b006667a0d04a02`  
		Last Modified: Fri, 11 Dec 2026 01:00:54 GMT  
		Size: 1.3 KB (1330 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2d12b6fb6450962c86ad111153ec6039f9a2066e798c14dc337899fdba23730f`  
		Last Modified: Fri, 11 Dec 2026 01:02:17 GMT  
		Size: 1.0 GB (1001881472 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d276b6e7216d3763101fc7f1a71797922776f21e11d332636a45753e1d361f25`  
		Last Modified: Fri, 11 Dec 2026 01:00:54 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fce4ea00d2d9c006d9c67df381721d94726ac5f0eefd82561223fb791b72fdd8`  
		Last Modified: Fri, 11 Dec 2026 01:00:54 GMT  
		Size: 1.3 KB (1315 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:071eeb8f0f77259475a2bb5a77342cdb5406049cd49dd8d419db1f46d24dc56d`  
		Last Modified: Fri, 11 Dec 2026 01:00:55 GMT  
		Size: 1.3 KB (1310 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
