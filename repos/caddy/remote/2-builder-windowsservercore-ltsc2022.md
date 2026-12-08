## `caddy:2-builder-windowsservercore-ltsc2022`

```console
$ docker pull caddy@sha256:7e14c79f889594aaf5269462e0f7869b77c411ce2d7b365fc708f5f09a11f315
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.5873; amd64

### `caddy:2-builder-windowsservercore-ltsc2022` - windows version 10.0.20348.5873; amd64

```console
$ docker pull caddy@sha256:7e0bb17289e53db63151fb4b887f0d9f8e9d201a68c06c64d865ed7abb52cf2e
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 GB (2366129376 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ac36a3f5113a744c6be4f2b51f3232c52e69b6efc6c8b08a8a55b71d03a1ec2`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Thu, 12 Nov 2026 02:40:01 GMT
RUN Install update 10.0.20348.5873
# Tue, 08 Dec 2026 18:15:21 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 18:15:25 GMT
ENV GIT_VERSION=2.56.1
# Tue, 08 Dec 2026 18:15:28 GMT
ENV GIT_TAG=v2.56.1.windows.1
# Tue, 08 Dec 2026 18:15:30 GMT
ENV GIT_DOWNLOAD_URL=https://github.com/git-for-windows/git/releases/download/v2.56.1.windows.1/MinGit-2.56.1-64-bit.zip
# Tue, 08 Dec 2026 18:15:33 GMT
ENV GIT_DOWNLOAD_SHA256=4a92850b6e917da4fd010669b614b55dccf5b0ec333a534cc4be4700dfefdafd
# Tue, 08 Dec 2026 18:17:51 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:GIT_DOWNLOAD_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:GIT_DOWNLOAD_URL -OutFile 'git.zip'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:GIT_DOWNLOAD_SHA256); 	if ((Get-FileHash git.zip -Algorithm sha256).Hash -ne $env:GIT_DOWNLOAD_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	Expand-Archive -Path git.zip -DestinationPath C:\git\.; 		Write-Host 'Removing ...'; 	Remove-Item git.zip -Force; 		Write-Host 'Updating PATH ...'; 	$env:PATH = 'C:\git\cmd;C:\git\ucrt64\bin;C:\git\usr\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ("git version") ...'; 	git version; 		Write-Host 'Complete.';
# Tue, 08 Dec 2026 18:17:53 GMT
ENV GOPATH=C:\go
# Tue, 08 Dec 2026 18:18:04 GMT
RUN $newPath = ('{0}\bin;C:\Program Files\Go\bin;{1}' -f $env:GOPATH, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	[Environment]::SetEnvironmentVariable('PATH', $newPath, [EnvironmentVariableTarget]::Machine);
# Tue, 08 Dec 2026 18:18:04 GMT
ENV GOLANG_VERSION=1.27.5
# Tue, 08 Dec 2026 18:20:43 GMT
RUN $url = 'https://dl.google.com/go/go1.27.5.windows-amd64.zip'; 	Write-Host ('Downloading {0} ...' -f $url); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $url -OutFile 'go.zip'; 		$sha256 = 'd32fac0b088b92c35df5c230fd5e8a71f3b68c5196c5c53dd349cbcb989e1847'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $sha256); 	if ((Get-FileHash go.zip -Algorithm sha256).Hash -ne $sha256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	Expand-Archive go.zip -DestinationPath C:\; 		Write-Host 'Moving ...'; 	Move-Item -Path C:\go -Destination 'C:\Program Files\Go'; 		Write-Host 'Removing ...'; 	Remove-Item go.zip -Force; 		Write-Host 'Verifying install ("go version") ...'; 	go version; 		Write-Host 'Complete.';
# Tue, 08 Dec 2026 18:20:44 GMT
WORKDIR C:\go
# Tue, 08 Dec 2026 18:45:10 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 18:45:10 GMT
ENV XCADDY_VERSION=v0.4.7
# Tue, 08 Dec 2026 18:45:11 GMT
ENV CADDY_VERSION=v2.11.9
# Tue, 08 Dec 2026 18:45:11 GMT
ENV XCADDY_SKIP_CLEANUP=1
# Tue, 08 Dec 2026 18:45:22 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/caddyserver/xcaddy/releases/download/v0.4.7/xcaddy_0.4.7_windows_amd64.zip"         -OutFile "/xcaddy.zip";     if (!(Get-FileHash -Path /xcaddy.zip -Algorithm SHA512).Hash.ToLower().Equals('d39c613490286e68416285b495cbfc0cf955c6155561f9bee2d64fe9a95d46272d6123a69356c0246f8acf368b56fc6a941ffca511f170e843dca1d51192ba47')) { exit 1; };     Expand-Archive -Path "/xcaddy.zip" -DestinationPath "/" -Force;     Remove-Item "/xcaddy.zip" -Force
# Tue, 08 Dec 2026 18:45:22 GMT
WORKDIR C:\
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
	-	`sha256:6d5f97b2d37d161536740dbf00523bbd4b35715e8f0ae1085c725160d5fbaadb`  
		Last Modified: Tue, 08 Dec 2026 18:20:52 GMT  
		Size: 1.3 KB (1316 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b5ef6afda24bb4b94fc2e557391e1473c0388d8251a9da2071db65704f8d4df1`  
		Last Modified: Tue, 08 Dec 2026 18:20:52 GMT  
		Size: 1.3 KB (1297 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5ffee85a58cd0275498d785a20829c047bd03cd6ca2886f20e20ab8ad27a8aa6`  
		Last Modified: Tue, 08 Dec 2026 18:20:51 GMT  
		Size: 1.3 KB (1321 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:be491af2f2ff41840282c4c8a36f69f68c1a366b81cc28dae0c8fd5f743b1a56`  
		Last Modified: Tue, 08 Dec 2026 18:20:51 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:157d251ac8a7dadb97d4ed0b2b447682ee8d41a55d47119dc20d7db6f99ea604`  
		Last Modified: Tue, 08 Dec 2026 18:20:51 GMT  
		Size: 1.3 KB (1295 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7db2163bebadfaa9a026b3d7e9d84aeedf8958a29a01a0a768fd629e932a058c`  
		Last Modified: Tue, 08 Dec 2026 18:20:56 GMT  
		Size: 43.4 MB (43353776 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6afd0c7261ff7155619557cb5b88fef7ebba40162617311f38e5f60e4e884c1b`  
		Last Modified: Tue, 08 Dec 2026 18:20:49 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:08451e72f7cdf39ab92ae5e5d802baf1003239b5ca0e84934bb51377ab01973f`  
		Last Modified: Tue, 08 Dec 2026 18:20:50 GMT  
		Size: 292.0 KB (292011 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0e737b703eb9e59e0aa449bd936925f5f857cdeb5f96caa83e6951db068a9d5e`  
		Last Modified: Tue, 08 Dec 2026 18:20:49 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5203d8af4d8c8b00df6a29b8c076ea15e3352f2da8208d7bc0b7856a3edde830`  
		Last Modified: Tue, 08 Dec 2026 18:20:59 GMT  
		Size: 73.9 MB (73920333 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:60563d38e1646134a9c1bf9beacce9553ca7e587cb11317df40739ebab06fc1e`  
		Last Modified: Tue, 08 Dec 2026 18:20:49 GMT  
		Size: 1.4 KB (1445 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c049ef2e3486b9096985c8f00286a8ec8747e363d1dbf83ab5cc98b11514a53e`  
		Last Modified: Tue, 08 Dec 2026 18:45:27 GMT  
		Size: 1.3 KB (1290 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:36245c3beea71c547c2a3fb3de788a159db167afb802092ad843484019412ddd`  
		Last Modified: Tue, 08 Dec 2026 18:45:26 GMT  
		Size: 1.3 KB (1318 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a5953fa263dc64e69ca40a241915232077b025d75514d3940d3ef25b7ae09a97`  
		Last Modified: Tue, 08 Dec 2026 18:45:26 GMT  
		Size: 1.3 KB (1291 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:abfc4ffb4e57ed0f15ddb9f17b81b4505dce5ca8cb07333ee9fcae80cf72ccba`  
		Last Modified: Tue, 08 Dec 2026 18:45:26 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3d99006d5ce9bdd38d7596082dafe7543b6a8e88e5b551372f48fba49aa7a1ad`  
		Last Modified: Tue, 08 Dec 2026 18:45:28 GMT  
		Size: 2.5 MB (2455543 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1d4bb03d8b534de5b7359724ca143062b55144f2f71900f367542bad42dffa39`  
		Last Modified: Tue, 08 Dec 2026 18:45:26 GMT  
		Size: 1.3 KB (1290 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
