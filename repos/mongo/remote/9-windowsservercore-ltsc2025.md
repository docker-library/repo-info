## `mongo:9-windowsservercore-ltsc2025`

```console
$ docker pull mongo@sha256:3edaad7b814c60b4d111a9dee72f5018a6f95a9ebfd4da568b5d8342a160144c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34034; amd64

### `mongo:9-windowsservercore-ltsc2025` - windows version 10.0.26100.34034; amd64

```console
$ docker pull mongo@sha256:a37a27091b3baa172e3bc3ddb0a9a1e19df43d20709a55a006494590254c49f8
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.4 GB (3419758570 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:77a71d6325256df78a0b23ffc5569a5310f3054c884af29b636cf629794a4d1a`
-	Default Command: `["mongod","--bind_ip_all"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 09 Dec 2026 20:38:12 GMT
RUN Install update 10.0.26100.34034
# Fri, 11 Dec 2026 00:43:50 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop';]
# Fri, 11 Dec 2026 00:43:50 GMT
ENV MONGO_VERSION=9.0.9
# Fri, 11 Dec 2026 00:43:51 GMT
ENV MONGO_DOWNLOAD_URL=https://fastdl.mongodb.org/windows/mongodb-windows-x86_64-9.0.9-signed.msi
# Fri, 11 Dec 2026 00:43:52 GMT
ENV MONGO_DOWNLOAD_SHA256=0400f920eb5ef3c187cc9ba8a95680049c4b97de8a03bc8673c435db3128da4e
# Fri, 11 Dec 2026 00:46:31 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:MONGO_DOWNLOAD_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	(New-Object System.Net.WebClient).DownloadFile($env:MONGO_DOWNLOAD_URL, 'mongo.msi'); 		if ($env:MONGO_DOWNLOAD_SHA256) { 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:MONGO_DOWNLOAD_SHA256); 		if ((Get-FileHash mongo.msi -Algorithm sha256).Hash -ne $env:MONGO_DOWNLOAD_SHA256) { 			Write-Host 'FAILED!'; 			exit 1; 		}; 	}; 		Write-Host 'Installing ...'; 	Start-Process msiexec -Wait 		-ArgumentList @( 			'/i', 			'mongo.msi', 			'/quiet', 			'/qn', 			'/l*v', 'install.log', 			'INSTALLLOCATION=C:\mongodb', 			'ADDLOCAL=MiscellaneousTools,Router,ServerNoService' 		); 	if (-Not (Test-Path C:\mongodb\bin\mongod.exe -PathType Leaf)) { 		Write-Host 'Installer failed!'; 		Get-Content install.log; 		exit 1; 	}; 	Remove-Item install.log; 		$env:PATH = 'C:\mongodb\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ...'; 	Write-Host '  mongod --version'; mongod --version; 		Write-Host 'Removing ...'; 	Remove-Item C:\windows\installer\*.msi -Force; 	Remove-Item mongo.msi -Force; 		Write-Host 'Complete.';
# Fri, 11 Dec 2026 00:46:32 GMT
VOLUME [C:\data\db C:\data\configdb]
# Fri, 11 Dec 2026 00:46:32 GMT
EXPOSE 27017
# Fri, 11 Dec 2026 00:46:33 GMT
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
	-	`sha256:a0681d0a277c99bcffcc52cd360e309fe09dfcc1002645d6f92d660b809e0675`  
		Last Modified: Fri, 11 Dec 2026 00:46:39 GMT  
		Size: 1.4 KB (1368 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7d1014afc850693e74f2c8d3cf49289944afb7240e24bb6e68730c33dc380794`  
		Last Modified: Fri, 11 Dec 2026 00:46:39 GMT  
		Size: 1.3 KB (1288 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:70280ca05818b5ce4003101695bd9dd7d3f997a0837c4378606daf89aed92312`  
		Last Modified: Fri, 11 Dec 2026 00:46:39 GMT  
		Size: 1.3 KB (1285 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4ad23cc48cf0eaabcb150be32850f3a50b85c4116bfdb0051d2a6364d745f456`  
		Last Modified: Fri, 11 Dec 2026 00:46:37 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:86ff32572f0369a6216f1133deb719da96e808a624c3ecefd0cb6fd63ae565f6`  
		Last Modified: Fri, 11 Dec 2026 00:47:57 GMT  
		Size: 1.0 GB (1001880291 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:73fb5906b5b4c26e207a8bd7cbdc329b8fd24731498e271cded405479ed151d9`  
		Last Modified: Fri, 11 Dec 2026 00:46:37 GMT  
		Size: 1.3 KB (1297 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:82c5e5f786cc5f44e9390021da1b0642b3d2e6a976fb5d992dd062aab45e532a`  
		Last Modified: Fri, 11 Dec 2026 00:46:37 GMT  
		Size: 1.3 KB (1288 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0485d75192d42697fcac19c3545db7dac6b9f45444798a011c5da4f2f6c6c226`  
		Last Modified: Fri, 11 Dec 2026 00:46:37 GMT  
		Size: 1.3 KB (1258 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
