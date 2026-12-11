## `julia:1-windowsservercore-ltsc2022`

```console
$ docker pull julia@sha256:03b58b885ce3977428d077c1019b63337e3d83219070b9c75cff1018d9e8933f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6016; amd64

### `julia:1-windowsservercore-ltsc2022` - windows version 10.0.20348.6016; amd64

```console
$ docker pull julia@sha256:e87b75efcf8cb9ddd35ad44ee27e869b7f21242fd2c05a23ac2c3b98bf4c4975
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 GB (2570840853 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3cb1afa3f73b1a54d3e3635acf15bf768b4e9850c6fb7fa70602b0371e741524`
-	Default Command: `["julia"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Mon, 07 Dec 2026 01:50:05 GMT
RUN Install update 10.0.20348.6016
# Thu, 10 Dec 2026 23:42:23 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Thu, 10 Dec 2026 23:42:25 GMT
ENV JULIA_VERSION=1.13.5
# Thu, 10 Dec 2026 23:42:26 GMT
ENV JULIA_URL=https://julialang-s3.julialang.org/bin/winnt/x64/1.13/julia-1.13.5-win64.exe
# Thu, 10 Dec 2026 23:42:27 GMT
ENV JULIA_SHA256=5be4c264a4e0da3602907d4981602acb16fec03708224411e1a3699762b99df8
# Thu, 10 Dec 2026 23:48:07 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JULIA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JULIA_URL -OutFile 'julia.exe'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:JULIA_SHA256); 	if ((Get-FileHash julia.exe -Algorithm sha256).Hash -ne $env:JULIA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	Start-Process -Wait -NoNewWindow 		-FilePath '.\julia.exe' 		-ArgumentList @( 			'/SILENT', 			'/DIR=C:\julia' 		); 		Write-Host 'Removing ...'; 	Remove-Item julia.exe -Force; 		Write-Host 'Updating PATH ...'; 	$env:PATH = 'C:\julia\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ("julia --version") ...'; 	julia --version; 		Write-Host 'Complete.'
# Thu, 10 Dec 2026 23:48:09 GMT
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
	-	`sha256:0af75f7ddc0e86f67ba76cf654602143f1ffc49deebd2175f890625182ae80d2`  
		Last Modified: Thu, 10 Dec 2026 23:48:16 GMT  
		Size: 1.3 KB (1328 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8b79a5c201a5657a8dacfd8495699ac073a116ab56218a32ac801bfdc565e60c`  
		Last Modified: Thu, 10 Dec 2026 23:48:14 GMT  
		Size: 1.3 KB (1327 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:62587f7f74f49cd7b4c9c4a922fd0b70d9cd8e57af1f0cc893753da613e1fa05`  
		Last Modified: Thu, 10 Dec 2026 23:48:14 GMT  
		Size: 1.3 KB (1297 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e3036f37093b683953ac088ae648713a19c8b1c1a1a13c431a11a9c51150504c`  
		Last Modified: Thu, 10 Dec 2026 23:48:14 GMT  
		Size: 1.3 KB (1311 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ee5ef05bb2bf9e9616a94fe53027b25ca0a02ca3c86d460497c8d453051546cd`  
		Last Modified: Thu, 10 Dec 2026 23:48:56 GMT  
		Size: 309.6 MB (309556230 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:73e1dbe84abb1e569b1e47b45b0c8cadc0dca31e0c4aec8f3458dac295e53ca2`  
		Last Modified: Thu, 10 Dec 2026 23:48:14 GMT  
		Size: 1.3 KB (1316 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
