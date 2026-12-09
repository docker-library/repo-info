## `hylang:1-python3.14-windowsservercore`

```console
$ docker pull hylang@sha256:4968f1c16d03ea3a6a7f6dd9c582582558bf1db68f042b523ec43eabc17d34cb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34029; amd64
	-	windows version 10.0.20348.6016; amd64

### `hylang:1-python3.14-windowsservercore` - windows version 10.0.26100.34029; amd64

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

### `hylang:1-python3.14-windowsservercore` - windows version 10.0.20348.6016; amd64

```console
$ docker pull hylang@sha256:efb436ea6c1410fc5c48376a973ddeceed909dc2fe283afd20eeefb879bd35f3
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2339601198 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e9630628fef01f4c085a68a7e51d2789532658ff89cbf20f7c1d4ef22fb45966`
-	Default Command: `["hy"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Mon, 07 Dec 2026 01:50:05 GMT
RUN Install update 10.0.20348.6016
# Tue, 08 Dec 2026 22:03:41 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 22:51:03 GMT
ENV PYTHONIOENCODING=UTF-8
# Tue, 08 Dec 2026 22:51:04 GMT
ENV PYTHON_VERSION=3.14.11
# Tue, 08 Dec 2026 22:51:05 GMT
ENV PYTHON_SHA256=6151191bc5710e215e92edd214056313415330105e563c8028b78054539dabae
# Tue, 08 Dec 2026 22:51:38 GMT
RUN $url = 'https://www.python.org/ftp/python/3.14.11/python-3.14.11-amd64.exe'; 	Write-Host ('Downloading {0} ...' -f $url); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $url -OutFile 'python.exe'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:PYTHON_SHA256); 	if ((Get-FileHash python.exe -Algorithm sha256).Hash -ne $env:PYTHON_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	$exitCode = (Start-Process python.exe -Wait -NoNewWindow -PassThru 		-ArgumentList @( 			'/quiet', 			'InstallAllUsers=1', 			'TargetDir=C:\Python', 			'PrependPath=1', 			'Shortcuts=0', 			'Include_doc=0', 			'Include_pip=1', 			'Include_test=0' 		) 	).ExitCode; 	if ($exitCode -ne 0) { 		Write-Host ('Running python installer failed with exit code: {0}' -f $exitCode); 		Get-ChildItem $env:TEMP | Sort-Object -Descending -Property LastWriteTime | Select-Object -First 1 | Get-Content; 		exit $exitCode; 	} 		$env:PATH = [Environment]::GetEnvironmentVariable('PATH', [EnvironmentVariableTarget]::Machine); 		Write-Host 'Removing ...'; 	Remove-Item python.exe -Force; 	Remove-Item $env:TEMP/Python*.log -Force; 		Write-Host 'Verifying install ("python --version") ...'; 	python --version; 		$env:PYTHONDONTWRITEBYTECODE = '1'; 		Write-Host 'Verifying pip install ...'; 	pip --version; 		Write-Host 'Complete.'
# Tue, 08 Dec 2026 22:51:39 GMT
CMD ["python"]
# Tue, 08 Dec 2026 23:21:16 GMT
ENV HY_VERSION=1.3.1
# Tue, 08 Dec 2026 23:21:16 GMT
ENV HYRULE_VERSION=1.1.0
# Tue, 08 Dec 2026 23:21:44 GMT
RUN pip install --no-cache-dir ('hy == {0}' -f $env:HY_VERSION) ('hyrule == {0}' -f $env:HYRULE_VERSION)
# Tue, 08 Dec 2026 23:21:45 GMT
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
	-	`sha256:655dcf0669aa4150f9ec604aaefa8753dea5f534103c1c794ed5bf58e35ec30a`  
		Last Modified: Tue, 08 Dec 2026 22:04:41 GMT  
		Size: 1.3 KB (1321 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:629872b9f2ec35618c0245a3b62e436c959e23d918887cd4d64dddcce3f73154`  
		Last Modified: Tue, 08 Dec 2026 22:51:43 GMT  
		Size: 1.3 KB (1298 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1db83b4406be736d2315e311172f95de65deaad3d1e16ec202b6c8fe52e6873b`  
		Last Modified: Tue, 08 Dec 2026 22:51:43 GMT  
		Size: 1.3 KB (1298 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:46327848c985d9fb4ea967a788f77ed7f211ccf19e777397d6ce3e62f32fc656`  
		Last Modified: Tue, 08 Dec 2026 22:51:43 GMT  
		Size: 1.3 KB (1297 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:10bfb5d4bd7737a9cb1811e4ae7eb23295d6bfdb505cb5540891e7ac28941efc`  
		Last Modified: Tue, 08 Dec 2026 22:51:48 GMT  
		Size: 70.1 MB (70098324 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8de36c85f39e2953a46c343dd72e12e3c9b3fff45307675cad0d7897bd3e2703`  
		Last Modified: Tue, 08 Dec 2026 22:51:43 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:974727e4feea80751656311aa373a295c3817c5fec310fdab599d2912d49c0df`  
		Last Modified: Tue, 08 Dec 2026 23:21:49 GMT  
		Size: 1.3 KB (1295 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4bb97590b6c3977fb54fb2511f1d25c0c425b06591466a864a05fef1d9a9c016`  
		Last Modified: Tue, 08 Dec 2026 23:21:49 GMT  
		Size: 1.3 KB (1335 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7caa4a4b8de837cbbb5e576dd4cfc9be8a248066b16af37ef5a064b87a691b01`  
		Last Modified: Tue, 08 Dec 2026 23:21:50 GMT  
		Size: 8.2 MB (8214380 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b6d3f47a2c6f3e2530b55c052b078ce30091a1b6c31681b3e84a08a0e795e6b0`  
		Last Modified: Tue, 08 Dec 2026 23:21:49 GMT  
		Size: 1.3 KB (1314 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
