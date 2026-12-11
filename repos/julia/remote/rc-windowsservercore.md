## `julia:rc-windowsservercore`

```console
$ docker pull julia@sha256:df2a65ffadbc9d5b72f363fe232844fc4994acef3e1d639ddf0c84f93e6e037d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34034; amd64
	-	windows version 10.0.20348.6019; amd64

### `julia:rc-windowsservercore` - windows version 10.0.26100.34034; amd64

```console
$ docker pull julia@sha256:4bbb8b6d88fd383216ff64851dffca1a82aaa5f4d9ebc9a6abf29eb93d7830fc
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 GB (2643948597 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0c6f2c5789860774f26bb65f83566e1d2e17839ae11330247715bf7a2b721bb0`
-	Default Command: `["julia"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 09 Dec 2026 20:38:12 GMT
RUN Install update 10.0.26100.34034
# Fri, 11 Dec 2026 00:35:40 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 00:35:41 GMT
ENV JULIA_VERSION=1.14.0-beta2
# Fri, 11 Dec 2026 00:35:41 GMT
ENV JULIA_URL=https://julialang-s3.julialang.org/bin/winnt/x64/1.14/julia-1.14.0-beta2-win64.exe
# Fri, 11 Dec 2026 00:35:43 GMT
ENV JULIA_SHA256=edcd1f217b2adfd2d4002e9d8440cd64373ef13f198e66c716506a20a31956b7
# Fri, 11 Dec 2026 00:36:43 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JULIA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JULIA_URL -OutFile 'julia.exe'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:JULIA_SHA256); 	if ((Get-FileHash julia.exe -Algorithm sha256).Hash -ne $env:JULIA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	Start-Process -Wait -NoNewWindow 		-FilePath '.\julia.exe' 		-ArgumentList @( 			'/SILENT', 			'/DIR=C:\julia' 		); 		Write-Host 'Removing ...'; 	Remove-Item julia.exe -Force; 		Write-Host 'Updating PATH ...'; 	$env:PATH = 'C:\julia\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ("julia --version") ...'; 	julia --version; 		Write-Host 'Complete.'
# Fri, 11 Dec 2026 00:36:43 GMT
CMD ["julia"]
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
	-	`sha256:9fd060538f87f2f296af8725e9f64d9d356f5cab0ed42fffab29612a54e053b5`  
		Last Modified: Fri, 11 Dec 2026 00:36:50 GMT  
		Size: 1.3 KB (1318 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5ecec52c05d56bf174293ee2da33f5191730f7affe912c3de16b537c60994189`  
		Last Modified: Fri, 11 Dec 2026 00:36:49 GMT  
		Size: 1.3 KB (1313 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e0d0f1d951e76a10a350d09f94b2c8c9faf95c313b802e6dae0c29cac23293b9`  
		Last Modified: Fri, 11 Dec 2026 00:36:49 GMT  
		Size: 1.3 KB (1296 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:02139e044999462c4b2feb160a55b29eb7f984003010839518798092a2ff9710`  
		Last Modified: Fri, 11 Dec 2026 00:36:49 GMT  
		Size: 1.3 KB (1265 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e8d6cfc19ca5d2b8f5b1a0f6b49ac777414c0730fb7d731827ab6667f93e1f0f`  
		Last Modified: Fri, 11 Dec 2026 00:37:16 GMT  
		Size: 226.1 MB (226072907 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:88b88a789350722789cbad4a3f87af46b3411b515ec5f58a25ef7d6997f791a9`  
		Last Modified: Fri, 11 Dec 2026 00:36:49 GMT  
		Size: 1.3 KB (1290 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `julia:rc-windowsservercore` - windows version 10.0.20348.6019; amd64

```console
$ docker pull julia@sha256:e9eb59eea24daf6654ecb18ab1750cb515e98a2387fb4e2cb8e4039d2978a13a
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2487435630 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3f2794f2cfcabae4274dde153520ad705e9ecdd124496f54f33a73d1ff090c33`
-	Default Command: `["julia"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Fri, 11 Dec 2026 00:35:03 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 00:46:58 GMT
ENV JULIA_VERSION=1.14.0-beta2
# Fri, 11 Dec 2026 00:47:00 GMT
ENV JULIA_URL=https://julialang-s3.julialang.org/bin/winnt/x64/1.14/julia-1.14.0-beta2-win64.exe
# Fri, 11 Dec 2026 00:47:02 GMT
ENV JULIA_SHA256=edcd1f217b2adfd2d4002e9d8440cd64373ef13f198e66c716506a20a31956b7
# Fri, 11 Dec 2026 00:50:03 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JULIA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JULIA_URL -OutFile 'julia.exe'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:JULIA_SHA256); 	if ((Get-FileHash julia.exe -Algorithm sha256).Hash -ne $env:JULIA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	Start-Process -Wait -NoNewWindow 		-FilePath '.\julia.exe' 		-ArgumentList @( 			'/SILENT', 			'/DIR=C:\julia' 		); 		Write-Host 'Removing ...'; 	Remove-Item julia.exe -Force; 		Write-Host 'Updating PATH ...'; 	$env:PATH = 'C:\julia\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ("julia --version") ...'; 	julia --version; 		Write-Host 'Complete.'
# Fri, 11 Dec 2026 00:50:05 GMT
CMD ["julia"]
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
	-	`sha256:bf5792b8f92467f7c1346412e895eae6a03fd3389ce6e0d2ba6a7a1df84ebd7e`  
		Last Modified: Fri, 11 Dec 2026 00:37:06 GMT  
		Size: 1.3 KB (1323 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:19f73dc4fc4eb7a92e7110badb7241008e594aaeee360296526f5e1400cd146c`  
		Last Modified: Fri, 11 Dec 2026 00:50:12 GMT  
		Size: 1.3 KB (1296 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cf1c0ab9bdec742559f8333266b158805457cbb979528c1c474adde2465b04c9`  
		Last Modified: Fri, 11 Dec 2026 00:50:12 GMT  
		Size: 1.3 KB (1291 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:88586bd1c04707aed4555ffdf32c061627bc189690d058d8e66264da2d7a53fd`  
		Last Modified: Fri, 11 Dec 2026 00:50:12 GMT  
		Size: 1.3 KB (1290 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:21e7ff05ff50dcac7804951c5aeb66dd721b87d574620af105b2f76b7e640240`  
		Last Modified: Fri, 11 Dec 2026 00:50:38 GMT  
		Size: 226.1 MB (226066213 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:019cdac1e58d5fab61b54b0cbc3b00f18877884d68deb27242ad2c782d4eb7c9`  
		Last Modified: Fri, 11 Dec 2026 00:50:12 GMT  
		Size: 1.3 KB (1326 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
