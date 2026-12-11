## `docker:29-windowsservercore-ltsc2022`

```console
$ docker pull docker@sha256:ec48778abc1138b5321cb0333aa78c99cc0ccebd0457a0015147bf1aee7c876d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `docker:29-windowsservercore-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull docker@sha256:f8b068c3a9dbf8ebdc8c6889f6648d24f30c966ce8535a83b75840bc640c8a97
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2324366504 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f941263c9c4d58dcf31daf0e7305d98429852ae9d2094073421d6eeba3d7f3a8`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Fri, 11 Dec 2026 00:35:03 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 00:35:28 GMT
RUN $newPath = ('{0}\docker;{1}' -f $env:ProgramFiles, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	[Environment]::SetEnvironmentVariable('PATH', $newPath, [EnvironmentVariableTarget]::Machine);
# Fri, 11 Dec 2026 00:35:30 GMT
ENV DOCKER_VERSION=29.10.2
# Fri, 11 Dec 2026 00:35:32 GMT
ENV DOCKER_URL=https://download.docker.com/win/static/stable/x86_64/docker-29.10.2.zip
# Fri, 11 Dec 2026 00:35:33 GMT
ENV DOCKER_SHA256=3438bfa948dbdc580c02d2f8679589a3ff18876192ee5ec999275b27a67b54bf
# Fri, 11 Dec 2026 00:36:04 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:DOCKER_URL); 	Invoke-WebRequest -Uri $env:DOCKER_URL -OutFile 'docker.zip'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:DOCKER_SHA256); 	if ((Get-FileHash docker.zip -Algorithm sha256).Hash -ne $env:DOCKER_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	Expand-Archive docker.zip -DestinationPath $env:ProgramFiles; 		Write-Host 'Removing ...'; 	Remove-Item @( 			'docker.zip', 			('{0}\docker\dockerd.exe' -f $env:ProgramFiles) 		) -Force; 		Write-Host 'Verifying install ("docker --version") ...'; 	docker --version; 		Write-Host 'Complete.';
# Fri, 11 Dec 2026 00:36:05 GMT
ENV DOCKER_BUILDX_VERSION=0.39.1
# Fri, 11 Dec 2026 00:36:07 GMT
ENV DOCKER_BUILDX_URL=https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.windows-amd64.exe
# Fri, 11 Dec 2026 00:36:08 GMT
ENV DOCKER_BUILDX_SHA256=4a665d2c71f6f87a42313cb8847b8e834e2dfb1626a1b57fcdbaacf41a6c8387
# Fri, 11 Dec 2026 00:36:33 GMT
RUN $dir = ('{0}\docker\cli-plugins' -f $env:ProgramFiles); 	Write-Host ('Creating {0} ...' -f $dir); 	New-Item -ItemType Directory $dir -Force; 		$plugin = ('{0}\docker-buildx.exe' -f $dir); 	Write-Host ('Downloading {0} ...' -f $env:DOCKER_BUILDX_URL); 	Invoke-WebRequest -Uri $env:DOCKER_BUILDX_URL -OutFile $plugin; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:DOCKER_BUILDX_SHA256); 	if ((Get-FileHash $plugin -Algorithm sha256).Hash -ne $env:DOCKER_BUILDX_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Verifying install ("docker buildx version") ...'; 	docker buildx version; 		Write-Host 'Complete.';
# Fri, 11 Dec 2026 00:36:33 GMT
ENV DOCKER_COMPOSE_VERSION=5.8.1
# Fri, 11 Dec 2026 00:36:34 GMT
ENV DOCKER_COMPOSE_URL=https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-windows-x86_64.exe
# Fri, 11 Dec 2026 00:36:36 GMT
ENV DOCKER_COMPOSE_SHA256=7a0e8c884521adfb5dbf7c6250f89172cd7f5cb68ce284c401cc3fe1a116f988
# Fri, 11 Dec 2026 00:36:54 GMT
RUN $dir = ('{0}\docker\cli-plugins' -f $env:ProgramFiles); 	Write-Host ('Creating {0} ...' -f $dir); 	New-Item -ItemType Directory $dir -Force; 		$plugin = ('{0}\docker-compose.exe' -f $dir); 	Write-Host ('Downloading {0} ...' -f $env:DOCKER_COMPOSE_URL); 	Invoke-WebRequest -Uri $env:DOCKER_COMPOSE_URL -OutFile $plugin; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:DOCKER_COMPOSE_SHA256); 	if ((Get-FileHash $plugin -Algorithm sha256).Hash -ne $env:DOCKER_COMPOSE_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Verifying install ("docker compose version") ...'; 	docker compose version; 		$link = ('{0}\docker\docker-compose.exe' -f $env:ProgramFiles); 	Write-Host ('Linking {0} to {1} ...' -f $plugin, $link); 	New-Item -ItemType SymbolicLink -Path $link -Target $plugin; 		Write-Host 'Verifying install ("docker-compose --version") ...'; 	docker-compose --version; 		Write-Host 'Complete.';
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
	-	`sha256:bf5792b8f92467f7c1346412e895eae6a03fd3389ce6e0d2ba6a7a1df84ebd7e`  
		Last Modified: Fri, 11 Dec 2026 00:37:06 GMT  
		Size: 1.3 KB (1323 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f46c20c0cc94d5790c8a812bc01503865077183e8c94a8b47398306696e5fa9b`  
		Last Modified: Fri, 11 Dec 2026 00:37:07 GMT  
		Size: 343.9 KB (343915 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c8f06adb14cc580b84fc35c2c4ef4045765be6e4d40743e58d311415f52a19b7`  
		Last Modified: Fri, 11 Dec 2026 00:37:04 GMT  
		Size: 1.3 KB (1316 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f5e6172343bb5614cfef24fa4fc25b36e2503706efe2f083252653354e52282c`  
		Last Modified: Fri, 11 Dec 2026 00:37:04 GMT  
		Size: 1.3 KB (1328 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0e1095f91ecb4430aae76c15312462e2275b53210f820b4b69df62c8b8d351dd`  
		Last Modified: Fri, 11 Dec 2026 00:37:04 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e48fc9e310f6851d288d90283e76019e8d4713d4d735f1acd19101a982925677`  
		Last Modified: Fri, 11 Dec 2026 00:37:12 GMT  
		Size: 25.2 MB (25167970 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:24ab1df8b101169845e8a44f5b63e7de94bd998a4d5fc0172471ef8be047b603`  
		Last Modified: Fri, 11 Dec 2026 00:37:02 GMT  
		Size: 1.3 KB (1318 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:09f54bf4957bea4ba94fa18b14bbc5f0f698e82e48c105a144ef6e7cc85056f9`  
		Last Modified: Fri, 11 Dec 2026 00:37:02 GMT  
		Size: 1.3 KB (1321 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:97646eca523c55af80d812935bd7dd434149ba73973c52abbf9f2c336a0b7dd5`  
		Last Modified: Fri, 11 Dec 2026 00:37:02 GMT  
		Size: 1.3 KB (1298 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:44452b1f2b26c170930b5b2a4728f4ba77292980f16445cd0372f32a8dcaa6d1`  
		Last Modified: Fri, 11 Dec 2026 00:37:15 GMT  
		Size: 25.0 MB (24989359 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:05e4a98de322e24066582dd6a232d03866becf7aa228a43fbbc19c742f847147`  
		Last Modified: Fri, 11 Dec 2026 00:37:01 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0bef48eeceaecb29a4f051fbc288519d4fff62adcd1f42571e3d5f58cd8e016b`  
		Last Modified: Fri, 11 Dec 2026 00:37:01 GMT  
		Size: 1.3 KB (1297 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1818f33fe80043c2af6a26bc5d197d33163f376482f6a0abf94ab563055f4387`  
		Last Modified: Fri, 11 Dec 2026 00:37:01 GMT  
		Size: 1.3 KB (1318 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cd64d8e88d3482e6a1388087ca0784bf45bc3feda75bd4b1a8e85bf4e91b2c1e`  
		Last Modified: Fri, 11 Dec 2026 00:37:02 GMT  
		Size: 12.5 MB (12489238 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
