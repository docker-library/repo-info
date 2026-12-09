## `hylang:1-python3.14-windowsservercore-ltsc2025`

```console
$ docker pull hylang@sha256:2eafa2e4b34a0280cedb5708d0540366b678eeada3b102479d8f1f394a1eb76f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34029; amd64

### `hylang:1-python3.14-windowsservercore-ltsc2025` - windows version 10.0.26100.34029; amd64

```console
$ docker pull hylang@sha256:49a7db30e746a36302493fa3787c5bb6f0347d018ae332e0d7350e9103a5bc99
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2496156337 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:74cdfa5f3158872fd83630da37e83aab575d4bd40c28482bbdc94ff94100b856`
-	Default Command: `["hy"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Sat, 05 Dec 2026 21:01:55 GMT
RUN Install update 10.0.26100.34029
# Tue, 08 Dec 2026 22:56:58 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 22:56:59 GMT
ENV PYTHONIOENCODING=UTF-8
# Tue, 08 Dec 2026 22:57:00 GMT
ENV PYTHON_VERSION=3.14.11
# Tue, 08 Dec 2026 22:57:01 GMT
ENV PYTHON_SHA256=6151191bc5710e215e92edd214056313415330105e563c8028b78054539dabae
# Tue, 08 Dec 2026 22:57:46 GMT
RUN $url = 'https://www.python.org/ftp/python/3.14.11/python-3.14.11-amd64.exe'; 	Write-Host ('Downloading {0} ...' -f $url); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $url -OutFile 'python.exe'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:PYTHON_SHA256); 	if ((Get-FileHash python.exe -Algorithm sha256).Hash -ne $env:PYTHON_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	$exitCode = (Start-Process python.exe -Wait -NoNewWindow -PassThru 		-ArgumentList @( 			'/quiet', 			'InstallAllUsers=1', 			'TargetDir=C:\Python', 			'PrependPath=1', 			'Shortcuts=0', 			'Include_doc=0', 			'Include_pip=1', 			'Include_test=0' 		) 	).ExitCode; 	if ($exitCode -ne 0) { 		Write-Host ('Running python installer failed with exit code: {0}' -f $exitCode); 		Get-ChildItem $env:TEMP | Sort-Object -Descending -Property LastWriteTime | Select-Object -First 1 | Get-Content; 		exit $exitCode; 	} 		$env:PATH = [Environment]::GetEnvironmentVariable('PATH', [EnvironmentVariableTarget]::Machine); 		Write-Host 'Removing ...'; 	Remove-Item python.exe -Force; 	Remove-Item $env:TEMP/Python*.log -Force; 		Write-Host 'Verifying install ("python --version") ...'; 	python --version; 		$env:PYTHONDONTWRITEBYTECODE = '1'; 		Write-Host 'Verifying pip install ...'; 	pip --version; 		Write-Host 'Complete.'
# Tue, 08 Dec 2026 22:57:47 GMT
CMD ["python"]
# Tue, 08 Dec 2026 23:16:22 GMT
ENV HY_VERSION=1.3.1
# Tue, 08 Dec 2026 23:16:22 GMT
ENV HYRULE_VERSION=1.1.0
# Tue, 08 Dec 2026 23:16:57 GMT
RUN pip install --no-cache-dir ('hy == {0}' -f $env:HY_VERSION) ('hyrule == {0}' -f $env:HYRULE_VERSION)
# Tue, 08 Dec 2026 23:16:57 GMT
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
	-	`sha256:dbeeb927a6bd78da96cee5bb1370e3ada75d11947ae2e7deda374e3e17083cf1`  
		Last Modified: Tue, 08 Dec 2026 22:57:55 GMT  
		Size: 1.3 KB (1280 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3df4f025d6c593248ced30d5c1f9b5c79a4b20b4376ab0424e0d94268219a93d`  
		Last Modified: Tue, 08 Dec 2026 22:57:53 GMT  
		Size: 1.3 KB (1301 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:991a7ec0dc7523c4a1a0a8080dd4fce612320a8ade6e4677c6cf14c324d5233d`  
		Last Modified: Tue, 08 Dec 2026 22:57:53 GMT  
		Size: 1.3 KB (1281 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6f3fa332846b4212ac4a0ba46d4ccb52d14cd5f3f4032366fdc3b5d794680ce6`  
		Last Modified: Tue, 08 Dec 2026 22:57:53 GMT  
		Size: 1.3 KB (1307 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e1def17ef217cce06e594895fd5551d845499406a3466b28f3d3d2213d95ade6`  
		Last Modified: Tue, 08 Dec 2026 22:57:59 GMT  
		Size: 70.2 MB (70235575 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9a0badbeab21a6ba99750647a587ba17aed7047d78659a097c636d5a1cd273b0`  
		Last Modified: Tue, 08 Dec 2026 22:57:53 GMT  
		Size: 1.3 KB (1281 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ec3c10d1bc03a5e5b131a10a655789ddeb525fe33084609b01c7b871ca1b9510`  
		Last Modified: Tue, 08 Dec 2026 23:17:01 GMT  
		Size: 1.3 KB (1260 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a704c0fb34d54d461b664bd688395e3945d85de4610f6348f45d752a4afed80a`  
		Last Modified: Tue, 08 Dec 2026 23:17:01 GMT  
		Size: 1.3 KB (1314 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:abe743de073000778838904cc3f3e9109143a5f3bf22bc656f5605257347042e`  
		Last Modified: Tue, 08 Dec 2026 23:17:02 GMT  
		Size: 8.4 MB (8354039 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9983d68d15ea191be5a21b17cda149337ab050c199704e9140858eb31f8db35f`  
		Last Modified: Tue, 08 Dec 2026 23:17:01 GMT  
		Size: 1.3 KB (1258 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
