## `golang:1-windowsservercore-ltsc2025`

```console
$ docker pull golang@sha256:6d91f7968396abc1fa378a9711625577107abd3879bdddfa9b6154bd71eeb0c3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34029; amd64

### `golang:1-windowsservercore-ltsc2025` - windows version 10.0.26100.34029; amd64

```console
$ docker pull golang@sha256:d6d8738e15bbcb873398545049cb4aab7514e5459f4dabebb1d9a5c17849d1c7
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2535220047 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a314300b316bd430f614964c1094071c4753731fa7646cd3b6713f05dddc3efb`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Sat, 05 Dec 2026 21:01:55 GMT
RUN Install update 10.0.26100.34029
# Tue, 08 Dec 2026 22:11:28 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 22:18:58 GMT
ENV GIT_VERSION=2.56.1
# Tue, 08 Dec 2026 22:18:59 GMT
ENV GIT_TAG=v2.56.1.windows.1
# Tue, 08 Dec 2026 22:18:59 GMT
ENV GIT_DOWNLOAD_URL=https://github.com/git-for-windows/git/releases/download/v2.56.1.windows.1/MinGit-2.56.1-64-bit.zip
# Tue, 08 Dec 2026 22:19:00 GMT
ENV GIT_DOWNLOAD_SHA256=4a92850b6e917da4fd010669b614b55dccf5b0ec333a534cc4be4700dfefdafd
# Tue, 08 Dec 2026 22:19:11 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:GIT_DOWNLOAD_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:GIT_DOWNLOAD_URL -OutFile 'git.zip'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:GIT_DOWNLOAD_SHA256); 	if ((Get-FileHash git.zip -Algorithm sha256).Hash -ne $env:GIT_DOWNLOAD_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	Expand-Archive -Path git.zip -DestinationPath C:\git\.; 		Write-Host 'Removing ...'; 	Remove-Item git.zip -Force; 		Write-Host 'Updating PATH ...'; 	$env:PATH = 'C:\git\cmd;C:\git\ucrt64\bin;C:\git\usr\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ("git version") ...'; 	git version; 		Write-Host 'Complete.';
# Tue, 08 Dec 2026 22:19:12 GMT
ENV GOPATH=C:\go
# Tue, 08 Dec 2026 22:19:18 GMT
RUN $newPath = ('{0}\bin;C:\Program Files\Go\bin;{1}' -f $env:GOPATH, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	[Environment]::SetEnvironmentVariable('PATH', $newPath, [EnvironmentVariableTarget]::Machine);
# Tue, 08 Dec 2026 22:19:18 GMT
ENV GOLANG_VERSION=1.27.5
# Tue, 08 Dec 2026 22:20:42 GMT
RUN $url = 'https://dl.google.com/go/go1.27.5.windows-amd64.zip'; 	Write-Host ('Downloading {0} ...' -f $url); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $url -OutFile 'go.zip'; 		$sha256 = 'd32fac0b088b92c35df5c230fd5e8a71f3b68c5196c5c53dd349cbcb989e1847'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $sha256); 	if ((Get-FileHash go.zip -Algorithm sha256).Hash -ne $sha256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	Expand-Archive go.zip -DestinationPath C:\; 		Write-Host 'Moving ...'; 	Move-Item -Path C:\go -Destination 'C:\Program Files\Go'; 		Write-Host 'Removing ...'; 	Remove-Item go.zip -Force; 		Write-Host 'Verifying install ("go version") ...'; 	go version; 		Write-Host 'Complete.';
# Tue, 08 Dec 2026 22:20:43 GMT
WORKDIR C:\go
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
	-	`sha256:187862e1f6d9ccd44305d9cd2145ba519ca971429f98c65388c6805e0509525a`  
		Last Modified: Tue, 08 Dec 2026 22:13:15 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:24159ab8ffac755b968d7c214afd7998f329a9f0a7a94bf28f766e5a489101d8`  
		Last Modified: Tue, 08 Dec 2026 22:20:58 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c3f2e26ab10a7f311030731620f992886be5548f042da42822588a2b57b6fd58`  
		Last Modified: Tue, 08 Dec 2026 22:20:56 GMT  
		Size: 1.3 KB (1285 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0eed519b6df75c9b1bdf70f5d4251645b3822ef8479016a7f6f4bcb724d91679`  
		Last Modified: Tue, 08 Dec 2026 22:20:56 GMT  
		Size: 1.3 KB (1302 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f927be50120ff5f6cb11e03a4261c6816603718387c4bcbb7af41b0aa169cd76`  
		Last Modified: Tue, 08 Dec 2026 22:20:56 GMT  
		Size: 1.3 KB (1261 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3c4f65887e115e81a330dc23ff7fa51b0934c816e8903810d48a324cddcb1f2b`  
		Last Modified: Tue, 08 Dec 2026 22:21:01 GMT  
		Size: 43.3 MB (43347155 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b3320f0a50ab436c1aa62905c70864d82dd29f48adb77de96148d5120c60638b`  
		Last Modified: Tue, 08 Dec 2026 22:20:54 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c8b9c241bc1e886a4bb39df37ba10b9533a99d0a9c686af3f9207e85b0ab4189`  
		Last Modified: Tue, 08 Dec 2026 22:20:55 GMT  
		Size: 344.1 KB (344057 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:30243414fe3dcdbdd5358974c3c7db73ffd3ca9560f6acef3c1b3ff999923b7f`  
		Last Modified: Tue, 08 Dec 2026 22:20:54 GMT  
		Size: 1.3 KB (1290 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e171e87c4dc400319783647019a11689f7d71ba7a3a69baf3020434a840e2e70`  
		Last Modified: Tue, 08 Dec 2026 22:21:05 GMT  
		Size: 74.0 MB (73961970 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6299d6d0b5549ef41dbe7042c15172522db75dbdc429a662161cd3e3cf115803`  
		Last Modified: Tue, 08 Dec 2026 22:20:54 GMT  
		Size: 1.4 KB (1413 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
