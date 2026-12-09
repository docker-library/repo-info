## `mongo:7-windowsservercore-ltsc2022`

```console
$ docker pull mongo@sha256:205fc2f59aa27f4440469b9b1838ca03c8b99aa5b69e7a6e9b43422ca38fc2c5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6016; amd64

### `mongo:7-windowsservercore-ltsc2022` - windows version 10.0.20348.6016; amd64

```console
$ docker pull mongo@sha256:6aa5635caabd04bc23fe96e12787c159d9db8a82e8fe6e0e5b7860246390e057
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.9 GB (2890044431 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:69da890bc59a445751269b6956c854413f39a192a8fc1f043fc69f831f0bc290`
-	Default Command: `["mongod","--bind_ip_all"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Mon, 07 Dec 2026 01:50:05 GMT
RUN Install update 10.0.20348.6016
# Tue, 08 Dec 2026 22:22:36 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop';]
# Tue, 08 Dec 2026 22:24:38 GMT
ENV MONGO_VERSION=7.0.50
# Tue, 08 Dec 2026 22:24:39 GMT
ENV MONGO_DOWNLOAD_URL=https://fastdl.mongodb.org/windows/mongodb-windows-x86_64-7.0.50-signed.msi
# Tue, 08 Dec 2026 22:24:39 GMT
ENV MONGO_DOWNLOAD_SHA256=e5ceb204396fa4008eb5814c11e9864b2818dd4ea68b7bba7d985d1cd602a057
# Tue, 08 Dec 2026 22:25:57 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:MONGO_DOWNLOAD_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	(New-Object System.Net.WebClient).DownloadFile($env:MONGO_DOWNLOAD_URL, 'mongo.msi'); 		if ($env:MONGO_DOWNLOAD_SHA256) { 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:MONGO_DOWNLOAD_SHA256); 		if ((Get-FileHash mongo.msi -Algorithm sha256).Hash -ne $env:MONGO_DOWNLOAD_SHA256) { 			Write-Host 'FAILED!'; 			exit 1; 		}; 	}; 		Write-Host 'Installing ...'; 	Start-Process msiexec -Wait 		-ArgumentList @( 			'/i', 			'mongo.msi', 			'/quiet', 			'/qn', 			'/l*v', 'install.log', 			'INSTALLLOCATION=C:\mongodb', 			'ADDLOCAL=MiscellaneousTools,Router,ServerNoService' 		); 	if (-Not (Test-Path C:\mongodb\bin\mongod.exe -PathType Leaf)) { 		Write-Host 'Installer failed!'; 		Get-Content install.log; 		exit 1; 	}; 	Remove-Item install.log; 		$env:PATH = 'C:\mongodb\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ...'; 	Write-Host '  mongod --version'; mongod --version; 		Write-Host 'Removing ...'; 	Remove-Item C:\windows\installer\*.msi -Force; 	Remove-Item mongo.msi -Force; 		Write-Host 'Complete.';
# Tue, 08 Dec 2026 22:25:59 GMT
VOLUME [C:\data\db C:\data\configdb]
# Tue, 08 Dec 2026 22:26:00 GMT
EXPOSE 27017
# Tue, 08 Dec 2026 22:26:00 GMT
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
	-	`sha256:67768822a8b3992b80cd1d7f9acab12a6c2480954846da197b32c6360e03ad2d`  
		Last Modified: Tue, 08 Dec 2026 22:24:23 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d11bd332886bcf8858492fd5cf457841294365635bba052e1bd1ad4f8b0a048e`  
		Last Modified: Tue, 08 Dec 2026 22:26:14 GMT  
		Size: 1.3 KB (1338 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6043b574e357ee243095a6c2167f6519d420e4afe72a6264d9ffebade1246e24`  
		Last Modified: Tue, 08 Dec 2026 22:26:14 GMT  
		Size: 1.3 KB (1328 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e3916d6ccd97ab4fb5359711e7d91c678d7161067ba3180201ca1458411cd583`  
		Last Modified: Tue, 08 Dec 2026 22:26:12 GMT  
		Size: 1.3 KB (1315 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:744f00e8079dc82a8d0201d40456d88a0cb9e688f42645f1c97dc81b9d70c67f`  
		Last Modified: Tue, 08 Dec 2026 22:27:02 GMT  
		Size: 628.8 MB (628757189 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:47902975cdb8ca7ebee84a2b3ac2c78941b5268ae6755423a1a23ae74fac92be`  
		Last Modified: Tue, 08 Dec 2026 22:26:12 GMT  
		Size: 1.3 KB (1291 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1c42f625b095996696acd137484072a047cf97e63cd7af8170e6b7af69bc684b`  
		Last Modified: Tue, 08 Dec 2026 22:26:12 GMT  
		Size: 1.3 KB (1317 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:961d0a6f924faa393e1d1c27cc74d2b8cd7d94fd73c2ecd23e56b150553acea9`  
		Last Modified: Tue, 08 Dec 2026 22:26:12 GMT  
		Size: 1.3 KB (1317 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
