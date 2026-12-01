## `julia:rc-windowsservercore`

```console
$ docker pull julia@sha256:f563279d94d96cd4d398c8d780cde564fd12865c26cac17ee34d00cd01cfa3a2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.33828; amd64
	-	windows version 10.0.20348.5873; amd64

### `julia:rc-windowsservercore` - windows version 10.0.26100.33828; amd64

```console
$ docker pull julia@sha256:1f0e91982667f11c45243e6672defb7c146f4faf0ed5e20a76727ff2c0a29800
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 GB (2633179750 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9f19a8ce14bdc5a296809296661941d0b0aab42ee0ebed4bfb40af3f64bae8f3`
-	Default Command: `["julia"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 11 Nov 2026 23:09:50 GMT
RUN Install update 10.0.26100.33828
# Tue, 01 Dec 2026 18:33:49 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 01 Dec 2026 18:33:50 GMT
ENV JULIA_VERSION=1.14.0-beta2
# Tue, 01 Dec 2026 18:33:51 GMT
ENV JULIA_URL=https://julialang-s3.julialang.org/bin/winnt/x64/1.14/julia-1.14.0-beta2-win64.exe
# Tue, 01 Dec 2026 18:33:53 GMT
ENV JULIA_SHA256=edcd1f217b2adfd2d4002e9d8440cd64373ef13f198e66c716506a20a31956b7
# Tue, 01 Dec 2026 18:36:06 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JULIA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JULIA_URL -OutFile 'julia.exe'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:JULIA_SHA256); 	if ((Get-FileHash julia.exe -Algorithm sha256).Hash -ne $env:JULIA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	Start-Process -Wait -NoNewWindow 		-FilePath '.\julia.exe' 		-ArgumentList @( 			'/SILENT', 			'/DIR=C:\julia' 		); 		Write-Host 'Removing ...'; 	Remove-Item julia.exe -Force; 		Write-Host 'Updating PATH ...'; 	$env:PATH = 'C:\julia\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ("julia --version") ...'; 	julia --version; 		Write-Host 'Complete.'
# Tue, 01 Dec 2026 18:36:06 GMT
CMD ["julia"]
```

-	Layers:
	-	`sha256:0938cf51b672b81c9804d1d5f0c57031c931f41b279270e84820c63642d6a3bd`  
		Last Modified: Tue, 10 Feb 2026 18:56:17 GMT  
		Size: 1.5 GB (1523059351 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9defc15cca887258ad49b1f75aa00c54b7a6a070717bc0cd09bcae97046b4b3c`  
		Last Modified: Fri, 13 Nov 2026 18:53:03 GMT  
		Size: 884.0 MB (884008369 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:99155d519426be0620dd367f2d558307f35632abb7c86bfbe76e364fe953f773`  
		Last Modified: Tue, 01 Dec 2026 18:36:18 GMT  
		Size: 1.3 KB (1304 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:751a9a86977bec9e736d7d36f3e55a4d1add81c4d6285cc12e1103f12d6abba3`  
		Last Modified: Tue, 01 Dec 2026 18:36:16 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:65e58aa7a0e54ee859e3c3bffceda4c018c552cb93c4dc1cae11e674e015263b`  
		Last Modified: Tue, 01 Dec 2026 18:36:16 GMT  
		Size: 1.3 KB (1304 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3dd2ac62b1d605cf30b2d0f6ee94a1bb7e68fffa06e5c5048d5b7fc5b1122c92`  
		Last Modified: Tue, 01 Dec 2026 18:36:16 GMT  
		Size: 1.3 KB (1282 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bedda4e8b6e81324f7e1231b14a9a2ea8e16297bc350d841d6e5833737c6aff6`  
		Last Modified: Tue, 01 Dec 2026 18:36:44 GMT  
		Size: 226.1 MB (226105590 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ac5dde9367cc4a361dc1d581291d0e913ae414765bedac521a017f10dc81d9ea`  
		Last Modified: Tue, 01 Dec 2026 18:36:16 GMT  
		Size: 1.3 KB (1258 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `julia:rc-windowsservercore` - windows version 10.0.20348.5873; amd64

```console
$ docker pull julia@sha256:bd049bc4d81bced04e796d5a1e1ee8df8ed89d52d25acd38ca6bcc99808ffb6b
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2472146787 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:89c61d7e045bf9bb65bd0e96a8d3d17df8e5266011e9fd86237bddd50285d8ec`
-	Default Command: `["julia"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Thu, 12 Nov 2026 02:40:01 GMT
RUN Install update 10.0.20348.5873
# Tue, 01 Dec 2026 18:34:33 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 01 Dec 2026 18:34:35 GMT
ENV JULIA_VERSION=1.14.0-beta2
# Tue, 01 Dec 2026 18:34:36 GMT
ENV JULIA_URL=https://julialang-s3.julialang.org/bin/winnt/x64/1.14/julia-1.14.0-beta2-win64.exe
# Tue, 01 Dec 2026 18:34:38 GMT
ENV JULIA_SHA256=edcd1f217b2adfd2d4002e9d8440cd64373ef13f198e66c716506a20a31956b7
# Tue, 01 Dec 2026 18:38:08 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JULIA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JULIA_URL -OutFile 'julia.exe'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:JULIA_SHA256); 	if ((Get-FileHash julia.exe -Algorithm sha256).Hash -ne $env:JULIA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	Start-Process -Wait -NoNewWindow 		-FilePath '.\julia.exe' 		-ArgumentList @( 			'/SILENT', 			'/DIR=C:\julia' 		); 		Write-Host 'Removing ...'; 	Remove-Item julia.exe -Force; 		Write-Host 'Updating PATH ...'; 	$env:PATH = 'C:\julia\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ("julia --version") ...'; 	julia --version; 		Write-Host 'Complete.'
# Tue, 01 Dec 2026 18:38:08 GMT
CMD ["julia"]
```

-	Layers:
	-	`sha256:3cc21a1b754848d23f00aa65cb94ec34c9a5dc6028b3aada42039c824738d02f`  
		Last Modified: Tue, 14 Oct 2025 18:58:34 GMT  
		Size: 1.5 GB (1489019076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:514cbd3dfae445158cf4fa5649b0749cf2aab51510ffee9cbb4a56b3d3adc7d4`  
		Last Modified: Fri, 13 Nov 2026 18:51:30 GMT  
		Size: 757.1 MB (757071602 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6f641301bdf4d4b18ce93ed9c550ed6f92fd6799faadcbdcd307057fcefc8878`  
		Last Modified: Tue, 01 Dec 2026 18:38:15 GMT  
		Size: 1.3 KB (1316 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b5af35eec23f15f639a6277bd3e56c1f18ee4eb3795023f86aac35881b0d66c3`  
		Last Modified: Tue, 01 Dec 2026 18:38:13 GMT  
		Size: 1.3 KB (1327 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:06972c7f1c7b30500a893ab3630315f058e59c0f71b4749564289059957ed0db`  
		Last Modified: Tue, 01 Dec 2026 18:38:13 GMT  
		Size: 1.3 KB (1331 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:72ef1a3d09766a759f4d8279d95796a2cab0b29e17b67e9166d6dfef1ac8c0be`  
		Last Modified: Tue, 01 Dec 2026 18:38:13 GMT  
		Size: 1.3 KB (1317 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2754ed93bc312bae043d59f04ce59cee59bd461e6124fc692b9ab99be4a777aa`  
		Last Modified: Tue, 01 Dec 2026 18:38:40 GMT  
		Size: 226.0 MB (226049502 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:864426ad1290fd46baabbfcd10661c82384109a66cdeb2ca1ab7b30c9f860c3f`  
		Last Modified: Tue, 01 Dec 2026 18:38:13 GMT  
		Size: 1.3 KB (1316 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
