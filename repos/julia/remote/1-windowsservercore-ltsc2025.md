## `julia:1-windowsservercore-ltsc2025`

```console
$ docker pull julia@sha256:c41168cc28135891d43164b1bc073ea9efc6f6f8f274b26b589528721dc396f7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34029; amd64

### `julia:1-windowsservercore-ltsc2025` - windows version 10.0.26100.34029; amd64

```console
$ docker pull julia@sha256:35847b8ce4fcc71efa7dae2be5c14ba9ae880cc6aec04a7dc444ff97a4ce0e54
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 GB (2727137824 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:066f433e3c798cedb947e9b8160b94e1554894190289a22102d8965aaadab34c`
-	Default Command: `["julia"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Sat, 05 Dec 2026 21:01:55 GMT
RUN Install update 10.0.26100.34029
# Thu, 10 Dec 2026 23:43:49 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Thu, 10 Dec 2026 23:43:51 GMT
ENV JULIA_VERSION=1.13.5
# Thu, 10 Dec 2026 23:43:53 GMT
ENV JULIA_URL=https://julialang-s3.julialang.org/bin/winnt/x64/1.13/julia-1.13.5-win64.exe
# Thu, 10 Dec 2026 23:43:54 GMT
ENV JULIA_SHA256=5be4c264a4e0da3602907d4981602acb16fec03708224411e1a3699762b99df8
# Thu, 10 Dec 2026 23:46:25 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JULIA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JULIA_URL -OutFile 'julia.exe'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:JULIA_SHA256); 	if ((Get-FileHash julia.exe -Algorithm sha256).Hash -ne $env:JULIA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	Start-Process -Wait -NoNewWindow 		-FilePath '.\julia.exe' 		-ArgumentList @( 			'/SILENT', 			'/DIR=C:\julia' 		); 		Write-Host 'Removing ...'; 	Remove-Item julia.exe -Force; 		Write-Host 'Updating PATH ...'; 	$env:PATH = 'C:\julia\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ("julia --version") ...'; 	julia --version; 		Write-Host 'Complete.'
# Thu, 10 Dec 2026 23:46:26 GMT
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
	-	`sha256:85fde42d401b93379b1650e33590b354223312a6b816185751b1ca3475e199f6`  
		Last Modified: Thu, 10 Dec 2026 23:46:34 GMT  
		Size: 1.4 KB (1350 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b9f4a28ef972776994a7121e1c4cab0ac6202d44bcb059b21f17c96db79aaf22`  
		Last Modified: Thu, 10 Dec 2026 23:46:32 GMT  
		Size: 1.3 KB (1321 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8349b609e8e215cf0cfe6fbcda3cf4cea427102d8e06354684e35a4d57c865ef`  
		Last Modified: Thu, 10 Dec 2026 23:46:32 GMT  
		Size: 1.3 KB (1281 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:530e3e4280eb1a8675b22bc217161ab8cbeadb2acad2df2b90ea571e85a0eedc`  
		Last Modified: Thu, 10 Dec 2026 23:46:32 GMT  
		Size: 1.3 KB (1283 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a1e8e8173401ca15efeca46b9101a4f1ff70f1b3391668e40d43ccc87a39e6d7`  
		Last Modified: Thu, 10 Dec 2026 23:47:15 GMT  
		Size: 309.6 MB (309574844 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:264b2f8e36780e3c7007cc1f239a36dfd36b9991c4304c1f2745e7d6a4f70625`  
		Last Modified: Thu, 10 Dec 2026 23:46:32 GMT  
		Size: 1.3 KB (1304 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
