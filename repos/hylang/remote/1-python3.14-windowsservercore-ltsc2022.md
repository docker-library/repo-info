## `hylang:1-python3.14-windowsservercore-ltsc2022`

```console
$ docker pull hylang@sha256:0a5513ccfd13f34c5e18d568ed73657ea4229379c13273b2da0de903634850d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6016; amd64

### `hylang:1-python3.14-windowsservercore-ltsc2022` - windows version 10.0.20348.6016; amd64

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
