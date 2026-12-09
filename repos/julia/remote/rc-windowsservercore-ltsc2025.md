## `julia:rc-windowsservercore-ltsc2025`

```console
$ docker pull julia@sha256:baebf88e69254b8c6d55dd25ec5a937a96eda9dc740d4de6b1010076d6daff7c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34029; amd64

### `julia:rc-windowsservercore-ltsc2025` - windows version 10.0.26100.34029; amd64

```console
$ docker pull julia@sha256:809ecd4c969fe8da2c9e66e04e77672eda1c4ba6b41efe914ac9f32ceaa73c19
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 GB (2643655381 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:764a552a7f186a31fe46aedd0ee8fc6c3b71dd96592b3a0f8e327fc9893aa176`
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
ENV JULIA_VERSION=1.14.0-beta2
# Tue, 08 Dec 2026 22:11:30 GMT
ENV JULIA_URL=https://julialang-s3.julialang.org/bin/winnt/x64/1.14/julia-1.14.0-beta2-win64.exe
# Tue, 08 Dec 2026 22:11:31 GMT
ENV JULIA_SHA256=edcd1f217b2adfd2d4002e9d8440cd64373ef13f198e66c716506a20a31956b7
# Tue, 08 Dec 2026 22:12:43 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JULIA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JULIA_URL -OutFile 'julia.exe'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:JULIA_SHA256); 	if ((Get-FileHash julia.exe -Algorithm sha256).Hash -ne $env:JULIA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	Start-Process -Wait -NoNewWindow 		-FilePath '.\julia.exe' 		-ArgumentList @( 			'/SILENT', 			'/DIR=C:\julia' 		); 		Write-Host 'Removing ...'; 	Remove-Item julia.exe -Force; 		Write-Host 'Updating PATH ...'; 	$env:PATH = 'C:\julia\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ("julia --version") ...'; 	julia --version; 		Write-Host 'Complete.'
# Tue, 08 Dec 2026 22:12:44 GMT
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
	-	`sha256:fe7081632dbb8e16856c85f28737e43209eab40f323fcd3d4f8204693ef1de11`  
		Last Modified: Tue, 08 Dec 2026 22:12:53 GMT  
		Size: 1.3 KB (1279 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:be6d3b2be900df1d37ebaa7eee77d87d9c8829f6a497c3f0c487d907a2eb8ca6`  
		Last Modified: Tue, 08 Dec 2026 22:12:52 GMT  
		Size: 1.3 KB (1299 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:53a0b8127e20c5793db80fc4d29a16b61e0d7b4b1d177eba50d653baf660539a`  
		Last Modified: Tue, 08 Dec 2026 22:12:52 GMT  
		Size: 1.3 KB (1286 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:db5bc29a2d6d7e62aed18633ebc3ac7b205fbf0a0d0cb6e6e59e8d208deec44d`  
		Last Modified: Tue, 08 Dec 2026 22:12:52 GMT  
		Size: 1.3 KB (1280 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:dfc8783c42354100c3a88edaae2c98bf1fa4c23abdecd918bd2480f49672553c`  
		Last Modified: Tue, 08 Dec 2026 22:13:20 GMT  
		Size: 226.1 MB (226092511 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:82f03ac7aa579ee37a14712805720601d888e94aa90c53cdb1ad33da119e94af`  
		Last Modified: Tue, 08 Dec 2026 22:12:52 GMT  
		Size: 1.3 KB (1285 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
