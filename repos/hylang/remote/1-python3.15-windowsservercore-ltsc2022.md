## `hylang:1-python3.15-windowsservercore-ltsc2022`

```console
$ docker pull hylang@sha256:1636a64359410097ee809211c3b9c65d1f186d664d6680c0929ab07137c0f272
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6016; amd64

### `hylang:1-python3.15-windowsservercore-ltsc2022` - windows version 10.0.20348.6016; amd64

```console
$ docker pull hylang@sha256:4346a4fb9d06899b722de2b83ff278faa6258c159f2d0081b325d1777632e84e
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2342439069 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f85ffca00865b295afc59412497f680d4ee8890bba5326da1c6641b41d5b3e25`
-	Default Command: `["hy"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Mon, 07 Dec 2026 01:50:05 GMT
RUN Install update 10.0.20348.6016
# Tue, 08 Dec 2026 22:08:43 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 22:50:44 GMT
ENV PYTHONIOENCODING=UTF-8
# Tue, 08 Dec 2026 22:50:44 GMT
ENV PYTHON_VERSION=3.15.3
# Tue, 08 Dec 2026 22:50:45 GMT
ENV PYTHON_SHA256=fe13ff24929b14629d05df373260205465162c847e940ecd00afe7a30b182403
# Tue, 08 Dec 2026 22:51:23 GMT
RUN $url = 'https://www.python.org/ftp/python/3.15.3/python-3.15.3-amd64.exe'; 	Write-Host ('Downloading {0} ...' -f $url); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $url -OutFile 'python.exe'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:PYTHON_SHA256); 	if ((Get-FileHash python.exe -Algorithm sha256).Hash -ne $env:PYTHON_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	$exitCode = (Start-Process python.exe -Wait -NoNewWindow -PassThru 		-ArgumentList @( 			'/quiet', 			'InstallAllUsers=1', 			'TargetDir=C:\Python', 			'PrependPath=1', 			'Shortcuts=0', 			'Include_doc=0', 			'Include_pip=1', 			'Include_test=0' 		) 	).ExitCode; 	if ($exitCode -ne 0) { 		Write-Host ('Running python installer failed with exit code: {0}' -f $exitCode); 		Get-ChildItem $env:TEMP | Sort-Object -Descending -Property LastWriteTime | Select-Object -First 1 | Get-Content; 		exit $exitCode; 	} 		$env:PATH = [Environment]::GetEnvironmentVariable('PATH', [EnvironmentVariableTarget]::Machine); 		Write-Host 'Removing ...'; 	Remove-Item python.exe -Force; 	Remove-Item $env:TEMP/Python*.log -Force; 		Write-Host 'Verifying install ("python --version") ...'; 	python --version; 		$env:PYTHONDONTWRITEBYTECODE = '1'; 		Write-Host 'Verifying pip install ...'; 	pip --version; 		Write-Host 'Complete.'
# Tue, 08 Dec 2026 22:51:23 GMT
CMD ["python"]
# Tue, 08 Dec 2026 23:20:38 GMT
ENV HY_VERSION=1.3.1
# Tue, 08 Dec 2026 23:20:39 GMT
ENV HYRULE_VERSION=1.1.0
# Tue, 08 Dec 2026 23:21:03 GMT
RUN pip install --no-cache-dir ('hy == {0}' -f $env:HY_VERSION) ('hyrule == {0}' -f $env:HYRULE_VERSION)
# Tue, 08 Dec 2026 23:21:04 GMT
CMD ["hy"]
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
	-	`sha256:61df3456e4ec0b59b139a3001a63d9434b7081558eeefec81c99bae3b3e32335`  
		Last Modified: Tue, 08 Dec 2026 22:11:41 GMT  
		Size: 1.3 KB (1315 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f7458f6dcd8c07a271cb76a608526f58e78f839276d785380603e75c036709c5`  
		Last Modified: Tue, 08 Dec 2026 22:51:28 GMT  
		Size: 1.3 KB (1334 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e27b2194233947dcf02f0bb0d6d4dda8d9e32abc0d7bfc5b1aa590fe8a662a92`  
		Last Modified: Tue, 08 Dec 2026 22:51:28 GMT  
		Size: 1.3 KB (1337 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f446ebec93aef48ddc27ad9a9634601ae547a297ccb7d9d348389a4c3deba221`  
		Last Modified: Tue, 08 Dec 2026 22:51:28 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c121e520fcd89da60543e666a5ff934e15ecda2b18f8da8d49165b369758f4af`  
		Last Modified: Tue, 08 Dec 2026 22:51:34 GMT  
		Size: 73.0 MB (73000856 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f5b2132553935efded9f08b91c630f6d1d8706901235530a54106d8f728af301`  
		Last Modified: Tue, 08 Dec 2026 22:51:28 GMT  
		Size: 1.3 KB (1331 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ff732b8d5d5929787db0865d181e77f58255b666395172f1a437d1c693060867`  
		Last Modified: Tue, 08 Dec 2026 23:21:08 GMT  
		Size: 1.3 KB (1296 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1a2884fa73a4f16601b8ef2bbef71665be327a34851ef7d4147c62671d61b2b5`  
		Last Modified: Tue, 08 Dec 2026 23:21:08 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6066dc8d47c3c9e8ef66da935cafd2e3fe82570713810e196a0bdb12e22a972f`  
		Last Modified: Tue, 08 Dec 2026 23:21:09 GMT  
		Size: 8.1 MB (8149655 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bf61e7c0587825fd40a6f223835e1bb1e283e18c7905e3c4ba3ceec0a2b75420`  
		Last Modified: Tue, 08 Dec 2026 23:21:08 GMT  
		Size: 1.3 KB (1316 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
