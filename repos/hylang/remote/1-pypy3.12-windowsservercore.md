## `hylang:1-pypy3.12-windowsservercore`

```console
$ docker pull hylang@sha256:0fc5f61602c20df460f2691ed46a9bc120ac9ff980e9a5cd836fd547e8633d92
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.33828; amd64
	-	windows version 10.0.20348.5873; amd64

### `hylang:1-pypy3.12-windowsservercore` - windows version 10.0.26100.33828; amd64

```console
$ docker pull hylang@sha256:03ef0adc32aab0dd1d02fadfa6efb369ce263df93883078f6c1b4b5a3056bfff
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2481814006 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:11d4f9e91f2e46150194ad0375f4df2aaebb47d003e7850f907d7ac00afb36b4`
-	Default Command: `["hy"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 11 Nov 2026 23:09:50 GMT
RUN Install update 10.0.26100.33828
# Fri, 04 Dec 2026 01:20:10 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 04 Dec 2026 01:21:41 GMT
RUN $newPath = ('C:\pypy;C:\pypy\Scripts;{0}' -f $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	[Environment]::SetEnvironmentVariable('PATH', $newPath, [EnvironmentVariableTarget]::Machine); 	Write-Host 'Complete.'
# Fri, 04 Dec 2026 01:22:24 GMT
RUN $url = 'https://download.microsoft.com/download/6/A/A/6AA4EDFF-645B-48C5-81CC-ED5963AEAD48/vc_redist.x64.exe'; 	Write-Host ('Downloading {0} ...' -f $url); 	Invoke-WebRequest -Uri $url -OutFile 'vc.exe'; 		$sha256 = 'da66717784c192f1004e856bbcf7b3e13b7bf3ea45932c48e4c9b9a50ca80965'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $sha256); 	if ((Get-FileHash vc.exe -Algorithm sha256).Hash -ne $sha256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	Start-Process 		-NoNewWindow 		-Wait 		-FilePath .\vc.exe 		-ArgumentList @( 			'/install', 			'/quiet', 			'/norestart' 		); 		Write-Host 'Removing ...'; 	Remove-Item vc.exe -Force; 		Write-Host 'Complete.'
# Fri, 04 Dec 2026 01:22:26 GMT
ENV PYPY_VERSION=8.1.1
# Fri, 04 Dec 2026 01:23:44 GMT
RUN $url = 'https://downloads.python.org/pypy/pypy3.12-v8.1.1-win64.zip'; 	Write-Host ('Downloading {0} ...' -f $url); 	Invoke-WebRequest -Uri $url -OutFile 'pypy.zip'; 		$sha256 = '39b99a9d44966eb7e3daddb62263667d36015d8a6cb781f66a98e9e5c6791db7'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $sha256); 	if ((Get-FileHash pypy.zip -Algorithm sha256).Hash -ne $sha256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	Expand-Archive pypy.zip -DestinationPath C:\; 		Write-Host 'Removing ...'; 	Remove-Item pypy.zip -Force; 		Write-Host 'Renaming ...'; 	Rename-Item -Path C:\pypy3.12-v8.1.1-win64 -NewName C:\pypy; 		Write-Host 'Verifying install ("pypy --version") ...'; 	pypy --version; 		Write-Host 'Installing pip ...'; 	pypy -m ensurepip --default-pip; 		Write-Host 'Verifying pip install ...'; 	pip --version; 		Write-Host 'Cleanup install ...'; 	Get-ChildItem 		-Path C:\pypy 		-Include @( 'test', 'tests' ) 		-Directory 		-Recurse 		| Remove-Item -Force -Recurse; 	Get-ChildItem 		-Path C:\pypy 		-Include @( '*.pyc', '*.pyo' ) 		-File 		-Recurse 		| Remove-Item -Force; 		Write-Host 'Complete.'
# Fri, 04 Dec 2026 01:23:45 GMT
CMD ["pypy"]
# Fri, 04 Dec 2026 02:13:26 GMT
ENV HY_VERSION=1.3.1
# Fri, 04 Dec 2026 02:13:29 GMT
ENV HYRULE_VERSION=1.1.0
# Fri, 04 Dec 2026 02:15:25 GMT
RUN pip install --no-cache-dir ('hy == {0}' -f $env:HY_VERSION) ('hyrule == {0}' -f $env:HYRULE_VERSION)
# Fri, 04 Dec 2026 02:15:26 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:0938cf51b672b81c9804d1d5f0c57031c931f41b279270e84820c63642d6a3bd`  
		Last Modified: Tue, 10 Feb 2026 18:56:17 GMT  
		Size: 1.5 GB (1523059351 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9defc15cca887258ad49b1f75aa00c54b7a6a070717bc0cd09bcae97046b4b3c`  
		Last Modified: Fri, 13 Nov 2026 18:53:03 GMT  
		Size: 884.0 MB (884008369 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:96919c6048490a5c62af597215cdc80ea03a8b58e6f1f0d47273a70b31e601ee`  
		Last Modified: Fri, 04 Dec 2026 01:23:58 GMT  
		Size: 1.3 KB (1304 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9637ada17c897b76a0164d90fc598cf6e4d8ebb936055df7b4f24337052db93d`  
		Last Modified: Fri, 04 Dec 2026 01:23:57 GMT  
		Size: 377.5 KB (377477 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9fcc55bfb41619ea88b4745d4bf7032e9067ce5a9670ce8feb72268cc0d6687a`  
		Last Modified: Fri, 04 Dec 2026 01:24:03 GMT  
		Size: 24.4 MB (24435273 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d0ab11af021e2115fff8bc1513b7ac7e6bd075540028f26737c7d2641ffeb019`  
		Last Modified: Fri, 04 Dec 2026 01:23:56 GMT  
		Size: 1.3 KB (1261 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cd041bdc46c50cb1603a9f24f63006fcdf34718e666bfc242cbdce548a76393d`  
		Last Modified: Fri, 04 Dec 2026 01:24:02 GMT  
		Size: 43.2 MB (43249860 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f1b3a2115d4adf7989e2be850f4b829690c9cf575771d175e0294d8eeaecb089`  
		Last Modified: Fri, 04 Dec 2026 01:23:56 GMT  
		Size: 1.3 KB (1306 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6011e5e75ba6e16c3c431a4c16674d1524360137268d20c04955f7a59a7ef691`  
		Last Modified: Fri, 04 Dec 2026 02:15:30 GMT  
		Size: 1.3 KB (1286 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:78ccd7e2a88064d58f51f0ab5c9aaf7dd87661d45daf8429974a4f05504ff04b`  
		Last Modified: Fri, 04 Dec 2026 02:15:30 GMT  
		Size: 1.3 KB (1297 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bb2bf5bfb069bca5c975edb68bd0e25e0f1fc4dd74d498718739134d9ba05781`  
		Last Modified: Fri, 04 Dec 2026 02:15:31 GMT  
		Size: 6.7 MB (6675938 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c3b33993a83bf04e15e2baa031fe2ca2d185f77d9286f39a745aaa572da9d6cb`  
		Last Modified: Fri, 04 Dec 2026 02:15:31 GMT  
		Size: 1.3 KB (1284 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `hylang:1-pypy3.12-windowsservercore` - windows version 10.0.20348.5873; amd64

```console
$ docker pull hylang@sha256:fc4daadaea93356391419daf59933a7fe5e072e106a54e3a4a3bcd15b9cdbbdf
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2297463967 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:59708e2c263fbe4d08567bb2cc345ea75d78560754cbaf661cdd4c94440b56c7`
-	Default Command: `["hy"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Thu, 12 Nov 2026 02:40:01 GMT
RUN Install update 10.0.20348.5873
# Fri, 04 Dec 2026 01:20:55 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 04 Dec 2026 01:22:23 GMT
RUN $newPath = ('C:\pypy;C:\pypy\Scripts;{0}' -f $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	[Environment]::SetEnvironmentVariable('PATH', $newPath, [EnvironmentVariableTarget]::Machine); 	Write-Host 'Complete.'
# Fri, 04 Dec 2026 01:23:08 GMT
RUN $url = 'https://download.microsoft.com/download/6/A/A/6AA4EDFF-645B-48C5-81CC-ED5963AEAD48/vc_redist.x64.exe'; 	Write-Host ('Downloading {0} ...' -f $url); 	Invoke-WebRequest -Uri $url -OutFile 'vc.exe'; 		$sha256 = 'da66717784c192f1004e856bbcf7b3e13b7bf3ea45932c48e4c9b9a50ca80965'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $sha256); 	if ((Get-FileHash vc.exe -Algorithm sha256).Hash -ne $sha256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	Start-Process 		-NoNewWindow 		-Wait 		-FilePath .\vc.exe 		-ArgumentList @( 			'/install', 			'/quiet', 			'/norestart' 		); 		Write-Host 'Removing ...'; 	Remove-Item vc.exe -Force; 		Write-Host 'Complete.'
# Fri, 04 Dec 2026 01:23:09 GMT
ENV PYPY_VERSION=8.1.1
# Fri, 04 Dec 2026 01:24:10 GMT
RUN $url = 'https://downloads.python.org/pypy/pypy3.12-v8.1.1-win64.zip'; 	Write-Host ('Downloading {0} ...' -f $url); 	Invoke-WebRequest -Uri $url -OutFile 'pypy.zip'; 		$sha256 = '39b99a9d44966eb7e3daddb62263667d36015d8a6cb781f66a98e9e5c6791db7'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $sha256); 	if ((Get-FileHash pypy.zip -Algorithm sha256).Hash -ne $sha256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	Expand-Archive pypy.zip -DestinationPath C:\; 		Write-Host 'Removing ...'; 	Remove-Item pypy.zip -Force; 		Write-Host 'Renaming ...'; 	Rename-Item -Path C:\pypy3.12-v8.1.1-win64 -NewName C:\pypy; 		Write-Host 'Verifying install ("pypy --version") ...'; 	pypy --version; 		Write-Host 'Installing pip ...'; 	pypy -m ensurepip --default-pip; 		Write-Host 'Verifying pip install ...'; 	pip --version; 		Write-Host 'Cleanup install ...'; 	Get-ChildItem 		-Path C:\pypy 		-Include @( 'test', 'tests' ) 		-Directory 		-Recurse 		| Remove-Item -Force -Recurse; 	Get-ChildItem 		-Path C:\pypy 		-Include @( '*.pyc', '*.pyo' ) 		-File 		-Recurse 		| Remove-Item -Force; 		Write-Host 'Complete.'
# Fri, 04 Dec 2026 01:24:11 GMT
CMD ["pypy"]
# Fri, 04 Dec 2026 02:13:21 GMT
ENV HY_VERSION=1.3.1
# Fri, 04 Dec 2026 02:13:25 GMT
ENV HYRULE_VERSION=1.1.0
# Fri, 04 Dec 2026 02:15:24 GMT
RUN pip install --no-cache-dir ('hy == {0}' -f $env:HY_VERSION) ('hyrule == {0}' -f $env:HYRULE_VERSION)
# Fri, 04 Dec 2026 02:15:25 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:3cc21a1b754848d23f00aa65cb94ec34c9a5dc6028b3aada42039c824738d02f`  
		Last Modified: Tue, 14 Oct 2025 18:58:34 GMT  
		Size: 1.5 GB (1489019076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:514cbd3dfae445158cf4fa5649b0749cf2aab51510ffee9cbb4a56b3d3adc7d4`  
		Last Modified: Fri, 13 Nov 2026 18:51:30 GMT  
		Size: 757.1 MB (757071602 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:390b03a86edb8041758a069acc736acee15048fe46e9ce60c23e47622c6fce6e`  
		Last Modified: Fri, 04 Dec 2026 01:24:19 GMT  
		Size: 1.3 KB (1324 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:73fcbb7b4efaf7f464fd02ea344b6a22bad1159aa707ca101fbe4b80c1269756`  
		Last Modified: Fri, 04 Dec 2026 01:24:18 GMT  
		Size: 360.2 KB (360151 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:34a83e4f57ad424aa8e1d346e3ce2cc85ffdd89696d10aa96623c994fc383135`  
		Last Modified: Fri, 04 Dec 2026 01:24:24 GMT  
		Size: 15.5 MB (15500020 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0bf6a2d1f5ab6e32d2793399633a4d4cf5809193a122d36f22c7953667c0a8de`  
		Last Modified: Fri, 04 Dec 2026 01:24:18 GMT  
		Size: 1.3 KB (1321 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f8a8b44de47e99c6356b82f5038967dab5c7b2f0ff6cd763bab6fc3d688a873e`  
		Last Modified: Fri, 04 Dec 2026 01:24:22 GMT  
		Size: 28.9 MB (28886367 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e42c690ed12cf0042d27708d3a6af9cf179a1a7ba73b4b26a39007790a0704db`  
		Last Modified: Fri, 04 Dec 2026 01:24:18 GMT  
		Size: 1.3 KB (1333 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3bd11df0859a4983cc88d763af0485ddb6dccd65e49e4c3698390543c0be2f3a`  
		Last Modified: Fri, 04 Dec 2026 02:15:30 GMT  
		Size: 1.3 KB (1315 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:58de704eba1e5bd4341dd5c2c98ec4746a27cf4c703e1bd8615c4f1ba7ea01a7`  
		Last Modified: Fri, 04 Dec 2026 02:15:30 GMT  
		Size: 1.3 KB (1297 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:831cd875ddc3bf506baff9eff18655c9db807e5cd18d67816e2d90590d0d4386`  
		Last Modified: Fri, 04 Dec 2026 02:15:31 GMT  
		Size: 6.6 MB (6618873 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f350ee33fc8676cf21a29d3f3bb2c8d485b73b943ce6276bfb72e1b712170878`  
		Last Modified: Fri, 04 Dec 2026 02:15:30 GMT  
		Size: 1.3 KB (1288 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
