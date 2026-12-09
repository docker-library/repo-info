## `julia:1-windowsservercore-ltsc2025`

```console
$ docker pull julia@sha256:4ce6937769857c7b8ea1d9c7464ea05392efa704ebe73998a90582a33617dcd6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34029; amd64

### `julia:1-windowsservercore-ltsc2025` - windows version 10.0.26100.34029; amd64

```console
$ docker pull julia@sha256:ab80725b461387771609e4715bff5f6e8a76a9d7a47666ec3a177792cb8d063f
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 GB (2727181673 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:70b3f80eb90f30cdef0fcbe91ee8f817f894a8c78a627c4c1f228bbe596b0583`
-	Default Command: `["julia"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Sat, 05 Dec 2026 21:01:55 GMT
RUN Install update 10.0.26100.34029
# Tue, 08 Dec 2026 22:11:28 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 22:11:29 GMT
ENV JULIA_VERSION=1.13.4
# Tue, 08 Dec 2026 22:11:30 GMT
ENV JULIA_URL=https://julialang-s3.julialang.org/bin/winnt/x64/1.13/julia-1.13.4-win64.exe
# Tue, 08 Dec 2026 22:11:31 GMT
ENV JULIA_SHA256=3c8379cc34b51616b9d2b3014c75c57f14afd3ea940bf540cbdf9ae339224b58
# Tue, 08 Dec 2026 22:13:04 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JULIA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JULIA_URL -OutFile 'julia.exe'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:JULIA_SHA256); 	if ((Get-FileHash julia.exe -Algorithm sha256).Hash -ne $env:JULIA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	Start-Process -Wait -NoNewWindow 		-FilePath '.\julia.exe' 		-ArgumentList @( 			'/SILENT', 			'/DIR=C:\julia' 		); 		Write-Host 'Removing ...'; 	Remove-Item julia.exe -Force; 		Write-Host 'Updating PATH ...'; 	$env:PATH = 'C:\julia\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ("julia --version") ...'; 	julia --version; 		Write-Host 'Complete.'
# Tue, 08 Dec 2026 22:13:05 GMT
CMD ["julia"]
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
	-	`sha256:187862e1f6d9ccd44305d9cd2145ba519ca971429f98c65388c6805e0509525a`  
		Last Modified: Tue, 08 Dec 2026 22:13:15 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a9c4993585dc2bf7a1f03fa1a7cd7c61390bcfb24d478808850fe0d8bd8177d4`  
		Last Modified: Tue, 08 Dec 2026 22:13:14 GMT  
		Size: 1.3 KB (1281 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2eaf80f9e8ff1589e8814e65fb4336766bf41da51beb3e7f6ef3764bc6ae2076`  
		Last Modified: Tue, 08 Dec 2026 22:13:13 GMT  
		Size: 1.3 KB (1279 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:16b821473851d738a21ee8d0dd2829fa46cf49ef333dc4a48fa23090e7f952e5`  
		Last Modified: Tue, 08 Dec 2026 22:13:14 GMT  
		Size: 1.3 KB (1281 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:14bb8bfd040dbe4df0f60a62baa4aad13aa3d45de8e89c324aa0367e6f5ab900`  
		Last Modified: Tue, 08 Dec 2026 22:13:54 GMT  
		Size: 309.6 MB (309618799 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:74791bd03b8c1d2f0d3ec1962544179aa2acf153eeaeef7d2a5c37900b84c4f0`  
		Last Modified: Tue, 08 Dec 2026 22:13:14 GMT  
		Size: 1.3 KB (1300 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
