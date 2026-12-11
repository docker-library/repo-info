## `caddy:2-builder-windowsservercore-ltsc2025`

```console
$ docker pull caddy@sha256:5b9ce49dec5166c5bdcb409db1f674f67192a1e73d601d5373db1711d6ce1043
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34034; amd64

### `caddy:2-builder-windowsservercore-ltsc2025` - windows version 10.0.26100.34034; amd64

```console
$ docker pull caddy@sha256:ed4995c8d340e3aa9529a879b60d27a47ed743abe9d841628316ba215b162798
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2537994402 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8f1c212bc9078621fd6efb6ccb96ea75b0b8f630e730cfa250a174aa046d5ac2`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 09 Dec 2026 20:38:12 GMT
RUN Install update 10.0.26100.34034
# Fri, 11 Dec 2026 00:35:40 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 00:42:56 GMT
ENV GIT_VERSION=2.56.1
# Fri, 11 Dec 2026 00:42:57 GMT
ENV GIT_TAG=v2.56.1.windows.1
# Fri, 11 Dec 2026 00:42:57 GMT
ENV GIT_DOWNLOAD_URL=https://github.com/git-for-windows/git/releases/download/v2.56.1.windows.1/MinGit-2.56.1-64-bit.zip
# Fri, 11 Dec 2026 00:42:58 GMT
ENV GIT_DOWNLOAD_SHA256=4a92850b6e917da4fd010669b614b55dccf5b0ec333a534cc4be4700dfefdafd
# Fri, 11 Dec 2026 00:43:12 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:GIT_DOWNLOAD_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:GIT_DOWNLOAD_URL -OutFile 'git.zip'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:GIT_DOWNLOAD_SHA256); 	if ((Get-FileHash git.zip -Algorithm sha256).Hash -ne $env:GIT_DOWNLOAD_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	Expand-Archive -Path git.zip -DestinationPath C:\git\.; 		Write-Host 'Removing ...'; 	Remove-Item git.zip -Force; 		Write-Host 'Updating PATH ...'; 	$env:PATH = 'C:\git\cmd;C:\git\ucrt64\bin;C:\git\usr\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ("git version") ...'; 	git version; 		Write-Host 'Complete.';
# Fri, 11 Dec 2026 00:43:13 GMT
ENV GOPATH=C:\go
# Fri, 11 Dec 2026 00:43:18 GMT
RUN $newPath = ('{0}\bin;C:\Program Files\Go\bin;{1}' -f $env:GOPATH, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	[Environment]::SetEnvironmentVariable('PATH', $newPath, [EnvironmentVariableTarget]::Machine);
# Fri, 11 Dec 2026 00:43:19 GMT
ENV GOLANG_VERSION=1.27.5
# Fri, 11 Dec 2026 00:44:44 GMT
RUN $url = 'https://dl.google.com/go/go1.27.5.windows-amd64.zip'; 	Write-Host ('Downloading {0} ...' -f $url); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $url -OutFile 'go.zip'; 		$sha256 = 'd32fac0b088b92c35df5c230fd5e8a71f3b68c5196c5c53dd349cbcb989e1847'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $sha256); 	if ((Get-FileHash go.zip -Algorithm sha256).Hash -ne $sha256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	Expand-Archive go.zip -DestinationPath C:\; 		Write-Host 'Moving ...'; 	Move-Item -Path C:\go -Destination 'C:\Program Files\Go'; 		Write-Host 'Removing ...'; 	Remove-Item go.zip -Force; 		Write-Host 'Verifying install ("go version") ...'; 	go version; 		Write-Host 'Complete.';
# Fri, 11 Dec 2026 00:44:46 GMT
WORKDIR C:\go
# Fri, 11 Dec 2026 01:39:44 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 01:39:45 GMT
ENV XCADDY_VERSION=v0.4.7
# Fri, 11 Dec 2026 01:39:45 GMT
ENV CADDY_VERSION=v2.11.9
# Fri, 11 Dec 2026 01:39:46 GMT
ENV XCADDY_SKIP_CLEANUP=1
# Fri, 11 Dec 2026 01:40:00 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/caddyserver/xcaddy/releases/download/v0.4.7/xcaddy_0.4.7_windows_amd64.zip"         -OutFile "/xcaddy.zip";     if (!(Get-FileHash -Path /xcaddy.zip -Algorithm SHA512).Hash.ToLower().Equals('d39c613490286e68416285b495cbfc0cf955c6155561f9bee2d64fe9a95d46272d6123a69356c0246f8acf368b56fc6a941ffca511f170e843dca1d51192ba47')) { exit 1; };     Expand-Archive -Path "/xcaddy.zip" -DestinationPath "/" -Force;     Remove-Item "/xcaddy.zip" -Force
# Fri, 11 Dec 2026 01:40:01 GMT
WORKDIR C:\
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
	-	`sha256:9fd060538f87f2f296af8725e9f64d9d356f5cab0ed42fffab29612a54e053b5`  
		Last Modified: Fri, 11 Dec 2026 00:36:50 GMT  
		Size: 1.3 KB (1318 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5dc80f612935dfd9cbf18bd87345204a3dad1f8a9ad59ba784194bd89555f5ef`  
		Last Modified: Fri, 11 Dec 2026 00:44:58 GMT  
		Size: 1.3 KB (1257 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6ca50dd77fc74fa4550f393cbfd60200b43ebcbbf0ff20b7b2b24690257ba86a`  
		Last Modified: Fri, 11 Dec 2026 00:44:57 GMT  
		Size: 1.3 KB (1310 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:519bd63e81c77372207231300b2df00abcc0c51091f0ce3ace63823d22e09bed`  
		Last Modified: Fri, 11 Dec 2026 00:44:57 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2e26303484d31708f43c756d7baf81933fe7b8b46aaa22a02e238bd2fb885f0b`  
		Last Modified: Fri, 11 Dec 2026 00:44:56 GMT  
		Size: 1.3 KB (1260 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7cc911a40a5ad66f2cf135d639a1362db83f1553ee3173aa3ee12bf20f5d2fdd`  
		Last Modified: Fri, 11 Dec 2026 00:45:01 GMT  
		Size: 43.3 MB (43348201 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6fd7312bbd7bb5f85a372b4c97bf77899b38d90b127e37dbd310c40861fc8251`  
		Last Modified: Fri, 11 Dec 2026 00:44:55 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:75dfb1105170ea43c9112c79e1c043674a83c4438aacd3eb868363d2799d8723`  
		Last Modified: Fri, 11 Dec 2026 00:44:55 GMT  
		Size: 342.6 KB (342555 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e789e962e74d9594727280ff648e967c8180c51aec1f4efff9f9daebeb5f5b07`  
		Last Modified: Fri, 11 Dec 2026 00:44:55 GMT  
		Size: 1.3 KB (1291 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d39fd6ce71c525c55eed78acf4412cc9e3884fac3e8d65696232b78e54c8393c`  
		Last Modified: Fri, 11 Dec 2026 00:45:05 GMT  
		Size: 74.0 MB (73964363 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:571a22d7af1e8ad78a71403b324128cd1ec3e08e8e7e6b22cdfe9d0fd8fc6fd0`  
		Last Modified: Fri, 11 Dec 2026 00:44:55 GMT  
		Size: 1.4 KB (1431 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8f855634486106888efc697ece07d61444c1cc927544f0ed9e39160962755c6c`  
		Last Modified: Fri, 11 Dec 2026 01:40:07 GMT  
		Size: 1.3 KB (1263 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:793dabdbf6af2c6bcdd64a3ab79b03ce23a31835be604c129b4fa7ccaf252ba6`  
		Last Modified: Fri, 11 Dec 2026 01:40:05 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c65d79615266783ad30a517e34073d0d884a53dc8d9f6c137cd6f9c92a7f8c57`  
		Last Modified: Fri, 11 Dec 2026 01:40:05 GMT  
		Size: 1.3 KB (1259 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:49208803d9079dbfd56e5fd2a4192ee597f13737f8e708834615a6914bce9170`  
		Last Modified: Fri, 11 Dec 2026 01:40:05 GMT  
		Size: 1.3 KB (1288 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:06c4bde45be27dcd707c74454b999f6de2e48c61f49e51cdbee506f83ab22042`  
		Last Modified: Fri, 11 Dec 2026 01:40:05 GMT  
		Size: 2.5 MB (2453202 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c99bb008924ac7c0b870a61c12e861c573ff6aa4e3c13930d8d2e0058a949270`  
		Last Modified: Fri, 11 Dec 2026 01:40:05 GMT  
		Size: 1.3 KB (1289 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
