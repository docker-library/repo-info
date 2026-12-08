## `hylang:1-pypy3.12-windowsservercore-ltsc2022`

```console
$ docker pull hylang@sha256:de07944ea56bf942c7eff15152579fb8129e5f95ccd31ee6a5adbb46c41a3711
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.5873; amd64

### `hylang:1-pypy3.12-windowsservercore-ltsc2022` - windows version 10.0.20348.5873; amd64

```console
$ docker pull hylang@sha256:87b25b614da29305362db32dbf68c325b1a8a76e472f1c2a49c4b21e7ffc3122
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2297458562 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:afb877ecbf3fb1a11424cb1936f1b8135775946f060a706e1b9f3557f647e363`
-	Default Command: `["hy"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Thu, 12 Nov 2026 02:40:01 GMT
RUN Install update 10.0.20348.5873
# Tue, 08 Dec 2026 19:54:42 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 19:56:11 GMT
RUN $newPath = ('C:\pypy;C:\pypy\Scripts;{0}' -f $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	[Environment]::SetEnvironmentVariable('PATH', $newPath, [EnvironmentVariableTarget]::Machine); 	Write-Host 'Complete.'
# Tue, 08 Dec 2026 19:56:52 GMT
RUN $url = 'https://download.microsoft.com/download/6/A/A/6AA4EDFF-645B-48C5-81CC-ED5963AEAD48/vc_redist.x64.exe'; 	Write-Host ('Downloading {0} ...' -f $url); 	Invoke-WebRequest -Uri $url -OutFile 'vc.exe'; 		$sha256 = 'da66717784c192f1004e856bbcf7b3e13b7bf3ea45932c48e4c9b9a50ca80965'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $sha256); 	if ((Get-FileHash vc.exe -Algorithm sha256).Hash -ne $sha256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	Start-Process 		-NoNewWindow 		-Wait 		-FilePath .\vc.exe 		-ArgumentList @( 			'/install', 			'/quiet', 			'/norestart' 		); 		Write-Host 'Removing ...'; 	Remove-Item vc.exe -Force; 		Write-Host 'Complete.'
# Tue, 08 Dec 2026 19:56:53 GMT
ENV PYPY_VERSION=8.1.1
# Tue, 08 Dec 2026 19:57:41 GMT
RUN $url = 'https://downloads.python.org/pypy/pypy3.12-v8.1.1-win64.zip'; 	Write-Host ('Downloading {0} ...' -f $url); 	Invoke-WebRequest -Uri $url -OutFile 'pypy.zip'; 		$sha256 = '39b99a9d44966eb7e3daddb62263667d36015d8a6cb781f66a98e9e5c6791db7'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $sha256); 	if ((Get-FileHash pypy.zip -Algorithm sha256).Hash -ne $sha256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	Expand-Archive pypy.zip -DestinationPath C:\; 		Write-Host 'Removing ...'; 	Remove-Item pypy.zip -Force; 		Write-Host 'Renaming ...'; 	Rename-Item -Path C:\pypy3.12-v8.1.1-win64 -NewName C:\pypy; 		Write-Host 'Verifying install ("pypy --version") ...'; 	pypy --version; 		Write-Host 'Installing pip ...'; 	pypy -m ensurepip --default-pip; 		Write-Host 'Verifying pip install ...'; 	pip --version; 		Write-Host 'Cleanup install ...'; 	Get-ChildItem 		-Path C:\pypy 		-Include @( 'test', 'tests' ) 		-Directory 		-Recurse 		| Remove-Item -Force -Recurse; 	Get-ChildItem 		-Path C:\pypy 		-Include @( '*.pyc', '*.pyo' ) 		-File 		-Recurse 		| Remove-Item -Force; 		Write-Host 'Complete.'
# Tue, 08 Dec 2026 19:57:42 GMT
CMD ["pypy"]
# Tue, 08 Dec 2026 20:22:07 GMT
ENV HY_VERSION=1.3.1
# Tue, 08 Dec 2026 20:22:08 GMT
ENV HYRULE_VERSION=1.1.0
# Tue, 08 Dec 2026 20:23:03 GMT
RUN pip install --no-cache-dir ('hy == {0}' -f $env:HY_VERSION) ('hyrule == {0}' -f $env:HYRULE_VERSION)
# Tue, 08 Dec 2026 20:23:04 GMT
CMD ["hy"]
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
	-	`sha256:2bfef8238da42bdcbb162ef5ac6a6e3d1e5bcfbdf5631a198ff79e1412f8e7be`  
		Last Modified: Tue, 08 Dec 2026 19:57:48 GMT  
		Size: 1.3 KB (1314 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ca1e3d0010e2a5d53239eb0d0b842c08be4597454729ae9ab5fbd54fc66ca66d`  
		Last Modified: Tue, 08 Dec 2026 19:57:48 GMT  
		Size: 359.9 KB (359949 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:332a62148df8dfb5dc927184a2365aa3bcb79d0ed679d54bb3dc2c0e9bf42076`  
		Last Modified: Tue, 08 Dec 2026 19:57:52 GMT  
		Size: 15.5 MB (15499512 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3db570ad2e514795572e441b31c2c6d6badfc8ffdb62a18d57c03043507b4ed5`  
		Last Modified: Tue, 08 Dec 2026 19:57:47 GMT  
		Size: 1.3 KB (1291 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3c3f3ea291e8e28e5f48577b6e7e70bd17a1db432dcca3d0ed8537c0b5c4834c`  
		Last Modified: Tue, 08 Dec 2026 19:57:51 GMT  
		Size: 28.9 MB (28880553 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:048836598394f09cc7afc821ee80708fd77d883df31abb6d5160d7c754ec7885`  
		Last Modified: Tue, 08 Dec 2026 19:57:47 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fab9dc78695d301a43ab663d17d107a793b4ca5594af9092bb0e55e09476627e`  
		Last Modified: Tue, 08 Dec 2026 20:23:08 GMT  
		Size: 1.3 KB (1296 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:26a99d0eb6e9ceed8d770f08d8e9dbe5cfe288c43bc50f47edb51564a5dc1e3c`  
		Last Modified: Tue, 08 Dec 2026 20:23:08 GMT  
		Size: 1.3 KB (1295 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:143948e4dc15c3e9985d38293d94934af15391010f18b1ddab02f7a3cd17f490`  
		Last Modified: Tue, 08 Dec 2026 20:23:09 GMT  
		Size: 6.6 MB (6620020 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:25dacaeca142cbb87eabdb97ef0f7a129eabb6713d3f605be654831db46ae8d3`  
		Last Modified: Tue, 08 Dec 2026 20:23:08 GMT  
		Size: 1.3 KB (1335 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
