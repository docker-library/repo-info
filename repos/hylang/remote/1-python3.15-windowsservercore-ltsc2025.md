## `hylang:1-python3.15-windowsservercore-ltsc2025`

```console
$ docker pull hylang@sha256:ff8fe5a655c09f13267a2297b56e136dfaeea1ea71a67840fade22742defbed6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34029; amd64

### `hylang:1-python3.15-windowsservercore-ltsc2025` - windows version 10.0.26100.34029; amd64

```console
$ docker pull hylang@sha256:30de6de4d0c7684805143d5ebd08099cf1b98a90806ab36955ba8e9edbcf3401
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2498991958 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dec36453d4416564de3f08923f2fd976fc7e3e795ac5a798092fd00a91d9ab20`
-	Default Command: `["hy"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Sat, 05 Dec 2026 21:01:55 GMT
RUN Install update 10.0.26100.34029
# Tue, 08 Dec 2026 22:56:29 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 22:56:30 GMT
ENV PYTHONIOENCODING=UTF-8
# Tue, 08 Dec 2026 22:56:31 GMT
ENV PYTHON_VERSION=3.15.3
# Tue, 08 Dec 2026 22:56:32 GMT
ENV PYTHON_SHA256=fe13ff24929b14629d05df373260205465162c847e940ecd00afe7a30b182403
# Tue, 08 Dec 2026 22:57:15 GMT
RUN $url = 'https://www.python.org/ftp/python/3.15.3/python-3.15.3-amd64.exe'; 	Write-Host ('Downloading {0} ...' -f $url); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $url -OutFile 'python.exe'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:PYTHON_SHA256); 	if ((Get-FileHash python.exe -Algorithm sha256).Hash -ne $env:PYTHON_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	$exitCode = (Start-Process python.exe -Wait -NoNewWindow -PassThru 		-ArgumentList @( 			'/quiet', 			'InstallAllUsers=1', 			'TargetDir=C:\Python', 			'PrependPath=1', 			'Shortcuts=0', 			'Include_doc=0', 			'Include_pip=1', 			'Include_test=0' 		) 	).ExitCode; 	if ($exitCode -ne 0) { 		Write-Host ('Running python installer failed with exit code: {0}' -f $exitCode); 		Get-ChildItem $env:TEMP | Sort-Object -Descending -Property LastWriteTime | Select-Object -First 1 | Get-Content; 		exit $exitCode; 	} 		$env:PATH = [Environment]::GetEnvironmentVariable('PATH', [EnvironmentVariableTarget]::Machine); 		Write-Host 'Removing ...'; 	Remove-Item python.exe -Force; 	Remove-Item $env:TEMP/Python*.log -Force; 		Write-Host 'Verifying install ("python --version") ...'; 	python --version; 		$env:PYTHONDONTWRITEBYTECODE = '1'; 		Write-Host 'Verifying pip install ...'; 	pip --version; 		Write-Host 'Complete.'
# Tue, 08 Dec 2026 22:57:17 GMT
CMD ["python"]
# Tue, 08 Dec 2026 23:16:13 GMT
ENV HY_VERSION=1.3.1
# Tue, 08 Dec 2026 23:16:14 GMT
ENV HYRULE_VERSION=1.1.0
# Tue, 08 Dec 2026 23:16:53 GMT
RUN pip install --no-cache-dir ('hy == {0}' -f $env:HY_VERSION) ('hyrule == {0}' -f $env:HYRULE_VERSION)
# Tue, 08 Dec 2026 23:16:53 GMT
CMD ["hy"]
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
	-	`sha256:bd66970a811d346d9b46c8b0d2e64ddae54fd96bd4f31c5ff334b1fed86a4f45`  
		Last Modified: Tue, 08 Dec 2026 22:57:24 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6befb1a147fb67aab38746ff3e6f975ada188538ad374507353b30e7680c0e58`  
		Last Modified: Tue, 08 Dec 2026 22:57:23 GMT  
		Size: 1.3 KB (1259 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bfeba49dd574cbafe4e9bde705beffc22fca0019bd9baf48e78bcec948222a41`  
		Last Modified: Tue, 08 Dec 2026 22:57:23 GMT  
		Size: 1.3 KB (1258 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7757db3506e3881ca31d6218a210b8b3a96f506ee677d5b04baee8e375f5a389`  
		Last Modified: Tue, 08 Dec 2026 22:57:23 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:04104a3563017da2603fe31d1399394bfe7a9fb6e6dccebe3b097d979e27a9dc`  
		Last Modified: Tue, 08 Dec 2026 22:57:28 GMT  
		Size: 73.1 MB (73135030 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f6733a47092893df6b9a31d2a80b43bc716fa9d0219562a0ee91b444be1d7b8d`  
		Last Modified: Tue, 08 Dec 2026 22:57:23 GMT  
		Size: 1.3 KB (1260 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d47b62e5177b0578dbcb47f7b1c6390afb78db1ac1fdfaacbf64692573f42380`  
		Last Modified: Tue, 08 Dec 2026 23:16:58 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e3871763fefc6129999f6ae62bde4f63910f6f003a004251e9dac43af9832320`  
		Last Modified: Tue, 08 Dec 2026 23:16:57 GMT  
		Size: 1.3 KB (1283 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d76c9fcac03059dc805d3c15b7e49833e20a15d237d16c7f1a276f7252da0e5c`  
		Last Modified: Tue, 08 Dec 2026 23:16:59 GMT  
		Size: 8.3 MB (8290270 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d9a46161ee28bc363805c9f8dbaa78bdedb4c033aacb341dcaf76acede05ebda`  
		Last Modified: Tue, 08 Dec 2026 23:16:57 GMT  
		Size: 1.3 KB (1285 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
