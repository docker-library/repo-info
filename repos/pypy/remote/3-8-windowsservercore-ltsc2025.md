## `pypy:3-8-windowsservercore-ltsc2025`

```console
$ docker pull pypy@sha256:8a27031ec99ae49a263569ddd6cc06f2eae5f70a407d4cfdd7045c1add8f6030
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34029; amd64

### `pypy:3-8-windowsservercore-ltsc2025` - windows version 10.0.26100.34029; amd64

```console
$ docker pull pypy@sha256:a9b3102ad0f8891848acd6928626ddf5a81671ce326945ad6e41dcfdc4ef3953
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2462371263 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ef6d0d69e82c41762a680c36b3d647521474c8605fae712938da34525ff997df`
-	Default Command: `["pypy"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Sat, 05 Dec 2026 21:01:55 GMT
RUN Install update 10.0.26100.34029
# Tue, 08 Dec 2026 22:04:24 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 22:21:21 GMT
RUN $newPath = ('C:\pypy;C:\pypy\Scripts;{0}' -f $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	[Environment]::SetEnvironmentVariable('PATH', $newPath, [EnvironmentVariableTarget]::Machine); 	Write-Host 'Complete.'
# Tue, 08 Dec 2026 22:21:31 GMT
RUN $url = 'https://download.microsoft.com/download/6/A/A/6AA4EDFF-645B-48C5-81CC-ED5963AEAD48/vc_redist.x64.exe'; 	Write-Host ('Downloading {0} ...' -f $url); 	Invoke-WebRequest -Uri $url -OutFile 'vc.exe'; 		$sha256 = 'da66717784c192f1004e856bbcf7b3e13b7bf3ea45932c48e4c9b9a50ca80965'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $sha256); 	if ((Get-FileHash vc.exe -Algorithm sha256).Hash -ne $sha256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	Start-Process 		-NoNewWindow 		-Wait 		-FilePath .\vc.exe 		-ArgumentList @( 			'/install', 			'/quiet', 			'/norestart' 		); 		Write-Host 'Removing ...'; 	Remove-Item vc.exe -Force; 		Write-Host 'Complete.'
# Tue, 08 Dec 2026 22:21:31 GMT
ENV PYPY_VERSION=8.1.1
# Tue, 08 Dec 2026 22:22:03 GMT
RUN $url = 'https://downloads.python.org/pypy/pypy3.12-v8.1.1-win64.zip'; 	Write-Host ('Downloading {0} ...' -f $url); 	Invoke-WebRequest -Uri $url -OutFile 'pypy.zip'; 		$sha256 = '39b99a9d44966eb7e3daddb62263667d36015d8a6cb781f66a98e9e5c6791db7'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $sha256); 	if ((Get-FileHash pypy.zip -Algorithm sha256).Hash -ne $sha256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	Expand-Archive pypy.zip -DestinationPath C:\; 		Write-Host 'Removing ...'; 	Remove-Item pypy.zip -Force; 		Write-Host 'Renaming ...'; 	Rename-Item -Path C:\pypy3.12-v8.1.1-win64 -NewName C:\pypy; 		Write-Host 'Verifying install ("pypy --version") ...'; 	pypy --version; 		Write-Host 'Installing pip ...'; 	pypy -m ensurepip --default-pip; 		Write-Host 'Verifying pip install ...'; 	pip --version; 		Write-Host 'Cleanup install ...'; 	Get-ChildItem 		-Path C:\pypy 		-Include @( 'test', 'tests' ) 		-Directory 		-Recurse 		| Remove-Item -Force -Recurse; 	Get-ChildItem 		-Path C:\pypy 		-Include @( '*.pyc', '*.pyo' ) 		-File 		-Recurse 		| Remove-Item -Force; 		Write-Host 'Complete.'
# Tue, 08 Dec 2026 22:22:04 GMT
CMD ["pypy"]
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
	-	`sha256:b769655d237ee88964048d3f7c95ffed2847d281e59d53edfd2e3c9770f81b3c`  
		Last Modified: Tue, 08 Dec 2026 22:05:13 GMT  
		Size: 1.3 KB (1288 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c23700752998d948732f158e5721b78dd4f8429faa5ca1601a93111449c00a62`  
		Last Modified: Tue, 08 Dec 2026 22:22:09 GMT  
		Size: 358.4 KB (358386 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d05753e504414994204ca2d9730109b61192f3bf7565f5b8f82f9b63a3522608`  
		Last Modified: Tue, 08 Dec 2026 22:22:11 GMT  
		Size: 15.5 MB (15535302 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1392c633e86c6e515a8220bb950f067199ab72ce0b4f029726f44a87de2e49e6`  
		Last Modified: Tue, 08 Dec 2026 22:22:09 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c70f2e2016f405982bd73f6f9b3bee1dfa064c2cb843bec57e52ac671846762c`  
		Last Modified: Tue, 08 Dec 2026 22:22:13 GMT  
		Size: 28.9 MB (28917267 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ce00b44818b74178953845619f32f4859438206dfd19ef864b6757b9c5cac6e0`  
		Last Modified: Tue, 08 Dec 2026 22:22:09 GMT  
		Size: 1.3 KB (1285 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
