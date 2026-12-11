## `hylang:1-python3.15-windowsservercore-ltsc2025`

```console
$ docker pull hylang@sha256:aea69e93b9a6cb505360c707ef00f1d7c7dee20e6007e1665d283344d97a58e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34034; amd64

### `hylang:1-python3.15-windowsservercore-ltsc2025` - windows version 10.0.26100.34034; amd64

```console
$ docker pull hylang@sha256:c81a7b1c07764f8176b87d6b595760d868df888428ef7d682ce1277906e67c1d
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2499346659 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f73c0b64ce6d432575df0aa6f707393f4732f062636a164f436aa665b3fc7738`
-	Default Command: `["hy"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 09 Dec 2026 20:38:12 GMT
RUN Install update 10.0.26100.34034
# Fri, 11 Dec 2026 00:35:23 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 00:45:40 GMT
ENV PYTHONIOENCODING=UTF-8
# Fri, 11 Dec 2026 00:45:40 GMT
ENV PYTHON_VERSION=3.15.3
# Fri, 11 Dec 2026 00:45:41 GMT
ENV PYTHON_SHA256=fe13ff24929b14629d05df373260205465162c847e940ecd00afe7a30b182403
# Fri, 11 Dec 2026 00:46:11 GMT
RUN $url = 'https://www.python.org/ftp/python/3.15.3/python-3.15.3-amd64.exe'; 	Write-Host ('Downloading {0} ...' -f $url); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $url -OutFile 'python.exe'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:PYTHON_SHA256); 	if ((Get-FileHash python.exe -Algorithm sha256).Hash -ne $env:PYTHON_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	$exitCode = (Start-Process python.exe -Wait -NoNewWindow -PassThru 		-ArgumentList @( 			'/quiet', 			'InstallAllUsers=1', 			'TargetDir=C:\Python', 			'PrependPath=1', 			'Shortcuts=0', 			'Include_doc=0', 			'Include_pip=1', 			'Include_test=0' 		) 	).ExitCode; 	if ($exitCode -ne 0) { 		Write-Host ('Running python installer failed with exit code: {0}' -f $exitCode); 		Get-ChildItem $env:TEMP | Sort-Object -Descending -Property LastWriteTime | Select-Object -First 1 | Get-Content; 		exit $exitCode; 	} 		$env:PATH = [Environment]::GetEnvironmentVariable('PATH', [EnvironmentVariableTarget]::Machine); 		Write-Host 'Removing ...'; 	Remove-Item python.exe -Force; 	Remove-Item $env:TEMP/Python*.log -Force; 		Write-Host 'Verifying install ("python --version") ...'; 	python --version; 		$env:PYTHONDONTWRITEBYTECODE = '1'; 		Write-Host 'Verifying pip install ...'; 	pip --version; 		Write-Host 'Complete.'
# Fri, 11 Dec 2026 00:46:13 GMT
CMD ["python"]
# Fri, 11 Dec 2026 01:39:27 GMT
ENV HY_VERSION=1.3.1
# Fri, 11 Dec 2026 01:39:27 GMT
ENV HYRULE_VERSION=1.1.0
# Fri, 11 Dec 2026 01:40:05 GMT
RUN pip install --no-cache-dir ('hy == {0}' -f $env:HY_VERSION) ('hyrule == {0}' -f $env:HYRULE_VERSION)
# Fri, 11 Dec 2026 01:40:06 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:0938cf51b672b81c9804d1d5f0c57031c931f41b279270e84820c63642d6a3bd`  
		Last Modified: Tue, 10 Feb 2026 18:56:17 GMT  
		Size: 1.5 GB (1523059351 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:afaa0cf733bbf0f56db97f47c2740231c9f99d7656a0032313ea07650747bc3d`  
		Last Modified: Thu, 10 Dec 2026 19:04:04 GMT  
		Size: 894.8 MB (894809857 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1162c5669f8e44c8552ba2e09a176465a0e1720cf81c257907046d1c499d3409`  
		Last Modified: Fri, 11 Dec 2026 00:35:45 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ee9942a7ef1c512c213b7ae46d0ff21aba2d3384d4c136094f0d0cf9aa206960`  
		Last Modified: Fri, 11 Dec 2026 00:46:17 GMT  
		Size: 1.3 KB (1305 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8ce371045a6a836f51842ca7173dc3bfabe2da9880c86347c28c1a3d9d418604`  
		Last Modified: Fri, 11 Dec 2026 00:46:17 GMT  
		Size: 1.3 KB (1290 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4d41a6306a43bf9468f0bcda30e0e22963f809740e01b2e246481f9fa2b03421`  
		Last Modified: Fri, 11 Dec 2026 00:46:17 GMT  
		Size: 1.3 KB (1262 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3f1d41edbb5d12d9c5e41c3169cba8a2abc088ced5f1963d893d882024339b5f`  
		Last Modified: Fri, 11 Dec 2026 00:46:22 GMT  
		Size: 73.2 MB (73156094 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a1bdb448718214fdbcead2f3c6160ff371ce6799fa51429c98b1cd09f1d7ed03`  
		Last Modified: Fri, 11 Dec 2026 00:46:17 GMT  
		Size: 1.3 KB (1260 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1416df4a27b41bbba438f7be4c2349b6af590b2662ea78985d14b1dba329ea57`  
		Last Modified: Fri, 11 Dec 2026 01:40:10 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:05283536fe4b7f0087baa1db0a6fa67fbee1cca7f1eb03fec515e060ea336ced`  
		Last Modified: Fri, 11 Dec 2026 01:40:10 GMT  
		Size: 1.3 KB (1259 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:887834ce950f4deab24ec356da9c78f9cafc1f015637e59493c83f1962223551`  
		Last Modified: Fri, 11 Dec 2026 01:40:11 GMT  
		Size: 8.3 MB (8311095 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:55da515314b6472a0955b0b8b6dc88533a70d271f0c03a62518617639daeed82`  
		Last Modified: Fri, 11 Dec 2026 01:40:10 GMT  
		Size: 1.3 KB (1307 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
