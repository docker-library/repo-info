## `docker:29-windowsservercore`

```console
$ docker pull docker@sha256:409c92760a8ae5403eb93264114900115e2f9ba7290aba67fa083b14660c7a22
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.33828; amd64
	-	windows version 10.0.20348.5873; amd64

### `docker:29-windowsservercore` - windows version 10.0.26100.33828; amd64

```console
$ docker pull docker@sha256:6724e6d84b5284790c71c2177c3998b130c35981a745f2a68581f7d16eca74e9
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2470206978 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:46de852f8ee931fcf55c14c9dbbcde83db13059e4fe00d1d91023f480b6783d5`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 11 Nov 2026 23:09:50 GMT
RUN Install update 10.0.26100.33828
# Tue, 08 Dec 2026 01:23:45 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 01:24:52 GMT
RUN $newPath = ('{0}\docker;{1}' -f $env:ProgramFiles, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	[Environment]::SetEnvironmentVariable('PATH', $newPath, [EnvironmentVariableTarget]::Machine);
# Tue, 08 Dec 2026 01:24:53 GMT
ENV DOCKER_VERSION=29.10.1
# Tue, 08 Dec 2026 01:24:55 GMT
ENV DOCKER_URL=https://download.docker.com/win/static/stable/x86_64/docker-29.10.1.zip
# Tue, 08 Dec 2026 01:24:56 GMT
ENV DOCKER_SHA256=cda7ca0c5d7f7373ffbeec50d811de64c22efc43d2cbd10a2e4c95fdea3f4a09
# Tue, 08 Dec 2026 01:25:11 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:DOCKER_URL); 	Invoke-WebRequest -Uri $env:DOCKER_URL -OutFile 'docker.zip'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:DOCKER_SHA256); 	if ((Get-FileHash docker.zip -Algorithm sha256).Hash -ne $env:DOCKER_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	Expand-Archive docker.zip -DestinationPath $env:ProgramFiles; 		Write-Host 'Removing ...'; 	Remove-Item @( 			'docker.zip', 			('{0}\docker\dockerd.exe' -f $env:ProgramFiles) 		) -Force; 		Write-Host 'Verifying install ("docker --version") ...'; 	docker --version; 		Write-Host 'Complete.';
# Tue, 08 Dec 2026 01:25:12 GMT
ENV DOCKER_BUILDX_VERSION=0.39.1
# Tue, 08 Dec 2026 01:25:12 GMT
ENV DOCKER_BUILDX_URL=https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.windows-amd64.exe
# Tue, 08 Dec 2026 01:25:14 GMT
ENV DOCKER_BUILDX_SHA256=4a665d2c71f6f87a42313cb8847b8e834e2dfb1626a1b57fcdbaacf41a6c8387
# Tue, 08 Dec 2026 01:25:22 GMT
RUN $dir = ('{0}\docker\cli-plugins' -f $env:ProgramFiles); 	Write-Host ('Creating {0} ...' -f $dir); 	New-Item -ItemType Directory $dir -Force; 		$plugin = ('{0}\docker-buildx.exe' -f $dir); 	Write-Host ('Downloading {0} ...' -f $env:DOCKER_BUILDX_URL); 	Invoke-WebRequest -Uri $env:DOCKER_BUILDX_URL -OutFile $plugin; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:DOCKER_BUILDX_SHA256); 	if ((Get-FileHash $plugin -Algorithm sha256).Hash -ne $env:DOCKER_BUILDX_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Verifying install ("docker buildx version") ...'; 	docker buildx version; 		Write-Host 'Complete.';
# Tue, 08 Dec 2026 01:25:24 GMT
ENV DOCKER_COMPOSE_VERSION=5.8.1
# Tue, 08 Dec 2026 01:25:25 GMT
ENV DOCKER_COMPOSE_URL=https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-windows-x86_64.exe
# Tue, 08 Dec 2026 01:25:25 GMT
ENV DOCKER_COMPOSE_SHA256=7a0e8c884521adfb5dbf7c6250f89172cd7f5cb68ce284c401cc3fe1a116f988
# Tue, 08 Dec 2026 01:25:33 GMT
RUN $dir = ('{0}\docker\cli-plugins' -f $env:ProgramFiles); 	Write-Host ('Creating {0} ...' -f $dir); 	New-Item -ItemType Directory $dir -Force; 		$plugin = ('{0}\docker-compose.exe' -f $dir); 	Write-Host ('Downloading {0} ...' -f $env:DOCKER_COMPOSE_URL); 	Invoke-WebRequest -Uri $env:DOCKER_COMPOSE_URL -OutFile $plugin; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:DOCKER_COMPOSE_SHA256); 	if ((Get-FileHash $plugin -Algorithm sha256).Hash -ne $env:DOCKER_COMPOSE_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Verifying install ("docker compose version") ...'; 	docker compose version; 		$link = ('{0}\docker\docker-compose.exe' -f $env:ProgramFiles); 	Write-Host ('Linking {0} to {1} ...' -f $plugin, $link); 	New-Item -ItemType SymbolicLink -Path $link -Target $plugin; 		Write-Host 'Verifying install ("docker-compose --version") ...'; 	docker-compose --version; 		Write-Host 'Complete.';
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
	-	`sha256:07905f364b437b30e584bba656282568af7d7e42d5287131ec2d66803bb5bd24`  
		Last Modified: Tue, 08 Dec 2026 01:25:42 GMT  
		Size: 1.3 KB (1283 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:688e3df056adcda6612061be059fa7ac97f28a900d142ddc5bfbdcf2e956f515`  
		Last Modified: Tue, 08 Dec 2026 01:25:43 GMT  
		Size: 377.4 KB (377413 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ede5b152c4c116b3ac9595185c836fcbbb439ab8eba5c5b1257e70d59ace05a2`  
		Last Modified: Tue, 08 Dec 2026 01:25:41 GMT  
		Size: 1.3 KB (1262 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:abfd38a1a3d5b6ef6bf1bb78ef58e673ee2eb661e2a8a24d83c435195e892417`  
		Last Modified: Tue, 08 Dec 2026 01:25:41 GMT  
		Size: 1.3 KB (1284 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ff0b01fff0c77682a54f0a438b647cae7224ed91acb325be0bf5c90bd0f70147`  
		Last Modified: Tue, 08 Dec 2026 01:25:41 GMT  
		Size: 1.3 KB (1291 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:33ff79b1d1bdf425eff7a3e4b3c0030f6bd34838f3cbdfc64e5e651ea33024f2`  
		Last Modified: Tue, 08 Dec 2026 01:25:50 GMT  
		Size: 25.2 MB (25212209 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d6fc11ffccfee5fbe481447ebd0da3caba6b651154e0368f291a42baabd9564e`  
		Last Modified: Tue, 08 Dec 2026 01:25:39 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c51ed684a330a06d5acc3c31f3663af63470d3bce37d2baeab20533aa08a67ee`  
		Last Modified: Tue, 08 Dec 2026 01:25:39 GMT  
		Size: 1.3 KB (1296 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:355afa1ae37e9149bf5575629eea25da8d5991a56fad0321bd092c646b1d1dca`  
		Last Modified: Tue, 08 Dec 2026 01:25:39 GMT  
		Size: 1.3 KB (1321 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:44be152c645e91c0d6079ba372d564f18e714e0bada1c3e304ea9e9b756ee184`  
		Last Modified: Tue, 08 Dec 2026 01:25:41 GMT  
		Size: 25.0 MB (25015936 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2c718cb3f6e68202d0dbb0671bcb3ae959fc8df487673ebc70dd58121fc91e4e`  
		Last Modified: Tue, 08 Dec 2026 01:25:38 GMT  
		Size: 1.3 KB (1257 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3d55f8583445b546dd0c144621bea3637ae5dcd9252af90c47bcb479b00191c7`  
		Last Modified: Tue, 08 Dec 2026 01:25:38 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:030e2e131d3340f482b0feef4e3362ddce3ed2ed445983b7793c9083975e3d1d`  
		Last Modified: Tue, 08 Dec 2026 01:25:38 GMT  
		Size: 1.3 KB (1281 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cec49527bc1df523ae16e0c73685f5355e2f2d9d63c4b9a7e1aba32e068f2b6b`  
		Last Modified: Tue, 08 Dec 2026 01:25:39 GMT  
		Size: 12.5 MB (12520841 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `docker:29-windowsservercore` - windows version 10.0.20348.5873; amd64

```console
$ docker pull docker@sha256:003eb222052c82db57796c28283b9046746e51ed1a78ce91fc3dc659d95b2c2a
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2309056884 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a7ce4f7ee9e2b751237ab9060699f727072442e4d0db8da9abfb6cff57c617f1`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Thu, 12 Nov 2026 02:40:01 GMT
RUN Install update 10.0.20348.5873
# Tue, 08 Dec 2026 01:24:50 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 01:26:14 GMT
RUN $newPath = ('{0}\docker;{1}' -f $env:ProgramFiles, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	[Environment]::SetEnvironmentVariable('PATH', $newPath, [EnvironmentVariableTarget]::Machine);
# Tue, 08 Dec 2026 01:26:15 GMT
ENV DOCKER_VERSION=29.10.1
# Tue, 08 Dec 2026 01:26:17 GMT
ENV DOCKER_URL=https://download.docker.com/win/static/stable/x86_64/docker-29.10.1.zip
# Tue, 08 Dec 2026 01:26:20 GMT
ENV DOCKER_SHA256=cda7ca0c5d7f7373ffbeec50d811de64c22efc43d2cbd10a2e4c95fdea3f4a09
# Tue, 08 Dec 2026 01:26:54 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:DOCKER_URL); 	Invoke-WebRequest -Uri $env:DOCKER_URL -OutFile 'docker.zip'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:DOCKER_SHA256); 	if ((Get-FileHash docker.zip -Algorithm sha256).Hash -ne $env:DOCKER_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	Expand-Archive docker.zip -DestinationPath $env:ProgramFiles; 		Write-Host 'Removing ...'; 	Remove-Item @( 			'docker.zip', 			('{0}\docker\dockerd.exe' -f $env:ProgramFiles) 		) -Force; 		Write-Host 'Verifying install ("docker --version") ...'; 	docker --version; 		Write-Host 'Complete.';
# Tue, 08 Dec 2026 01:26:55 GMT
ENV DOCKER_BUILDX_VERSION=0.39.1
# Tue, 08 Dec 2026 01:26:57 GMT
ENV DOCKER_BUILDX_URL=https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.windows-amd64.exe
# Tue, 08 Dec 2026 01:26:58 GMT
ENV DOCKER_BUILDX_SHA256=4a665d2c71f6f87a42313cb8847b8e834e2dfb1626a1b57fcdbaacf41a6c8387
# Tue, 08 Dec 2026 01:27:24 GMT
RUN $dir = ('{0}\docker\cli-plugins' -f $env:ProgramFiles); 	Write-Host ('Creating {0} ...' -f $dir); 	New-Item -ItemType Directory $dir -Force; 		$plugin = ('{0}\docker-buildx.exe' -f $dir); 	Write-Host ('Downloading {0} ...' -f $env:DOCKER_BUILDX_URL); 	Invoke-WebRequest -Uri $env:DOCKER_BUILDX_URL -OutFile $plugin; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:DOCKER_BUILDX_SHA256); 	if ((Get-FileHash $plugin -Algorithm sha256).Hash -ne $env:DOCKER_BUILDX_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Verifying install ("docker buildx version") ...'; 	docker buildx version; 		Write-Host 'Complete.';
# Tue, 08 Dec 2026 01:27:25 GMT
ENV DOCKER_COMPOSE_VERSION=5.8.1
# Tue, 08 Dec 2026 01:27:26 GMT
ENV DOCKER_COMPOSE_URL=https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-windows-x86_64.exe
# Tue, 08 Dec 2026 01:27:27 GMT
ENV DOCKER_COMPOSE_SHA256=7a0e8c884521adfb5dbf7c6250f89172cd7f5cb68ce284c401cc3fe1a116f988
# Tue, 08 Dec 2026 01:27:42 GMT
RUN $dir = ('{0}\docker\cli-plugins' -f $env:ProgramFiles); 	Write-Host ('Creating {0} ...' -f $dir); 	New-Item -ItemType Directory $dir -Force; 		$plugin = ('{0}\docker-compose.exe' -f $dir); 	Write-Host ('Downloading {0} ...' -f $env:DOCKER_COMPOSE_URL); 	Invoke-WebRequest -Uri $env:DOCKER_COMPOSE_URL -OutFile $plugin; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:DOCKER_COMPOSE_SHA256); 	if ((Get-FileHash $plugin -Algorithm sha256).Hash -ne $env:DOCKER_COMPOSE_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Verifying install ("docker compose version") ...'; 	docker compose version; 		$link = ('{0}\docker\docker-compose.exe' -f $env:ProgramFiles); 	Write-Host ('Linking {0} to {1} ...' -f $plugin, $link); 	New-Item -ItemType SymbolicLink -Path $link -Target $plugin; 		Write-Host 'Verifying install ("docker-compose --version") ...'; 	docker-compose --version; 		Write-Host 'Complete.';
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
	-	`sha256:cbfedcf1e16652a6f2de368ef40c2f41711809728365a90a385dbbddd09fddbf`  
		Last Modified: Tue, 08 Dec 2026 01:27:52 GMT  
		Size: 1.3 KB (1321 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:632991acfd0b18b067b1d98f482425ef63f6f3641ece13ac058a3dd7d0c12905`  
		Last Modified: Tue, 08 Dec 2026 01:27:52 GMT  
		Size: 360.0 KB (359982 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3f91b6e0f9a64a630eba576051768968af9a5884a746f80a3fd60cf310a62ef6`  
		Last Modified: Tue, 08 Dec 2026 01:27:50 GMT  
		Size: 1.3 KB (1320 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c8753c74647c6d962975b497f06aca36c5dbdf9165686445f514020a5d0e7886`  
		Last Modified: Tue, 08 Dec 2026 01:27:50 GMT  
		Size: 1.3 KB (1308 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c1f71670543c6336932b6610fa6a83b5a081228c0020dfd80377557bd95e5f46`  
		Last Modified: Tue, 08 Dec 2026 01:27:50 GMT  
		Size: 1.3 KB (1338 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:dcc17af7b43b67e765623d98e69925889e0699d7efa47d6c798cde579a00cad8`  
		Last Modified: Tue, 08 Dec 2026 01:27:58 GMT  
		Size: 25.2 MB (25157070 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5969bde12a656b28c244d4f82037a5713bb13a488e48fb9b7b69a0d81e432a3e`  
		Last Modified: Tue, 08 Dec 2026 01:27:48 GMT  
		Size: 1.3 KB (1331 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3ab27170346f0279d59ee3f236ca24f30aeb68ef8fc7c08ac94460bb83a3bbe6`  
		Last Modified: Tue, 08 Dec 2026 01:27:48 GMT  
		Size: 1.3 KB (1295 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3546c1489734d40668c05a73bf6a657f4aa6bc566a07fff86ca9da6c8b825bd4`  
		Last Modified: Tue, 08 Dec 2026 01:27:48 GMT  
		Size: 1.3 KB (1291 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d464e4e9fdce520d92e15a98e2b41a45b6ddfed4beb2d466ae112e1075f2273a`  
		Last Modified: Tue, 08 Dec 2026 01:28:04 GMT  
		Size: 25.0 MB (24968143 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c0e5c79459672b8e613f0720e5196eaa8cc61d45be9983938855c359dc7872f7`  
		Last Modified: Tue, 08 Dec 2026 01:27:46 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:afb676a054685c7377167844ae72dedab8098d43c3387c2aa369f0b43f1f1ecc`  
		Last Modified: Tue, 08 Dec 2026 01:27:46 GMT  
		Size: 1.3 KB (1334 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:92698d600a6056cc9fe48207c9f2b7f14139acab407f5665e0322ca68f19661c`  
		Last Modified: Tue, 08 Dec 2026 01:27:46 GMT  
		Size: 1.3 KB (1297 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bf314ece83e3ab1857eda77e0796b891d620e2cb286f248220c7d37fe4a3d661`  
		Last Modified: Tue, 08 Dec 2026 01:27:48 GMT  
		Size: 12.5 MB (12467857 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
