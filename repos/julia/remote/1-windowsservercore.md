## `julia:1-windowsservercore`

```console
$ docker pull julia@sha256:f8b7faa0c3d06c99a3b5123e33600281ab0e1a5370d198a1e526820d72eaedb8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34029; amd64
	-	windows version 10.0.20348.6016; amd64

### `julia:1-windowsservercore` - windows version 10.0.26100.34029; amd64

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

### `julia:1-windowsservercore` - windows version 10.0.20348.6016; amd64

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
