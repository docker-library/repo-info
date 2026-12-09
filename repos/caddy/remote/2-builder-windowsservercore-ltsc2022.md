## `caddy:2-builder-windowsservercore-ltsc2022`

```console
$ docker pull caddy@sha256:50a7a2c438308f313208235c46e3438a65bec20a6d3cee0026670417a288ded7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6016; amd64

### `caddy:2-builder-windowsservercore-ltsc2022` - windows version 10.0.20348.6016; amd64

```console
$ docker pull caddy@sha256:ab456c8ae7d4b9239a6caf77db495b7daca81397fe4ebb5828c6ac691ca9c41e
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 GB (2381383124 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:992a4742b905c6f6fe5e877a9f64fbe7d175a0cd5f70a6d0c59149a6c91286e9`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Mon, 07 Dec 2026 01:50:05 GMT
RUN Install update 10.0.20348.6016
# Tue, 08 Dec 2026 22:03:41 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 22:20:02 GMT
ENV GIT_VERSION=2.56.1
# Tue, 08 Dec 2026 22:20:03 GMT
ENV GIT_TAG=v2.56.1.windows.1
# Tue, 08 Dec 2026 22:20:03 GMT
ENV GIT_DOWNLOAD_URL=https://github.com/git-for-windows/git/releases/download/v2.56.1.windows.1/MinGit-2.56.1-64-bit.zip
# Tue, 08 Dec 2026 22:20:04 GMT
ENV GIT_DOWNLOAD_SHA256=4a92850b6e917da4fd010669b614b55dccf5b0ec333a534cc4be4700dfefdafd
# Tue, 08 Dec 2026 22:20:17 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:GIT_DOWNLOAD_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:GIT_DOWNLOAD_URL -OutFile 'git.zip'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:GIT_DOWNLOAD_SHA256); 	if ((Get-FileHash git.zip -Algorithm sha256).Hash -ne $env:GIT_DOWNLOAD_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	Expand-Archive -Path git.zip -DestinationPath C:\git\.; 		Write-Host 'Removing ...'; 	Remove-Item git.zip -Force; 		Write-Host 'Updating PATH ...'; 	$env:PATH = 'C:\git\cmd;C:\git\ucrt64\bin;C:\git\usr\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ("git version") ...'; 	git version; 		Write-Host 'Complete.';
# Tue, 08 Dec 2026 22:20:18 GMT
ENV GOPATH=C:\go
# Tue, 08 Dec 2026 22:20:24 GMT
RUN $newPath = ('{0}\bin;C:\Program Files\Go\bin;{1}' -f $env:GOPATH, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	[Environment]::SetEnvironmentVariable('PATH', $newPath, [EnvironmentVariableTarget]::Machine);
# Tue, 08 Dec 2026 22:20:24 GMT
ENV GOLANG_VERSION=1.27.5
# Tue, 08 Dec 2026 22:21:52 GMT
RUN $url = 'https://dl.google.com/go/go1.27.5.windows-amd64.zip'; 	Write-Host ('Downloading {0} ...' -f $url); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $url -OutFile 'go.zip'; 		$sha256 = 'd32fac0b088b92c35df5c230fd5e8a71f3b68c5196c5c53dd349cbcb989e1847'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $sha256); 	if ((Get-FileHash go.zip -Algorithm sha256).Hash -ne $sha256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	Expand-Archive go.zip -DestinationPath C:\; 		Write-Host 'Moving ...'; 	Move-Item -Path C:\go -Destination 'C:\Program Files\Go'; 		Write-Host 'Removing ...'; 	Remove-Item go.zip -Force; 		Write-Host 'Verifying install ("go version") ...'; 	go version; 		Write-Host 'Complete.';
# Tue, 08 Dec 2026 22:21:54 GMT
WORKDIR C:\go
# Tue, 08 Dec 2026 23:20:19 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 23:20:19 GMT
ENV XCADDY_VERSION=v0.4.7
# Tue, 08 Dec 2026 23:20:20 GMT
ENV CADDY_VERSION=v2.11.9
# Tue, 08 Dec 2026 23:20:20 GMT
ENV XCADDY_SKIP_CLEANUP=1
# Tue, 08 Dec 2026 23:20:43 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/caddyserver/xcaddy/releases/download/v0.4.7/xcaddy_0.4.7_windows_amd64.zip"         -OutFile "/xcaddy.zip";     if (!(Get-FileHash -Path /xcaddy.zip -Algorithm SHA512).Hash.ToLower().Equals('d39c613490286e68416285b495cbfc0cf955c6155561f9bee2d64fe9a95d46272d6123a69356c0246f8acf368b56fc6a941ffca511f170e843dca1d51192ba47')) { exit 1; };     Expand-Archive -Path "/xcaddy.zip" -DestinationPath "/" -Force;     Remove-Item "/xcaddy.zip" -Force
# Tue, 08 Dec 2026 23:20:44 GMT
WORKDIR C:\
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
	-	`sha256:e7c7a67249e2e7a531fbca330108ac67ede03347e232aa47b615b5c546b9f295`  
		Last Modified: Tue, 08 Dec 2026 22:22:11 GMT  
		Size: 1.3 KB (1327 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4e58483e9fba97f29ac068f656b537d2fec5c243ed54057ae75722deb8422aef`  
		Last Modified: Tue, 08 Dec 2026 22:22:09 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a931279459dc8c44c109341da2ecdd6dc2912d07e954ad5fbc0186a40a5fa06d`  
		Last Modified: Tue, 08 Dec 2026 22:22:09 GMT  
		Size: 1.3 KB (1291 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f4198c8a0ebb1bf09bb6a2594b5db50ac75c85610c0f1f962937f773ff6360a4`  
		Last Modified: Tue, 08 Dec 2026 22:22:09 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:137f5fd82b21a170e65f154802b5da64d17d65b03ae378b6cdc3fe2a344f905c`  
		Last Modified: Tue, 08 Dec 2026 22:22:13 GMT  
		Size: 43.3 MB (43338303 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:549fac07000f385b29b6a00c700b543becf1151ffdf900a8335b2ec80df37e1b`  
		Last Modified: Tue, 08 Dec 2026 22:22:07 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:405cdaef9d79819b44fcc5ae6f1e8f1405578b70f38869d43e7e7296f9e10b72`  
		Last Modified: Tue, 08 Dec 2026 22:22:07 GMT  
		Size: 328.6 KB (328650 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:284c07de3b7bd523a581caf11cbd8cc6da3e9efead4467fe027dc85ce36300ca`  
		Last Modified: Tue, 08 Dec 2026 22:22:07 GMT  
		Size: 1.3 KB (1288 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c42bddc77cef3e83300248813b0924c1326bfb636de6df4d964aed47c22ba909`  
		Last Modified: Tue, 08 Dec 2026 22:22:17 GMT  
		Size: 73.9 MB (73941080 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:def81a7c6c6a873e84d62573326e74410451c6d85cb010cb47f113462f97c2c8`  
		Last Modified: Tue, 08 Dec 2026 22:22:07 GMT  
		Size: 1.5 KB (1472 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:711164783233cdfbd3ed1c7d72cfbb054e2a4fd40b4e32006bfc0098ea2a5fd1`  
		Last Modified: Tue, 08 Dec 2026 23:20:52 GMT  
		Size: 1.3 KB (1327 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5c40eccce2442a62926fd90191e2ae1c4e70845e8156cda6b8f8d7ccff5e8e76`  
		Last Modified: Tue, 08 Dec 2026 23:20:51 GMT  
		Size: 1.3 KB (1324 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4001099ed84ad517ca6efed6c1ecc1fe774f51bc09506d41eb0325a6705c411a`  
		Last Modified: Tue, 08 Dec 2026 23:20:51 GMT  
		Size: 1.3 KB (1313 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1a258c32148094b133cbd151b0d73d4743586cf46b27b9279bd0ae5044422c28`  
		Last Modified: Tue, 08 Dec 2026 23:20:51 GMT  
		Size: 1.3 KB (1317 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d5b81deb054c6f58ecbe885c1365261abb3272d1d4670bcf34a0968e75f46fb5`  
		Last Modified: Tue, 08 Dec 2026 23:20:51 GMT  
		Size: 2.5 MB (2479876 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:dfc062883a81d4f1dfaa31e063ad9682407e196a887d3f550b4de6487502ca6c`  
		Last Modified: Tue, 08 Dec 2026 23:20:51 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
