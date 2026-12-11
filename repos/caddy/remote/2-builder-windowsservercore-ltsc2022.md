## `caddy:2-builder-windowsservercore-ltsc2022`

```console
$ docker pull caddy@sha256:e2d7abe52f34c7aaaa91c3b413edb22817c880262c43ee7990e90531bfab03bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `caddy:2-builder-windowsservercore-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull caddy@sha256:22ea206c897a6a3f006855e607812fbf995024a4daafec2d0d71e62480a8eb63
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 GB (2381434046 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e900c919d29d724534b5769b387e59de9ed8e2138dfd127f32886f6d35570600`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Fri, 11 Dec 2026 00:35:28 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 00:55:56 GMT
ENV GIT_VERSION=2.56.1
# Fri, 11 Dec 2026 00:55:57 GMT
ENV GIT_TAG=v2.56.1.windows.1
# Fri, 11 Dec 2026 00:55:57 GMT
ENV GIT_DOWNLOAD_URL=https://github.com/git-for-windows/git/releases/download/v2.56.1.windows.1/MinGit-2.56.1-64-bit.zip
# Fri, 11 Dec 2026 00:55:58 GMT
ENV GIT_DOWNLOAD_SHA256=4a92850b6e917da4fd010669b614b55dccf5b0ec333a534cc4be4700dfefdafd
# Fri, 11 Dec 2026 00:56:17 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:GIT_DOWNLOAD_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:GIT_DOWNLOAD_URL -OutFile 'git.zip'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:GIT_DOWNLOAD_SHA256); 	if ((Get-FileHash git.zip -Algorithm sha256).Hash -ne $env:GIT_DOWNLOAD_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	Expand-Archive -Path git.zip -DestinationPath C:\git\.; 		Write-Host 'Removing ...'; 	Remove-Item git.zip -Force; 		Write-Host 'Updating PATH ...'; 	$env:PATH = 'C:\git\cmd;C:\git\ucrt64\bin;C:\git\usr\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ("git version") ...'; 	git version; 		Write-Host 'Complete.';
# Fri, 11 Dec 2026 00:56:18 GMT
ENV GOPATH=C:\go
# Fri, 11 Dec 2026 00:56:24 GMT
RUN $newPath = ('{0}\bin;C:\Program Files\Go\bin;{1}' -f $env:GOPATH, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	[Environment]::SetEnvironmentVariable('PATH', $newPath, [EnvironmentVariableTarget]::Machine);
# Fri, 11 Dec 2026 00:56:24 GMT
ENV GOLANG_VERSION=1.27.5
# Fri, 11 Dec 2026 00:57:48 GMT
RUN $url = 'https://dl.google.com/go/go1.27.5.windows-amd64.zip'; 	Write-Host ('Downloading {0} ...' -f $url); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $url -OutFile 'go.zip'; 		$sha256 = 'd32fac0b088b92c35df5c230fd5e8a71f3b68c5196c5c53dd349cbcb989e1847'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $sha256); 	if ((Get-FileHash go.zip -Algorithm sha256).Hash -ne $sha256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	Expand-Archive go.zip -DestinationPath C:\; 		Write-Host 'Moving ...'; 	Move-Item -Path C:\go -Destination 'C:\Program Files\Go'; 		Write-Host 'Removing ...'; 	Remove-Item go.zip -Force; 		Write-Host 'Verifying install ("go version") ...'; 	go version; 		Write-Host 'Complete.';
# Fri, 11 Dec 2026 00:57:49 GMT
WORKDIR C:\go
# Fri, 11 Dec 2026 01:36:16 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 01:36:17 GMT
ENV XCADDY_VERSION=v0.4.7
# Fri, 11 Dec 2026 01:36:18 GMT
ENV CADDY_VERSION=v2.11.9
# Fri, 11 Dec 2026 01:36:18 GMT
ENV XCADDY_SKIP_CLEANUP=1
# Fri, 11 Dec 2026 01:36:24 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/caddyserver/xcaddy/releases/download/v0.4.7/xcaddy_0.4.7_windows_amd64.zip"         -OutFile "/xcaddy.zip";     if (!(Get-FileHash -Path /xcaddy.zip -Algorithm SHA512).Hash.ToLower().Equals('d39c613490286e68416285b495cbfc0cf955c6155561f9bee2d64fe9a95d46272d6123a69356c0246f8acf368b56fc6a941ffca511f170e843dca1d51192ba47')) { exit 1; };     Expand-Archive -Path "/xcaddy.zip" -DestinationPath "/" -Force;     Remove-Item "/xcaddy.zip" -Force
# Fri, 11 Dec 2026 01:36:25 GMT
WORKDIR C:\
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
	-	`sha256:806536c6a2c63e68dc7e8d4cb837bcee2d60479638b52e1f40fce5becf479ae3`  
		Last Modified: Fri, 11 Dec 2026 00:41:00 GMT  
		Size: 1.3 KB (1348 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:02b96b2694d8c3a9625bb67846a4a2eab590817d691a8df6e51217f1195de6bc`  
		Last Modified: Fri, 11 Dec 2026 00:58:04 GMT  
		Size: 1.3 KB (1295 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:795c42935d909802a606cc53883d7dc66bff723503ef625c94fe3100c96d9f85`  
		Last Modified: Fri, 11 Dec 2026 00:58:03 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:225d263786cde439fd0367c98265647a50dfb7d88d4fc87f1ebee0d419098a56`  
		Last Modified: Fri, 11 Dec 2026 00:58:02 GMT  
		Size: 1.3 KB (1330 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:27147c971ce01780a93e6e33108e359d3b05502b009e1629def52369b844e235`  
		Last Modified: Fri, 11 Dec 2026 00:58:02 GMT  
		Size: 1.3 KB (1331 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0f68b42b51e3f78ccd60d4cee74fd27d8475d770cd67486032b93bd7e7290d5f`  
		Last Modified: Fri, 11 Dec 2026 00:58:07 GMT  
		Size: 43.3 MB (43338279 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:11eec24470920593ab6e993b3ba77aa10f35cfbd03aa450ba805769eb9a7fa49`  
		Last Modified: Fri, 11 Dec 2026 00:58:01 GMT  
		Size: 1.3 KB (1323 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:42113d7dd1afe68c4b8f283478c6936075998091902dc66c59ad94ce16765c92`  
		Last Modified: Fri, 11 Dec 2026 00:58:01 GMT  
		Size: 328.6 KB (328616 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:75bf95c63e6f7d83abac711721dbe051ed6fc993c6cd25c47ea642cbff477b75`  
		Last Modified: Fri, 11 Dec 2026 00:58:01 GMT  
		Size: 1.3 KB (1324 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3f5544d8eb5f9e049b651f3f6a92d6c6a7dafb894c115bd12dc36f1dea45af97`  
		Last Modified: Fri, 11 Dec 2026 00:58:11 GMT  
		Size: 73.9 MB (73943325 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ee0d2f635085b7729fabc6534cfcb08b2e08b45b51b839c241f74f804287cd8d`  
		Last Modified: Fri, 11 Dec 2026 00:58:01 GMT  
		Size: 1.4 KB (1438 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7e096b598f2a3540d25b088e21a4f91490ba01da0e6cb51611f55dd713636234`  
		Last Modified: Fri, 11 Dec 2026 01:36:31 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:19029e0e806592c8c2332ddfc312387b426f4fd3af21ee49127983fee3369f15`  
		Last Modified: Fri, 11 Dec 2026 01:36:29 GMT  
		Size: 1.3 KB (1336 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:edf930709e23f993640f0f0adde08192e7b31394b19430b6dd9af56bc903b4ee`  
		Last Modified: Fri, 11 Dec 2026 01:36:29 GMT  
		Size: 1.3 KB (1295 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5a2a79631eedef8fc9d0f17ef4f3c01b84d2db3876f116f3a0b02d2b76c8c174`  
		Last Modified: Fri, 11 Dec 2026 01:36:29 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3f26146a382a0692a8c3b31a15846738aec44a246044cc73f0873d8de55e7539`  
		Last Modified: Fri, 11 Dec 2026 01:36:29 GMT  
		Size: 2.4 MB (2443690 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3ae2c9fb598a0ea3f67f3917c57be72615617fb398c9fa07941ec36b59a98337`  
		Last Modified: Fri, 11 Dec 2026 01:36:29 GMT  
		Size: 1.3 KB (1322 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
