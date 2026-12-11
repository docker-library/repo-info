## `hylang:1-python3.15-windowsservercore-ltsc2022`

```console
$ docker pull hylang@sha256:bd7f9de7452f130c70336d4048dcc62b6d677fca9dddc41aa8be1920dcc71e0c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `hylang:1-python3.15-windowsservercore-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull hylang@sha256:a2c5c4152706ecbd4f63838616011332b37923b378577eb9782a428f1f6cd705
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2342559899 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:685940afd87215fe3c5b23f338d37a3a95eb056cec1b4ee71ada654fa90988a8`
-	Default Command: `["hy"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Fri, 11 Dec 2026 00:35:03 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 01:03:33 GMT
ENV PYTHONIOENCODING=UTF-8
# Fri, 11 Dec 2026 01:03:34 GMT
ENV PYTHON_VERSION=3.15.3
# Fri, 11 Dec 2026 01:03:34 GMT
ENV PYTHON_SHA256=fe13ff24929b14629d05df373260205465162c847e940ecd00afe7a30b182403
# Fri, 11 Dec 2026 01:04:17 GMT
RUN $url = 'https://www.python.org/ftp/python/3.15.3/python-3.15.3-amd64.exe'; 	Write-Host ('Downloading {0} ...' -f $url); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $url -OutFile 'python.exe'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:PYTHON_SHA256); 	if ((Get-FileHash python.exe -Algorithm sha256).Hash -ne $env:PYTHON_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	$exitCode = (Start-Process python.exe -Wait -NoNewWindow -PassThru 		-ArgumentList @( 			'/quiet', 			'InstallAllUsers=1', 			'TargetDir=C:\Python', 			'PrependPath=1', 			'Shortcuts=0', 			'Include_doc=0', 			'Include_pip=1', 			'Include_test=0' 		) 	).ExitCode; 	if ($exitCode -ne 0) { 		Write-Host ('Running python installer failed with exit code: {0}' -f $exitCode); 		Get-ChildItem $env:TEMP | Sort-Object -Descending -Property LastWriteTime | Select-Object -First 1 | Get-Content; 		exit $exitCode; 	} 		$env:PATH = [Environment]::GetEnvironmentVariable('PATH', [EnvironmentVariableTarget]::Machine); 		Write-Host 'Removing ...'; 	Remove-Item python.exe -Force; 	Remove-Item $env:TEMP/Python*.log -Force; 		Write-Host 'Verifying install ("python --version") ...'; 	python --version; 		$env:PYTHONDONTWRITEBYTECODE = '1'; 		Write-Host 'Verifying pip install ...'; 	pip --version; 		Write-Host 'Complete.'
# Fri, 11 Dec 2026 01:04:18 GMT
CMD ["python"]
# Fri, 11 Dec 2026 01:36:29 GMT
ENV HY_VERSION=1.3.1
# Fri, 11 Dec 2026 01:36:29 GMT
ENV HYRULE_VERSION=1.1.0
# Fri, 11 Dec 2026 01:36:53 GMT
RUN pip install --no-cache-dir ('hy == {0}' -f $env:HY_VERSION) ('hyrule == {0}' -f $env:HYRULE_VERSION)
# Fri, 11 Dec 2026 01:36:53 GMT
CMD ["hy"]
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
	-	`sha256:bf5792b8f92467f7c1346412e895eae6a03fd3389ce6e0d2ba6a7a1df84ebd7e`  
		Last Modified: Fri, 11 Dec 2026 00:37:06 GMT  
		Size: 1.3 KB (1323 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:84f375c92442aed2ac29e4e31716a4f286c60a1099da8fccc9a92d551cfd5b62`  
		Last Modified: Fri, 11 Dec 2026 01:04:22 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b7579c2de8495c5d690477473652ca8cda883d9d25b34a7b4e1798c0b1250708`  
		Last Modified: Fri, 11 Dec 2026 01:04:22 GMT  
		Size: 1.3 KB (1320 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7a20613a695946fe9824ce332d385de609ddbb060ecce5fdad07611b74ba2a64`  
		Last Modified: Fri, 11 Dec 2026 01:04:22 GMT  
		Size: 1.3 KB (1318 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:29389f034aaf849db98010b7756fa6691f1a4a34bde45be2e6e3e94be4a05267`  
		Last Modified: Fri, 11 Dec 2026 01:04:27 GMT  
		Size: 73.0 MB (73017183 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5a501831d783cd7930fc2bec8e589bfaee9e9a07aae8b328850909a4576009fa`  
		Last Modified: Fri, 11 Dec 2026 01:04:22 GMT  
		Size: 1.3 KB (1299 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0df340b129c21673199949ef479c80370e992c9f20744232bf4ddaf9ff37375b`  
		Last Modified: Fri, 11 Dec 2026 01:36:58 GMT  
		Size: 1.3 KB (1320 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2d964539921ea2421be9c84ae39bb8caa83f57e2a006e23fbbafab453c2adb00`  
		Last Modified: Fri, 11 Dec 2026 01:36:57 GMT  
		Size: 1.3 KB (1295 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2b7a6a5c9143d0ad429132a16c5002893c874c538e48fa2518c2eae958dff5c7`  
		Last Modified: Fri, 11 Dec 2026 01:36:59 GMT  
		Size: 8.2 MB (8169310 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:663c41ed4b6770d7a57c5a0119da94bf92a01c5829aad3c5c8dfa6d573ebc8e0`  
		Last Modified: Fri, 11 Dec 2026 01:36:58 GMT  
		Size: 1.3 KB (1321 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
