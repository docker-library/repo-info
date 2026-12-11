## `golang:1-windowsservercore-ltsc2022`

```console
$ docker pull golang@sha256:d6c760a5a3a02180b2461c2356cc8f875fa6bfc7b742bd512342fc5f13845921
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `golang:1-windowsservercore-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull golang@sha256:c3a540f9a63dd6e626692d35a8b6875555f12b3546f4be191535633bd735f463
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 GB (2378983819 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2bb076b376fe6b54acaea09730328d93fe7b472995e74378213ed9c50cd93292`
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
