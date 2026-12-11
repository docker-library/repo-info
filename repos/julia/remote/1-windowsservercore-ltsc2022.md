## `julia:1-windowsservercore-ltsc2022`

```console
$ docker pull julia@sha256:df31ad4253649259c390880733b18dfae0562ed3d1fbcc1b040b0a393d56b94c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `julia:1-windowsservercore-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull julia@sha256:6266f8c1f4603dfeba3cd0fc372e327e3ba1375545563922398848fb115975fc
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 GB (2570936962 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d2361105ce0ac98df88838e7b5ad7ce5658e23009b9a6e6c4b92413effa96c44`
-	Default Command: `["julia"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Fri, 11 Dec 2026 00:35:28 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 00:35:30 GMT
ENV JULIA_VERSION=1.13.5
# Fri, 11 Dec 2026 00:35:33 GMT
ENV JULIA_URL=https://julialang-s3.julialang.org/bin/winnt/x64/1.13/julia-1.13.5-win64.exe
# Fri, 11 Dec 2026 00:35:34 GMT
ENV JULIA_SHA256=5be4c264a4e0da3602907d4981602acb16fec03708224411e1a3699762b99df8
# Fri, 11 Dec 2026 00:40:47 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JULIA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JULIA_URL -OutFile 'julia.exe'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:JULIA_SHA256); 	if ((Get-FileHash julia.exe -Algorithm sha256).Hash -ne $env:JULIA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	Start-Process -Wait -NoNewWindow 		-FilePath '.\julia.exe' 		-ArgumentList @( 			'/SILENT', 			'/DIR=C:\julia' 		); 		Write-Host 'Removing ...'; 	Remove-Item julia.exe -Force; 		Write-Host 'Updating PATH ...'; 	$env:PATH = 'C:\julia\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ("julia --version") ...'; 	julia --version; 		Write-Host 'Complete.'
# Fri, 11 Dec 2026 00:40:48 GMT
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
	-	`sha256:806536c6a2c63e68dc7e8d4cb837bcee2d60479638b52e1f40fce5becf479ae3`  
		Last Modified: Fri, 11 Dec 2026 00:41:00 GMT  
		Size: 1.3 KB (1348 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7586fcc57b203fc5b70f50990a78ee647d53878f991853f4d77fa5789b34f309`  
		Last Modified: Fri, 11 Dec 2026 00:40:59 GMT  
		Size: 1.3 KB (1334 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:69c6eb7ac17d88da013b8a2972d183702327e2c0c9ee4a285ceaa27d71ac8f91`  
		Last Modified: Fri, 11 Dec 2026 00:40:59 GMT  
		Size: 1.3 KB (1296 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:eac742b611742526d27358b8558f7faca6631174737f415bfc0b1b39c3eec7c9`  
		Last Modified: Fri, 11 Dec 2026 00:40:59 GMT  
		Size: 1.3 KB (1315 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3ce2a62b5d1b412af2ef29fa33dcb111dba086ca6a89b0215206628d7c30fc36`  
		Last Modified: Fri, 11 Dec 2026 00:41:36 GMT  
		Size: 309.6 MB (309567485 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:514656f5358e820aba7ca5b00b89125c90d4959f7ecd4cee1266f004c2a360ff`  
		Last Modified: Fri, 11 Dec 2026 00:40:59 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
