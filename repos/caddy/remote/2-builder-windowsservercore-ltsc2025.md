## `caddy:2-builder-windowsservercore-ltsc2025`

```console
$ docker pull caddy@sha256:a8b1e030d738d9717b072d5b59ccd9d34052d25e478d0cb5a6755fb24af7d901
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.33828; amd64

### `caddy:2-builder-windowsservercore-ltsc2025` - windows version 10.0.26100.33828; amd64

```console
$ docker pull caddy@sha256:84ad0bdfd38a9ad11fb30f34b3f2218e82eda285d7b3ff1d4dace6b467696c37
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2527220760 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd56d9cb90040dccc24728e102868591186acbbeb3e467ad127e25d5ede12626`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 11 Nov 2026 23:09:50 GMT
RUN Install update 10.0.26100.33828
# Tue, 08 Dec 2026 18:14:34 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 18:14:37 GMT
ENV GIT_VERSION=2.56.1
# Tue, 08 Dec 2026 18:14:39 GMT
ENV GIT_TAG=v2.56.1.windows.1
# Tue, 08 Dec 2026 18:14:41 GMT
ENV GIT_DOWNLOAD_URL=https://github.com/git-for-windows/git/releases/download/v2.56.1.windows.1/MinGit-2.56.1-64-bit.zip
# Tue, 08 Dec 2026 18:14:42 GMT
ENV GIT_DOWNLOAD_SHA256=4a92850b6e917da4fd010669b614b55dccf5b0ec333a534cc4be4700dfefdafd
# Tue, 08 Dec 2026 18:16:29 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:GIT_DOWNLOAD_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:GIT_DOWNLOAD_URL -OutFile 'git.zip'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:GIT_DOWNLOAD_SHA256); 	if ((Get-FileHash git.zip -Algorithm sha256).Hash -ne $env:GIT_DOWNLOAD_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	Expand-Archive -Path git.zip -DestinationPath C:\git\.; 		Write-Host 'Removing ...'; 	Remove-Item git.zip -Force; 		Write-Host 'Updating PATH ...'; 	$env:PATH = 'C:\git\cmd;C:\git\ucrt64\bin;C:\git\usr\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ("git version") ...'; 	git version; 		Write-Host 'Complete.';
# Tue, 08 Dec 2026 18:16:30 GMT
ENV GOPATH=C:\go
# Tue, 08 Dec 2026 18:16:44 GMT
RUN $newPath = ('{0}\bin;C:\Program Files\Go\bin;{1}' -f $env:GOPATH, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	[Environment]::SetEnvironmentVariable('PATH', $newPath, [EnvironmentVariableTarget]::Machine);
# Tue, 08 Dec 2026 18:16:45 GMT
ENV GOLANG_VERSION=1.27.5
# Tue, 08 Dec 2026 18:18:19 GMT
RUN $url = 'https://dl.google.com/go/go1.27.5.windows-amd64.zip'; 	Write-Host ('Downloading {0} ...' -f $url); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $url -OutFile 'go.zip'; 		$sha256 = 'd32fac0b088b92c35df5c230fd5e8a71f3b68c5196c5c53dd349cbcb989e1847'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $sha256); 	if ((Get-FileHash go.zip -Algorithm sha256).Hash -ne $sha256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	Expand-Archive go.zip -DestinationPath C:\; 		Write-Host 'Moving ...'; 	Move-Item -Path C:\go -Destination 'C:\Program Files\Go'; 		Write-Host 'Removing ...'; 	Remove-Item go.zip -Force; 		Write-Host 'Verifying install ("go version") ...'; 	go version; 		Write-Host 'Complete.';
# Tue, 08 Dec 2026 18:18:20 GMT
WORKDIR C:\go
# Tue, 08 Dec 2026 18:43:02 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 18:43:03 GMT
ENV XCADDY_VERSION=v0.4.7
# Tue, 08 Dec 2026 18:43:03 GMT
ENV CADDY_VERSION=v2.11.9
# Tue, 08 Dec 2026 18:43:04 GMT
ENV XCADDY_SKIP_CLEANUP=1
# Tue, 08 Dec 2026 18:43:10 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/caddyserver/xcaddy/releases/download/v0.4.7/xcaddy_0.4.7_windows_amd64.zip"         -OutFile "/xcaddy.zip";     if (!(Get-FileHash -Path /xcaddy.zip -Algorithm SHA512).Hash.ToLower().Equals('d39c613490286e68416285b495cbfc0cf955c6155561f9bee2d64fe9a95d46272d6123a69356c0246f8acf368b56fc6a941ffca511f170e843dca1d51192ba47')) { exit 1; };     Expand-Archive -Path "/xcaddy.zip" -DestinationPath "/" -Force;     Remove-Item "/xcaddy.zip" -Force
# Tue, 08 Dec 2026 18:43:11 GMT
WORKDIR C:\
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
	-	`sha256:d9c0c5f8dd10da05b3b750f3ea62426d0d3c3fa8aec4ddca9f96b7672d828bc0`  
		Last Modified: Tue, 08 Dec 2026 18:18:32 GMT  
		Size: 1.3 KB (1284 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:657025aec28692ab87dba256dc544f7da330d5518820d2b26f9a7e6699bf1a80`  
		Last Modified: Tue, 08 Dec 2026 18:18:32 GMT  
		Size: 1.3 KB (1283 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d25afc707feadc787c111b828cd1f18458013b6b4ca5a8ba4b9b2eb5649860cd`  
		Last Modified: Tue, 08 Dec 2026 18:18:31 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:762de67a83a5c0ef048637052ecd5b4b2012f6afeb2078a32375edc2cbaf8688`  
		Last Modified: Tue, 08 Dec 2026 18:18:30 GMT  
		Size: 1.3 KB (1281 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b7a32ab6955c4d827b65d06faf79496cc0f5b5fb052a0dbbb4319992dd626d47`  
		Last Modified: Tue, 08 Dec 2026 18:18:31 GMT  
		Size: 1.3 KB (1314 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:936529e0c964fa44e53d1c859cac21de0d2c79a22df0b48daacb2978312a00b5`  
		Last Modified: Tue, 08 Dec 2026 18:18:35 GMT  
		Size: 43.4 MB (43370164 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:24c13d39b65327939375c0f2be3c65feac6a921c679b4cccc044b0ffa788d106`  
		Last Modified: Tue, 08 Dec 2026 18:18:29 GMT  
		Size: 1.3 KB (1290 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3aaf9377a07c129fcf7ae3fe5093b2316a6eca2f9b938db19a6e25dbd99e8b5a`  
		Last Modified: Tue, 08 Dec 2026 18:18:29 GMT  
		Size: 355.6 KB (355627 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:972a8c7b7e1d2f848bd86c85c2f544da9e94900b309b4fbbeb0d540c2e3f9021`  
		Last Modified: Tue, 08 Dec 2026 18:18:29 GMT  
		Size: 1.3 KB (1282 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b5c9d4e496953942c1ea7110834ef0ee255264d8e1cd8ff5fe6398b9b34d8c21`  
		Last Modified: Tue, 08 Dec 2026 18:18:40 GMT  
		Size: 73.9 MB (73938240 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:628b28563dd4154ad7a92a5592c060a6f088a254067d9bbe2cec24e48d2de392`  
		Last Modified: Tue, 08 Dec 2026 18:18:29 GMT  
		Size: 1.4 KB (1434 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1692129edb29e35d3b653c65befed91e64c7f4fc84a6fb87dc46ed64fa3ff87e`  
		Last Modified: Tue, 08 Dec 2026 18:43:17 GMT  
		Size: 1.3 KB (1261 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7c8047d605a586b2159eab7628be1f15a474dbfdebe9ee2ca3c3b1e5224e783a`  
		Last Modified: Tue, 08 Dec 2026 18:43:15 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2d1965992bf0a4c45c63bf10eb90e6beb46d3ad023ed4d45981a6198e0a802b0`  
		Last Modified: Tue, 08 Dec 2026 18:43:15 GMT  
		Size: 1.3 KB (1291 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4456a85322b8404c29241e2f3f9da0afc1df18ad422edc40bab8cbb4e32cdc0f`  
		Last Modified: Tue, 08 Dec 2026 18:43:15 GMT  
		Size: 1.3 KB (1289 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ebaffda3d03929860a170868dd76485e733b46d41bae1897fcde721056495de3`  
		Last Modified: Tue, 08 Dec 2026 18:43:17 GMT  
		Size: 2.5 MB (2472140 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7df8ea61ffcf585aa7f2288545a49ceaa815d840f403b57e7bad6909abbeeda9`  
		Last Modified: Tue, 08 Dec 2026 18:43:15 GMT  
		Size: 1.3 KB (1286 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
