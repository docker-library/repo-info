## `julia:rc-windowsservercore-ltsc2022`

```console
$ docker pull julia@sha256:d9c0773ea9e40be9d6c0a60efda0462d4576881cd4ab36e8a65f5a60f9389544
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6016; amd64

### `julia:rc-windowsservercore-ltsc2022` - windows version 10.0.20348.6016; amd64

```console
$ docker pull julia@sha256:343a8459fbc019be086e91c50f5ca414d116c45576f0c199cb7ea955672740de
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2487351315 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:72dc4bb8ff5e33b8edaafb00e2cb01c38655e52705d9967ebe50eb4c82fffd1b`
-	Default Command: `["julia"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Mon, 07 Dec 2026 01:50:05 GMT
RUN Install update 10.0.20348.6016
# Tue, 08 Dec 2026 22:10:39 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 22:10:41 GMT
ENV JULIA_VERSION=1.14.0-beta2
# Tue, 08 Dec 2026 22:10:43 GMT
ENV JULIA_URL=https://julialang-s3.julialang.org/bin/winnt/x64/1.14/julia-1.14.0-beta2-win64.exe
# Tue, 08 Dec 2026 22:10:44 GMT
ENV JULIA_SHA256=edcd1f217b2adfd2d4002e9d8440cd64373ef13f198e66c716506a20a31956b7
# Tue, 08 Dec 2026 22:12:51 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JULIA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JULIA_URL -OutFile 'julia.exe'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:JULIA_SHA256); 	if ((Get-FileHash julia.exe -Algorithm sha256).Hash -ne $env:JULIA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	Start-Process -Wait -NoNewWindow 		-FilePath '.\julia.exe' 		-ArgumentList @( 			'/SILENT', 			'/DIR=C:\julia' 		); 		Write-Host 'Removing ...'; 	Remove-Item julia.exe -Force; 		Write-Host 'Updating PATH ...'; 	$env:PATH = 'C:\julia\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ("julia --version") ...'; 	julia --version; 		Write-Host 'Complete.'
# Tue, 08 Dec 2026 22:12:52 GMT
CMD ["julia"]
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
	-	`sha256:f284ca22099d03fd49df0e7a8a956508f5196331a52bbc879e0752f8840a3dfc`  
		Last Modified: Tue, 08 Dec 2026 22:13:10 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:752df5c1f63aebb8508108aa68d2f5b7f366fa5ebd478747da2af2705ef848c3`  
		Last Modified: Tue, 08 Dec 2026 22:13:09 GMT  
		Size: 1.3 KB (1322 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:129e1300baf3e4d76c7dff3768d30be88446462821538a3cb12d2ea0acb52649`  
		Last Modified: Tue, 08 Dec 2026 22:13:09 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cf2be15a6fc853ea613e2c6c739e6bbabccf65979dc43dce7996249ecab38e78`  
		Last Modified: Tue, 08 Dec 2026 22:13:09 GMT  
		Size: 1.3 KB (1318 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9b46945405576889a708baf54ac3b5a6dba149dbf0c6b85db9444a2ff4e53d40`  
		Last Modified: Tue, 08 Dec 2026 22:13:34 GMT  
		Size: 226.1 MB (226066698 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e5bc395e89bdfba2dd41cc5d4f68d7be5b5b2f033ab8ed5314cb38f979f04314`  
		Last Modified: Tue, 08 Dec 2026 22:13:09 GMT  
		Size: 1.3 KB (1327 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
