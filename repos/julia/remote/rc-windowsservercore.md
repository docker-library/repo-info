## `julia:rc-windowsservercore`

```console
$ docker pull julia@sha256:d08a99c36c57c936b309141264aca80102e2b53b178240689a8e6524a25f6f0d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34034; amd64
	-	windows version 10.0.20348.6019; amd64

### `julia:rc-windowsservercore` - windows version 10.0.26100.34034; amd64

```console
$ docker pull julia@sha256:c5b8971d0f4d5fe8afed190cda7ba22501b5478a36e5c826643f4fb84607cf8b
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 GB (2644268538 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:601f5a5ac8648697d63d40b5a4d546084c277641ffd80d3466058ae194dfcac0`
-	Default Command: `["julia"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 09 Dec 2026 20:38:12 GMT
RUN Install update 10.0.26100.34034
# Mon, 28 Dec 2026 19:51:29 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Mon, 28 Dec 2026 19:51:31 GMT
ENV JULIA_VERSION=1.14.0-rc2
# Mon, 28 Dec 2026 19:51:33 GMT
ENV JULIA_URL=https://julialang-s3.julialang.org/bin/winnt/x64/1.14/julia-1.14.0-rc2-win64.exe
# Mon, 28 Dec 2026 19:51:34 GMT
ENV JULIA_SHA256=7cb18eb44bbe60b0b6fc872393eaefbd11b7e3b66ff817b9ec78cd2fcae65e08
# Mon, 28 Dec 2026 19:55:20 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JULIA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JULIA_URL -OutFile 'julia.exe'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:JULIA_SHA256); 	if ((Get-FileHash julia.exe -Algorithm sha256).Hash -ne $env:JULIA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	Start-Process -Wait -NoNewWindow 		-FilePath '.\julia.exe' 		-ArgumentList @( 			'/SILENT', 			'/DIR=C:\julia' 		); 		Write-Host 'Removing ...'; 	Remove-Item julia.exe -Force; 		Write-Host 'Updating PATH ...'; 	$env:PATH = 'C:\julia\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ("julia --version") ...'; 	julia --version; 		Write-Host 'Complete.'
# Mon, 28 Dec 2026 19:55:20 GMT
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
	-	`sha256:0f43c5f85fbbbb975f8f1d73c3cae5b8922618ff5b007c431885045e56d8e428`  
		Last Modified: Mon, 28 Dec 2026 19:55:40 GMT  
		Size: 1.3 KB (1304 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:eb6b1b0f8ccfa4baa0d0190de0adef89fd1d7e227ac6009118da46c8df99fc87`  
		Last Modified: Mon, 28 Dec 2026 19:55:38 GMT  
		Size: 1.3 KB (1289 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:222004c638bc0e29fd84821e42f61ff4e02f84eae50e16834e31b052e4406c6c`  
		Last Modified: Mon, 28 Dec 2026 19:55:38 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1cbc20e022cd528d87aa0ad3c6ca0083946758f05cedca91479fea3304a8ed8f`  
		Last Modified: Mon, 28 Dec 2026 19:55:38 GMT  
		Size: 1.3 KB (1259 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1f2b658d06ba67eb8f59c86a6451e3ddde6b60be7d2131eb7a3ba6955b366382`  
		Last Modified: Mon, 28 Dec 2026 19:56:04 GMT  
		Size: 226.4 MB (226392904 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2f38de60b092292a49bd9bd603602624ed4d14406c0ca3ce0f933b3c662f8404`  
		Last Modified: Mon, 28 Dec 2026 19:55:38 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `julia:rc-windowsservercore` - windows version 10.0.20348.6019; amd64

```console
$ docker pull julia@sha256:d29732d75b3faf8f4a9f2a8a073657c81d08f3a3ac2108448010c63f773ddcc1
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2487728230 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:10ee2e02c8f87d70e1afb8a962d9721dc48f6ef4ac2bc9d931630c04455df528`
-	Default Command: `["julia"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Mon, 28 Dec 2026 20:14:17 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Mon, 28 Dec 2026 20:14:19 GMT
ENV JULIA_VERSION=1.14.0-rc2
# Mon, 28 Dec 2026 20:14:21 GMT
ENV JULIA_URL=https://julialang-s3.julialang.org/bin/winnt/x64/1.14/julia-1.14.0-rc2-win64.exe
# Mon, 28 Dec 2026 20:14:23 GMT
ENV JULIA_SHA256=7cb18eb44bbe60b0b6fc872393eaefbd11b7e3b66ff817b9ec78cd2fcae65e08
# Mon, 28 Dec 2026 20:18:54 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JULIA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JULIA_URL -OutFile 'julia.exe'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:JULIA_SHA256); 	if ((Get-FileHash julia.exe -Algorithm sha256).Hash -ne $env:JULIA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	Start-Process -Wait -NoNewWindow 		-FilePath '.\julia.exe' 		-ArgumentList @( 			'/SILENT', 			'/DIR=C:\julia' 		); 		Write-Host 'Removing ...'; 	Remove-Item julia.exe -Force; 		Write-Host 'Updating PATH ...'; 	$env:PATH = 'C:\julia\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ("julia --version") ...'; 	julia --version; 		Write-Host 'Complete.'
# Mon, 28 Dec 2026 20:18:54 GMT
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
	-	`sha256:77a3236b4b9942770768b0f312fb3b776b8620686b87f45c78ce845a56757ab1`  
		Last Modified: Mon, 28 Dec 2026 20:19:00 GMT  
		Size: 1.3 KB (1318 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f8a065d3e8a4f015e958199f6ae252b32c8c04a2cff9b6f03d6ca532c6c3f083`  
		Last Modified: Mon, 28 Dec 2026 20:18:58 GMT  
		Size: 1.3 KB (1324 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5a09358e79ff7c13c0a84a2a14626b5c904b27f9b1825eccc84bcb15e0e180d7`  
		Last Modified: Mon, 28 Dec 2026 20:18:58 GMT  
		Size: 1.3 KB (1338 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:61aeb41c64e851ad7b44de516c1ff2e4c19a49dc824a97bb91c09ce10ddd0b98`  
		Last Modified: Mon, 28 Dec 2026 20:18:59 GMT  
		Size: 1.3 KB (1297 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:221ae28e0c487d52c86c4b4c7765806a38e7d4dbf5c397863d5418b591742084`  
		Last Modified: Mon, 28 Dec 2026 20:19:26 GMT  
		Size: 226.4 MB (226358724 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:59894795724e8680651b3e1af4724c257b036657fbc9d52ca1776a7074104f49`  
		Last Modified: Mon, 28 Dec 2026 20:18:58 GMT  
		Size: 1.3 KB (1338 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
