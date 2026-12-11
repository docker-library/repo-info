## `hylang:1-python3.14-windowsservercore-ltsc2025`

```console
$ docker pull hylang@sha256:c1e698413831397b8e087c7b8d4dd56c6e192e9820b304770da21669c8679eaf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34034; amd64

### `hylang:1-python3.14-windowsservercore-ltsc2025` - windows version 10.0.26100.34034; amd64

```console
$ docker pull hylang@sha256:00add3b539394983c39090c4f50ca491ca7b8c8c9fd86c8ac532664486b5cea7
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2496505178 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1ba3a0099289e057aee47be2382f2e3d8f253234f13f2196f288d88d440c4e24`
-	Default Command: `["hy"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 09 Dec 2026 20:38:12 GMT
RUN Install update 10.0.26100.34034
# Fri, 11 Dec 2026 00:35:59 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 00:45:26 GMT
ENV PYTHONIOENCODING=UTF-8
# Fri, 11 Dec 2026 00:46:36 GMT
ENV PYTHON_VERSION=3.14.11
# Fri, 11 Dec 2026 00:46:36 GMT
ENV PYTHON_SHA256=6151191bc5710e215e92edd214056313415330105e563c8028b78054539dabae
# Fri, 11 Dec 2026 00:47:07 GMT
RUN $url = 'https://www.python.org/ftp/python/3.14.11/python-3.14.11-amd64.exe'; 	Write-Host ('Downloading {0} ...' -f $url); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $url -OutFile 'python.exe'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:PYTHON_SHA256); 	if ((Get-FileHash python.exe -Algorithm sha256).Hash -ne $env:PYTHON_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	$exitCode = (Start-Process python.exe -Wait -NoNewWindow -PassThru 		-ArgumentList @( 			'/quiet', 			'InstallAllUsers=1', 			'TargetDir=C:\Python', 			'PrependPath=1', 			'Shortcuts=0', 			'Include_doc=0', 			'Include_pip=1', 			'Include_test=0' 		) 	).ExitCode; 	if ($exitCode -ne 0) { 		Write-Host ('Running python installer failed with exit code: {0}' -f $exitCode); 		Get-ChildItem $env:TEMP | Sort-Object -Descending -Property LastWriteTime | Select-Object -First 1 | Get-Content; 		exit $exitCode; 	} 		$env:PATH = [Environment]::GetEnvironmentVariable('PATH', [EnvironmentVariableTarget]::Machine); 		Write-Host 'Removing ...'; 	Remove-Item python.exe -Force; 	Remove-Item $env:TEMP/Python*.log -Force; 		Write-Host 'Verifying install ("python --version") ...'; 	python --version; 		$env:PYTHONDONTWRITEBYTECODE = '1'; 		Write-Host 'Verifying pip install ...'; 	pip --version; 		Write-Host 'Complete.'
# Fri, 11 Dec 2026 00:47:07 GMT
CMD ["python"]
# Fri, 11 Dec 2026 01:39:37 GMT
ENV HY_VERSION=1.3.1
# Fri, 11 Dec 2026 01:39:37 GMT
ENV HYRULE_VERSION=1.1.0
# Fri, 11 Dec 2026 01:40:21 GMT
RUN pip install --no-cache-dir ('hy == {0}' -f $env:HY_VERSION) ('hyrule == {0}' -f $env:HYRULE_VERSION)
# Fri, 11 Dec 2026 01:40:21 GMT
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
	-	`sha256:0eea699247c30696a855cee876cde2aa487918cc7515572d642892232abcc43f`  
		Last Modified: Fri, 11 Dec 2026 00:36:38 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d8d687b948155e095a98f9ceefd71c5ac96c9a564e8489e3201b6af02675fd54`  
		Last Modified: Fri, 11 Dec 2026 00:46:19 GMT  
		Size: 1.3 KB (1283 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:39cce10cbb3402a8354810953773048021dfa5b23717561560328d9ebab6498e`  
		Last Modified: Fri, 11 Dec 2026 00:47:12 GMT  
		Size: 1.3 KB (1262 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:440dfdcf712017e982aa95c81220b6501b7de4ce63f77f7929f1c099fee05035`  
		Last Modified: Fri, 11 Dec 2026 00:47:12 GMT  
		Size: 1.3 KB (1310 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5b62e675f526975082cb87b770add72a5e13465248a083d9b8b36ac30b1393dd`  
		Last Modified: Fri, 11 Dec 2026 00:47:17 GMT  
		Size: 70.2 MB (70249108 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f3abc6f8cc240c09c243049bcfd4f11680ff099551b6d96eb80d33b051a09e31`  
		Last Modified: Fri, 11 Dec 2026 00:47:12 GMT  
		Size: 1.3 KB (1263 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f9a05446dd76ee630ddce1fa5cd135de43e89087d7790767bf255ae8e74101bc`  
		Last Modified: Fri, 11 Dec 2026 01:40:26 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f0707af516d36cd662720ce505a10d6029bbe77b5830f6fb689863371a6b2c4c`  
		Last Modified: Fri, 11 Dec 2026 01:40:26 GMT  
		Size: 1.3 KB (1263 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:901fc76e942805eff301eaa52fbc27d74bc30d4c7fae5c89e3b999a8e254491c`  
		Last Modified: Fri, 11 Dec 2026 01:40:28 GMT  
		Size: 8.4 MB (8376607 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0fe9f6e0973cfd1eaa794efde4e6867d67304e82077fe8bd415b6355b9057fb8`  
		Last Modified: Fri, 11 Dec 2026 01:40:26 GMT  
		Size: 1.3 KB (1300 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
