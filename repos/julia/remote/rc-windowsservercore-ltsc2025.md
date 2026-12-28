## `julia:rc-windowsservercore-ltsc2025`

```console
$ docker pull julia@sha256:fbf28e7b3ebc05b242f9bb6b58714b06866fbde586eccd68825d08067aba2b9b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34034; amd64

### `julia:rc-windowsservercore-ltsc2025` - windows version 10.0.26100.34034; amd64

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
