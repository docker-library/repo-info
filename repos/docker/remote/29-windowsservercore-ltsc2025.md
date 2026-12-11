## `docker:29-windowsservercore-ltsc2025`

```console
$ docker pull docker@sha256:afb3d84d42b7afbb24bfea7e280905b1054e484cc917ffb7ddb579afacb935d8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34034; amd64

### `docker:29-windowsservercore-ltsc2025` - windows version 10.0.26100.34034; amd64

```console
$ docker pull docker@sha256:470fee4b96ff4752183ae91994b82f7b3bbab1e88cac0d02d4fdd7aa24de0be4
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2480921817 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ffa22cd292a6a34c045fb8b2ec84f465df523b2a9af42dd747bb31459718ca51`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 09 Dec 2026 20:38:12 GMT
RUN Install update 10.0.26100.34034
# Fri, 11 Dec 2026 00:35:17 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 00:35:27 GMT
RUN $newPath = ('{0}\docker;{1}' -f $env:ProgramFiles, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	[Environment]::SetEnvironmentVariable('PATH', $newPath, [EnvironmentVariableTarget]::Machine);
# Fri, 11 Dec 2026 00:35:28 GMT
ENV DOCKER_VERSION=29.10.2
# Fri, 11 Dec 2026 00:35:28 GMT
ENV DOCKER_URL=https://download.docker.com/win/static/stable/x86_64/docker-29.10.2.zip
# Fri, 11 Dec 2026 00:35:29 GMT
ENV DOCKER_SHA256=3438bfa948dbdc580c02d2f8679589a3ff18876192ee5ec999275b27a67b54bf
# Fri, 11 Dec 2026 00:35:38 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:DOCKER_URL); 	Invoke-WebRequest -Uri $env:DOCKER_URL -OutFile 'docker.zip'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:DOCKER_SHA256); 	if ((Get-FileHash docker.zip -Algorithm sha256).Hash -ne $env:DOCKER_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	Expand-Archive docker.zip -DestinationPath $env:ProgramFiles; 		Write-Host 'Removing ...'; 	Remove-Item @( 			'docker.zip', 			('{0}\docker\dockerd.exe' -f $env:ProgramFiles) 		) -Force; 		Write-Host 'Verifying install ("docker --version") ...'; 	docker --version; 		Write-Host 'Complete.';
# Fri, 11 Dec 2026 00:35:39 GMT
ENV DOCKER_BUILDX_VERSION=0.39.1
# Fri, 11 Dec 2026 00:35:40 GMT
ENV DOCKER_BUILDX_URL=https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.windows-amd64.exe
# Fri, 11 Dec 2026 00:35:41 GMT
ENV DOCKER_BUILDX_SHA256=4a665d2c71f6f87a42313cb8847b8e834e2dfb1626a1b57fcdbaacf41a6c8387
# Fri, 11 Dec 2026 00:35:48 GMT
RUN $dir = ('{0}\docker\cli-plugins' -f $env:ProgramFiles); 	Write-Host ('Creating {0} ...' -f $dir); 	New-Item -ItemType Directory $dir -Force; 		$plugin = ('{0}\docker-buildx.exe' -f $dir); 	Write-Host ('Downloading {0} ...' -f $env:DOCKER_BUILDX_URL); 	Invoke-WebRequest -Uri $env:DOCKER_BUILDX_URL -OutFile $plugin; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:DOCKER_BUILDX_SHA256); 	if ((Get-FileHash $plugin -Algorithm sha256).Hash -ne $env:DOCKER_BUILDX_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Verifying install ("docker buildx version") ...'; 	docker buildx version; 		Write-Host 'Complete.';
# Fri, 11 Dec 2026 00:35:49 GMT
ENV DOCKER_COMPOSE_VERSION=5.8.1
# Fri, 11 Dec 2026 00:35:50 GMT
ENV DOCKER_COMPOSE_URL=https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-windows-x86_64.exe
# Fri, 11 Dec 2026 00:35:50 GMT
ENV DOCKER_COMPOSE_SHA256=7a0e8c884521adfb5dbf7c6250f89172cd7f5cb68ce284c401cc3fe1a116f988
# Fri, 11 Dec 2026 00:35:57 GMT
RUN $dir = ('{0}\docker\cli-plugins' -f $env:ProgramFiles); 	Write-Host ('Creating {0} ...' -f $dir); 	New-Item -ItemType Directory $dir -Force; 		$plugin = ('{0}\docker-compose.exe' -f $dir); 	Write-Host ('Downloading {0} ...' -f $env:DOCKER_COMPOSE_URL); 	Invoke-WebRequest -Uri $env:DOCKER_COMPOSE_URL -OutFile $plugin; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:DOCKER_COMPOSE_SHA256); 	if ((Get-FileHash $plugin -Algorithm sha256).Hash -ne $env:DOCKER_COMPOSE_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Verifying install ("docker compose version") ...'; 	docker compose version; 		$link = ('{0}\docker\docker-compose.exe' -f $env:ProgramFiles); 	Write-Host ('Linking {0} to {1} ...' -f $plugin, $link); 	New-Item -ItemType SymbolicLink -Path $link -Target $plugin; 		Write-Host 'Verifying install ("docker-compose --version") ...'; 	docker-compose --version; 		Write-Host 'Complete.';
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
	-	`sha256:b49ce3d0fb4c460509dabff4b4eae1e661686b0b28744fae2f8927c32162f132`  
		Last Modified: Fri, 11 Dec 2026 00:36:06 GMT  
		Size: 1.3 KB (1286 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c5b354171ad6ae9c38430ce10c89e3a9aae4387c9f5d45dc2b2057950529d038`  
		Last Modified: Fri, 11 Dec 2026 00:36:06 GMT  
		Size: 355.3 KB (355298 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:09dbde1b83167ee33c4e3d3325b9ede060dd4081aea33238dba47f3b80ee04f4`  
		Last Modified: Fri, 11 Dec 2026 00:36:04 GMT  
		Size: 1.3 KB (1289 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d277fccc7ccf1ee74dd66ef4d17258ee7c67c428212af3ac4015667852330b4e`  
		Last Modified: Fri, 11 Dec 2026 00:36:04 GMT  
		Size: 1.3 KB (1297 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:dab28a3167df0e338062e41d44a34a11e66487cc349913f15cdc352f99bae015`  
		Last Modified: Fri, 11 Dec 2026 00:36:04 GMT  
		Size: 1.3 KB (1305 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4f115ce1f5c21ba98ebc7661ba4e39bd60dd58499e5f922caa9202ca4d1552a5`  
		Last Modified: Fri, 11 Dec 2026 00:36:07 GMT  
		Size: 25.2 MB (25186226 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8e69955d5189ebafffc7f35916b6b9bcec0fe0a33463457f9de2cfdcc023b9e2`  
		Last Modified: Fri, 11 Dec 2026 00:36:03 GMT  
		Size: 1.3 KB (1283 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8550769c7a67ba1d7b1e4668b279bd106585b40b6346e94034fd13a3920e2d12`  
		Last Modified: Fri, 11 Dec 2026 00:36:03 GMT  
		Size: 1.3 KB (1285 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2e42ccd5b0b72000233829a14b0d08c8deae57bce27485ce84c5ffccc1d643a4`  
		Last Modified: Fri, 11 Dec 2026 00:36:03 GMT  
		Size: 1.3 KB (1296 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:aad565b325fa814dfb00dddf39246207c7afd5690ec1209804a7b2ebdd8b261f`  
		Last Modified: Fri, 11 Dec 2026 00:36:04 GMT  
		Size: 25.0 MB (24996376 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:352572653bca6a19fbdd0ed747882d7a8dc6307ad2510c59c2b58ffc0d5d3a2b`  
		Last Modified: Fri, 11 Dec 2026 00:36:01 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c23a49ab2852f97ecdad3bbc5884e87044e024bf75c87c691d83183766afbf8d`  
		Last Modified: Fri, 11 Dec 2026 00:36:01 GMT  
		Size: 1.3 KB (1261 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:23f4e48e4dd9b73238ac1d8d794e7148160cd93200b9e2a246f4d95a0985d3aa`  
		Last Modified: Fri, 11 Dec 2026 00:36:01 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c6b6153b76a4f735762549af2a6e337200f7f944a7c33d0c46f5c8a7a3a48dd8`  
		Last Modified: Fri, 11 Dec 2026 00:36:03 GMT  
		Size: 12.5 MB (12501828 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
