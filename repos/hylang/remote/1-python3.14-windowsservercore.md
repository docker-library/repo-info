## `hylang:1-python3.14-windowsservercore`

```console
$ docker pull hylang@sha256:0fa4fb180688b3b620234ad8ed72cd66518cd4145d28c9c04c09aa6512f5e4c8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34034; amd64
	-	windows version 10.0.20348.6019; amd64

### `hylang:1-python3.14-windowsservercore` - windows version 10.0.26100.34034; amd64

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

### `hylang:1-python3.14-windowsservercore` - windows version 10.0.20348.6019; amd64

```console
$ docker pull hylang@sha256:992a9b3d7a02790e1c0130871056f29cbb9a9d6da97cc677c6567e7eb429d7f0
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2339721218 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cee6122d1c524544e35846187e43fe89d0009584a4adc07b7b6aa33e95762a7c`
-	Default Command: `["hy"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Fri, 11 Dec 2026 00:36:26 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 01:04:02 GMT
ENV PYTHONIOENCODING=UTF-8
# Fri, 11 Dec 2026 01:04:03 GMT
ENV PYTHON_VERSION=3.14.11
# Fri, 11 Dec 2026 01:04:03 GMT
ENV PYTHON_SHA256=6151191bc5710e215e92edd214056313415330105e563c8028b78054539dabae
# Fri, 11 Dec 2026 01:04:39 GMT
RUN $url = 'https://www.python.org/ftp/python/3.14.11/python-3.14.11-amd64.exe'; 	Write-Host ('Downloading {0} ...' -f $url); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $url -OutFile 'python.exe'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:PYTHON_SHA256); 	if ((Get-FileHash python.exe -Algorithm sha256).Hash -ne $env:PYTHON_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	$exitCode = (Start-Process python.exe -Wait -NoNewWindow -PassThru 		-ArgumentList @( 			'/quiet', 			'InstallAllUsers=1', 			'TargetDir=C:\Python', 			'PrependPath=1', 			'Shortcuts=0', 			'Include_doc=0', 			'Include_pip=1', 			'Include_test=0' 		) 	).ExitCode; 	if ($exitCode -ne 0) { 		Write-Host ('Running python installer failed with exit code: {0}' -f $exitCode); 		Get-ChildItem $env:TEMP | Sort-Object -Descending -Property LastWriteTime | Select-Object -First 1 | Get-Content; 		exit $exitCode; 	} 		$env:PATH = [Environment]::GetEnvironmentVariable('PATH', [EnvironmentVariableTarget]::Machine); 		Write-Host 'Removing ...'; 	Remove-Item python.exe -Force; 	Remove-Item $env:TEMP/Python*.log -Force; 		Write-Host 'Verifying install ("python --version") ...'; 	python --version; 		$env:PYTHONDONTWRITEBYTECODE = '1'; 		Write-Host 'Verifying pip install ...'; 	pip --version; 		Write-Host 'Complete.'
# Fri, 11 Dec 2026 01:04:40 GMT
CMD ["python"]
# Fri, 11 Dec 2026 01:36:42 GMT
ENV HY_VERSION=1.3.1
# Fri, 11 Dec 2026 01:36:43 GMT
ENV HYRULE_VERSION=1.1.0
# Fri, 11 Dec 2026 01:37:09 GMT
RUN pip install --no-cache-dir ('hy == {0}' -f $env:HY_VERSION) ('hyrule == {0}' -f $env:HYRULE_VERSION)
# Fri, 11 Dec 2026 01:37:10 GMT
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
	-	`sha256:b6ceaf2e713f8a49d81aba527b9c749d072f005530b8c79a5b7baf4d489be805`  
		Last Modified: Fri, 11 Dec 2026 00:40:52 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b12d46779e314d0e7b9f9101f23de566ddde34b9bb75d56c136bbaca09d170dd`  
		Last Modified: Fri, 11 Dec 2026 01:04:44 GMT  
		Size: 1.3 KB (1317 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0ba82a26e65e179436577a68503dbe7663550e0764aa8f249f2345dd94a7b363`  
		Last Modified: Fri, 11 Dec 2026 01:04:44 GMT  
		Size: 1.3 KB (1315 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:14355c98a30f26a9df9a1c1e1e1961037d6c87ff191ba8a1c5a151b8b6852d5a`  
		Last Modified: Fri, 11 Dec 2026 01:04:44 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c5a2f2c68df8d41e090f65e4fc0d47f1e182f457587c263ed1259958029d9e6d`  
		Last Modified: Fri, 11 Dec 2026 01:04:50 GMT  
		Size: 70.1 MB (70114557 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9d41b555084b2bc75c4d167ab6ee3ae9d63c2bc23f2c15f90b5588ac5fabf4d9`  
		Last Modified: Fri, 11 Dec 2026 01:04:44 GMT  
		Size: 1.3 KB (1326 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bc9f7df7dd67d2103c4cc070c4f193ce6c78d7211243f71b618c4e4ffa0b45c4`  
		Last Modified: Fri, 11 Dec 2026 01:37:14 GMT  
		Size: 1.3 KB (1329 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9f0678ec384f0c39802b0ed82ae4e75e00fcc43fb65512b30049a478f8ee8291`  
		Last Modified: Fri, 11 Dec 2026 01:37:14 GMT  
		Size: 1.3 KB (1330 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8f6a3db4f73028f36351868acea5b96b254ce30b0d0a17a876858f1084c1d1ea`  
		Last Modified: Fri, 11 Dec 2026 01:37:15 GMT  
		Size: 8.2 MB (8233196 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:86c21a23042b14ce3670a658aaf01e5afba3ce5b61ea6b42e82b44707604b602`  
		Last Modified: Fri, 11 Dec 2026 01:37:14 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
