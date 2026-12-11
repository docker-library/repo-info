## `pypy:2-8-windowsservercore-ltsc2022`

```console
$ docker pull pypy@sha256:109c5a751c0e24762c9c8e6e7779b18313f5ab3e0e407efc2ad091363eac486d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `pypy:2-8-windowsservercore-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull pypy@sha256:b69af1dd57dc460589d2cfc86587d3a870fd85c8795850e96bcd74944c4ce22d
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2303469080 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ee1a0a57d22de429cf6f3edce6c37bd6afed76bdcc7c82f3411ceaaa17c9a03b`
-	Default Command: `["pypy"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Fri, 11 Dec 2026 00:35:28 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 01:02:59 GMT
ENV PYTHONIOENCODING=UTF-8
# Fri, 11 Dec 2026 01:03:04 GMT
RUN $newPath = ('C:\pypy;C:\pypy\Scripts;{0}' -f $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	[Environment]::SetEnvironmentVariable('PATH', $newPath, [EnvironmentVariableTarget]::Machine); 	Write-Host 'Complete.'
# Fri, 11 Dec 2026 01:03:15 GMT
RUN $url = 'https://download.microsoft.com/download/6/A/A/6AA4EDFF-645B-48C5-81CC-ED5963AEAD48/vc_redist.x64.exe'; 	Write-Host ('Downloading {0} ...' -f $url); 	Invoke-WebRequest -Uri $url -OutFile 'vc.exe'; 		$sha256 = 'da66717784c192f1004e856bbcf7b3e13b7bf3ea45932c48e4c9b9a50ca80965'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $sha256); 	if ((Get-FileHash vc.exe -Algorithm sha256).Hash -ne $sha256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	Start-Process 		-NoNewWindow 		-Wait 		-FilePath .\vc.exe 		-ArgumentList @( 			'/install', 			'/quiet', 			'/norestart' 		); 		Write-Host 'Removing ...'; 	Remove-Item vc.exe -Force; 		Write-Host 'Complete.'
# Fri, 11 Dec 2026 01:03:16 GMT
ENV PYPY_VERSION=8.1.1
# Fri, 11 Dec 2026 01:03:44 GMT
RUN $url = 'https://downloads.python.org/pypy/pypy2.7-v8.1.1-win64.zip'; 	Write-Host ('Downloading {0} ...' -f $url); 	Invoke-WebRequest -Uri $url -OutFile 'pypy.zip'; 		$sha256 = '59bb8a0ec7d42bb0fbf45eee84a405d518a30d6e210fd0e8746f390788a85f84'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $sha256); 	if ((Get-FileHash pypy.zip -Algorithm sha256).Hash -ne $sha256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	Expand-Archive pypy.zip -DestinationPath C:\; 		Write-Host 'Removing ...'; 	Remove-Item pypy.zip -Force; 		Write-Host 'Renaming ...'; 	Rename-Item -Path C:\pypy2.7-v8.1.1-win64 -NewName C:\pypy; 		Write-Host 'Verifying install ("pypy --version") ...'; 	pypy --version; 		Write-Host 'Installing pip ...'; 	pypy -m ensurepip --default-pip; 		Write-Host 'Verifying pip install ...'; 	pip --version; 		Write-Host 'Installing "wheel" (backwards compat) ...'; 	pip install --disable-pip-version-check --no-cache-dir --no-compile 'wheel<0.46'; 		Write-Host 'Cleanup install ...'; 	Get-ChildItem 		-Path C:\pypy 		-Include @( 'test', 'tests' ) 		-Directory 		-Recurse 		| Remove-Item -Force -Recurse; 	Get-ChildItem 		-Path C:\pypy 		-Include @( '*.pyc', '*.pyo' ) 		-File 		-Recurse 		| Remove-Item -Force; 		Write-Host 'Complete.'
# Fri, 11 Dec 2026 01:03:44 GMT
CMD ["pypy"]
```

-	Layers:
	-	`sha256:3cc21a1b754848d23f00aa65cb94ec34c9a5dc6028b3aada42039c824738d02f`  
		Last Modified: Tue, 14 Oct 2025 18:58:34 GMT  
		Size: 1.5 GB (1489019076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:781e36545d6f08e33a84789a6f358b9dfa4f7cef6f2a7b71e85cd631a86d24b6`  
		Last Modified: Thu, 10 Dec 2026 19:19:15 GMT  
		Size: 772.3 MB (772343815 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:806536c6a2c63e68dc7e8d4cb837bcee2d60479638b52e1f40fce5becf479ae3`  
		Last Modified: Fri, 11 Dec 2026 00:41:00 GMT  
		Size: 1.3 KB (1348 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fcfb80ecdbad4b46e611e874e35b138008e1a9c9c91add46b1eb232eee7e4af1`  
		Last Modified: Fri, 11 Dec 2026 01:03:51 GMT  
		Size: 1.3 KB (1297 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e36884fbc02bc26f20bd66da3ecabc91e69a01d02c864e1f2c3f1ce4eb678a5f`  
		Last Modified: Fri, 11 Dec 2026 01:03:50 GMT  
		Size: 343.5 KB (343498 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9711a8d286800aeed2de1c9ab45959fa80fe73ec28b3025aeab26bb28e01174d`  
		Last Modified: Fri, 11 Dec 2026 01:03:54 GMT  
		Size: 15.5 MB (15516783 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:16cbf70e53f9a2444575edec0c9e952c2eaa62447d2b19043540ffb6d8d94fc5`  
		Last Modified: Fri, 11 Dec 2026 01:03:49 GMT  
		Size: 1.3 KB (1329 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c3bea94a868b03e833df45033d0eba89abd4d626d4414c649edc9c54a4cf226e`  
		Last Modified: Fri, 11 Dec 2026 01:03:53 GMT  
		Size: 26.2 MB (26240619 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4855354f4becd63f7ff8d3bbab106b30826eb460ab41bfaa1f4ed3f5c9c4ba1f`  
		Last Modified: Fri, 11 Dec 2026 01:03:49 GMT  
		Size: 1.3 KB (1315 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
