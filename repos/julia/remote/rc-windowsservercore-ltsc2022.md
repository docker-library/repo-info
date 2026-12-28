## `julia:rc-windowsservercore-ltsc2022`

```console
$ docker pull julia@sha256:b15f0d68aaee304d8742efe166ebb431a64c9df7dc30d1e57631fdb9628fd210
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `julia:rc-windowsservercore-ltsc2022` - windows version 10.0.20348.6019; amd64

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
