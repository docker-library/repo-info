## `mongo:9-windowsservercore-ltsc2025`

```console
$ docker pull mongo@sha256:e314b793d24b1c95a471a02d585ca4a653cd6a79af1ef374bd6d2b05401cc14a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34029; amd64

### `mongo:9-windowsservercore-ltsc2025` - windows version 10.0.26100.34029; amd64

```console
$ docker pull mongo@sha256:b5415d27bfd10b6d68016b138c4eb2d999c3033b23fc0c229713cdc5ca664f19
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.4 GB (3419451037 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:847c511c62df5f3d6dde3e9dd93497203ac03839923ad47873182a7fa2325926`
-	Default Command: `["mongod","--bind_ip_all"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Sat, 05 Dec 2026 21:01:55 GMT
RUN Install update 10.0.26100.34029
# Tue, 08 Dec 2026 22:19:14 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop';]
# Tue, 08 Dec 2026 22:19:14 GMT
ENV MONGO_VERSION=9.0.9
# Tue, 08 Dec 2026 22:19:15 GMT
ENV MONGO_DOWNLOAD_URL=https://fastdl.mongodb.org/windows/mongodb-windows-x86_64-9.0.9-signed.msi
# Tue, 08 Dec 2026 22:19:15 GMT
ENV MONGO_DOWNLOAD_SHA256=0400f920eb5ef3c187cc9ba8a95680049c4b97de8a03bc8673c435db3128da4e
# Tue, 08 Dec 2026 22:21:26 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:MONGO_DOWNLOAD_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	(New-Object System.Net.WebClient).DownloadFile($env:MONGO_DOWNLOAD_URL, 'mongo.msi'); 		if ($env:MONGO_DOWNLOAD_SHA256) { 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:MONGO_DOWNLOAD_SHA256); 		if ((Get-FileHash mongo.msi -Algorithm sha256).Hash -ne $env:MONGO_DOWNLOAD_SHA256) { 			Write-Host 'FAILED!'; 			exit 1; 		}; 	}; 		Write-Host 'Installing ...'; 	Start-Process msiexec -Wait 		-ArgumentList @( 			'/i', 			'mongo.msi', 			'/quiet', 			'/qn', 			'/l*v', 'install.log', 			'INSTALLLOCATION=C:\mongodb', 			'ADDLOCAL=MiscellaneousTools,Router,ServerNoService' 		); 	if (-Not (Test-Path C:\mongodb\bin\mongod.exe -PathType Leaf)) { 		Write-Host 'Installer failed!'; 		Get-Content install.log; 		exit 1; 	}; 	Remove-Item install.log; 		$env:PATH = 'C:\mongodb\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ...'; 	Write-Host '  mongod --version'; mongod --version; 		Write-Host 'Removing ...'; 	Remove-Item C:\windows\installer\*.msi -Force; 	Remove-Item mongo.msi -Force; 		Write-Host 'Complete.';
# Tue, 08 Dec 2026 22:21:27 GMT
VOLUME [C:\data\db C:\data\configdb]
# Tue, 08 Dec 2026 22:21:27 GMT
EXPOSE 27017
# Tue, 08 Dec 2026 22:21:28 GMT
CMD ["mongod" "--bind_ip_all"]
```

-	Layers:
	-	`sha256:0938cf51b672b81c9804d1d5f0c57031c931f41b279270e84820c63642d6a3bd`  
		Last Modified: Tue, 10 Feb 2026 18:56:17 GMT  
		Size: 1.5 GB (1523059351 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e16d773b740479fd6c8a2c9f30ce11d52ad7f5584944894ef1df8e0a8d978c71`  
		Last Modified: Tue, 08 Dec 2026 18:59:56 GMT  
		Size: 894.5 MB (894497090 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d6f6c6ac2e9f56cf5f093170624a2f6b493f20d7a1af2484a15f249403723a02`  
		Last Modified: Tue, 08 Dec 2026 22:21:46 GMT  
		Size: 1.3 KB (1306 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:21b009bd86880db405680a34f92319382f6a60cdc5ab688c76f8118cbd1e24e7`  
		Last Modified: Tue, 08 Dec 2026 22:21:46 GMT  
		Size: 1.3 KB (1290 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0eaad77dd6e2669bc925ed0a966e9a6fe13de7e4914eb8ef8bf2ee7c2eefcb0a`  
		Last Modified: Tue, 08 Dec 2026 22:21:46 GMT  
		Size: 1.3 KB (1291 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0bcb4081b15f72df7c36646d239909f2122a221027f490f2d2068c133f494fc1`  
		Last Modified: Tue, 08 Dec 2026 22:21:45 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e824f7897d4de5b1e8b8ee3a346e17488eb1cf4598f233901a09ff495a3dee9f`  
		Last Modified: Tue, 08 Dec 2026 22:23:05 GMT  
		Size: 1.0 GB (1001885516 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0629427b01743a74090b5d648b024cc1079752f693cbad6aa807d89bb193918f`  
		Last Modified: Tue, 08 Dec 2026 22:21:45 GMT  
		Size: 1.3 KB (1296 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7b8f986a6c1519f7b2464cf8c6d1887eb31141ce8118c93ef8ca1c9cb6f26b3a`  
		Last Modified: Tue, 08 Dec 2026 22:21:45 GMT  
		Size: 1.3 KB (1326 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:012f200a6784e17dbce3b1ee6b6602748ca0ea66eabdbf1dca8cef987d7c35c8`  
		Last Modified: Tue, 08 Dec 2026 22:21:45 GMT  
		Size: 1.3 KB (1284 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
