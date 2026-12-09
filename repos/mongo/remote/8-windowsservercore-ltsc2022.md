## `mongo:8-windowsservercore-ltsc2022`

```console
$ docker pull mongo@sha256:19d630f634e95bbd7a75c4a950814f2e65248d1210ae6c34cf7d755fcd4ce030
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6016; amd64

### `mongo:8-windowsservercore-ltsc2022` - windows version 10.0.20348.6016; amd64

```console
$ docker pull mongo@sha256:614a26bcf571f2081f324525c1a99ab71f05283338b9a3a11fd3bb9b4aa51cc9
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 GB (3185982285 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cc8f0bdad8d5a1e99303ef2150a37eaf2fb5ac4c75033ab34207831dac47a1ac`
-	Default Command: `["mongod","--bind_ip_all"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Mon, 07 Dec 2026 01:50:05 GMT
RUN Install update 10.0.20348.6016
# Tue, 08 Dec 2026 22:09:19 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop';]
# Tue, 08 Dec 2026 22:24:36 GMT
ENV MONGO_VERSION=8.3.18
# Tue, 08 Dec 2026 22:24:36 GMT
ENV MONGO_DOWNLOAD_URL=https://fastdl.mongodb.org/windows/mongodb-windows-x86_64-8.3.18-signed.msi
# Tue, 08 Dec 2026 22:24:37 GMT
ENV MONGO_DOWNLOAD_SHA256=ebaad3296c707d58e7cfc9a17ca9bb730827a8fbf5158b4118e9998f97e17300
# Tue, 08 Dec 2026 22:26:24 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:MONGO_DOWNLOAD_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	(New-Object System.Net.WebClient).DownloadFile($env:MONGO_DOWNLOAD_URL, 'mongo.msi'); 		if ($env:MONGO_DOWNLOAD_SHA256) { 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:MONGO_DOWNLOAD_SHA256); 		if ((Get-FileHash mongo.msi -Algorithm sha256).Hash -ne $env:MONGO_DOWNLOAD_SHA256) { 			Write-Host 'FAILED!'; 			exit 1; 		}; 	}; 		Write-Host 'Installing ...'; 	Start-Process msiexec -Wait 		-ArgumentList @( 			'/i', 			'mongo.msi', 			'/quiet', 			'/qn', 			'/l*v', 'install.log', 			'INSTALLLOCATION=C:\mongodb', 			'ADDLOCAL=MiscellaneousTools,Router,ServerNoService' 		); 	if (-Not (Test-Path C:\mongodb\bin\mongod.exe -PathType Leaf)) { 		Write-Host 'Installer failed!'; 		Get-Content install.log; 		exit 1; 	}; 	Remove-Item install.log; 		$env:PATH = 'C:\mongodb\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ...'; 	Write-Host '  mongod --version'; mongod --version; 		Write-Host 'Removing ...'; 	Remove-Item C:\windows\installer\*.msi -Force; 	Remove-Item mongo.msi -Force; 		Write-Host 'Complete.';
# Tue, 08 Dec 2026 22:26:24 GMT
VOLUME [C:\data\db C:\data\configdb]
# Tue, 08 Dec 2026 22:26:25 GMT
EXPOSE 27017
# Tue, 08 Dec 2026 22:26:26 GMT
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
	-	`sha256:a5670ba3fd5a04498be0a3a482c46cceae9bc9cf61af7fc6fc9ac032df07c3a9`  
		Last Modified: Tue, 08 Dec 2026 22:09:52 GMT  
		Size: 1.3 KB (1317 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7a3d150e82851e20f7c5d96ae2c86f32c95c1b17711c0829856f3e97d9c1ac87`  
		Last Modified: Tue, 08 Dec 2026 22:26:31 GMT  
		Size: 1.3 KB (1321 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1711567f58fb0fb377716058f47661e14993f2bd30558e1fba2dfe7b73a8c37c`  
		Last Modified: Tue, 08 Dec 2026 22:26:31 GMT  
		Size: 1.3 KB (1320 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8ec4dfc6a5b5a734551d369c6ddcb758a6f9ed3c6e80c6582056a0bb9a4ccf98`  
		Last Modified: Tue, 08 Dec 2026 22:26:30 GMT  
		Size: 1.3 KB (1312 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b861e69bfc40e627f0b9473f259c894db7b5b81408801b9cf7abf75d9251233d`  
		Last Modified: Tue, 08 Dec 2026 22:27:37 GMT  
		Size: 924.7 MB (924695026 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:575cf300f8be7801c5da9d899e37ea8d5c9e3b06631af5507dbf5caa8d798279`  
		Last Modified: Tue, 08 Dec 2026 22:26:30 GMT  
		Size: 1.3 KB (1327 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ce1358cd01e6bba57ddd98db8795c2df7cbe062e8d6adb7c968b640c5c169dd7`  
		Last Modified: Tue, 08 Dec 2026 22:26:30 GMT  
		Size: 1.3 KB (1327 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3588b1a075ab14794fb87e61258554e86ef65685513132df6a25163ff8d81684`  
		Last Modified: Tue, 08 Dec 2026 22:26:30 GMT  
		Size: 1.3 KB (1291 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
