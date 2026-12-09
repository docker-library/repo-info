## `mongo:7-windowsservercore-ltsc2025`

```console
$ docker pull mongo@sha256:a72393001ff11a969085f36aeffdf65d5a98e13fa7e4fb011f0c3efff80371c7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34029; amd64

### `mongo:7-windowsservercore-ltsc2025` - windows version 10.0.26100.34029; amd64

```console
$ docker pull mongo@sha256:0bed876db67f117d56c0e695b3249e250c4710a323d934c60a21de696c4193cb
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 GB (3046327422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3a5b887e58062722246a1a36eb2fe61b13bc191f66179cb0ce574bca07663dae`
-	Default Command: `["mongod","--bind_ip_all"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Sat, 05 Dec 2026 21:01:55 GMT
RUN Install update 10.0.26100.34029
# Tue, 08 Dec 2026 22:19:06 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop';]
# Tue, 08 Dec 2026 22:21:08 GMT
ENV MONGO_VERSION=7.0.50
# Tue, 08 Dec 2026 22:21:09 GMT
ENV MONGO_DOWNLOAD_URL=https://fastdl.mongodb.org/windows/mongodb-windows-x86_64-7.0.50-signed.msi
# Tue, 08 Dec 2026 22:21:09 GMT
ENV MONGO_DOWNLOAD_SHA256=e5ceb204396fa4008eb5814c11e9864b2818dd4ea68b7bba7d985d1cd602a057
# Tue, 08 Dec 2026 22:22:40 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:MONGO_DOWNLOAD_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	(New-Object System.Net.WebClient).DownloadFile($env:MONGO_DOWNLOAD_URL, 'mongo.msi'); 		if ($env:MONGO_DOWNLOAD_SHA256) { 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:MONGO_DOWNLOAD_SHA256); 		if ((Get-FileHash mongo.msi -Algorithm sha256).Hash -ne $env:MONGO_DOWNLOAD_SHA256) { 			Write-Host 'FAILED!'; 			exit 1; 		}; 	}; 		Write-Host 'Installing ...'; 	Start-Process msiexec -Wait 		-ArgumentList @( 			'/i', 			'mongo.msi', 			'/quiet', 			'/qn', 			'/l*v', 'install.log', 			'INSTALLLOCATION=C:\mongodb', 			'ADDLOCAL=MiscellaneousTools,Router,ServerNoService' 		); 	if (-Not (Test-Path C:\mongodb\bin\mongod.exe -PathType Leaf)) { 		Write-Host 'Installer failed!'; 		Get-Content install.log; 		exit 1; 	}; 	Remove-Item install.log; 		$env:PATH = 'C:\mongodb\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ...'; 	Write-Host '  mongod --version'; mongod --version; 		Write-Host 'Removing ...'; 	Remove-Item C:\windows\installer\*.msi -Force; 	Remove-Item mongo.msi -Force; 		Write-Host 'Complete.';
# Tue, 08 Dec 2026 22:22:41 GMT
VOLUME [C:\data\db C:\data\configdb]
# Tue, 08 Dec 2026 22:22:41 GMT
EXPOSE 27017
# Tue, 08 Dec 2026 22:22:42 GMT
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
	-	`sha256:8f508bf7791eeb7e055a13c750f45b59699d3ba7d6e5663c6d92a9e696e91ef9`  
		Last Modified: Tue, 08 Dec 2026 22:20:54 GMT  
		Size: 1.3 KB (1325 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cd079d58e6cfc2c8a2554f47fa040921918479d699a8ba37206ca9ed18084456`  
		Last Modified: Tue, 08 Dec 2026 22:22:58 GMT  
		Size: 1.3 KB (1284 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:637eb665a71d924e75855e229cbabb46af8d2183b92cca35d6c53c27865aec03`  
		Last Modified: Tue, 08 Dec 2026 22:22:59 GMT  
		Size: 1.3 KB (1304 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f07b491ff96c056c1fffe6ac45270e1f7e9ead5656f989d12692b87af52bcb40`  
		Last Modified: Tue, 08 Dec 2026 22:22:57 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:251708f719b6f775a1e3ed4e8b10d485e2210095d5b52b087516fa6b1f737052`  
		Last Modified: Tue, 08 Dec 2026 22:23:46 GMT  
		Size: 628.8 MB (628761891 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6b47bfa313fea5be194c93fda91e25db9c546ac006d607fe8426de3fa98277d0`  
		Last Modified: Tue, 08 Dec 2026 22:22:57 GMT  
		Size: 1.3 KB (1286 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2d57a4545cb2a8af7490f25a8e966612d2b0ae4203fe7977630689186dffbf78`  
		Last Modified: Tue, 08 Dec 2026 22:22:57 GMT  
		Size: 1.3 KB (1297 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:95f3fedb3d2e3c7427ee770eca8c303855f59db830352416b979c57108f236ed`  
		Last Modified: Tue, 08 Dec 2026 22:22:57 GMT  
		Size: 1.3 KB (1307 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
