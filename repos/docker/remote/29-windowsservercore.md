## `docker:29-windowsservercore`

```console
$ docker pull docker@sha256:526c030f6028c796769e1738dd33b984604f596b2c6f7f7ef12301694be25967
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34029; amd64
	-	windows version 10.0.20348.6016; amd64

### `docker:29-windowsservercore` - windows version 10.0.26100.34029; amd64

```console
$ docker pull docker@sha256:7364716defeb8ac21c7466d7f54976c0675605323620703695b45300042dae7a
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2480623645 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:21f29e0032ec7b5e8d2790f618df91a7089eb562edb60628dfd8a95ace04603c`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Sat, 05 Dec 2026 21:01:55 GMT
RUN Install update 10.0.26100.34029
# Tue, 08 Dec 2026 22:04:24 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 22:04:36 GMT
RUN $newPath = ('{0}\docker;{1}' -f $env:ProgramFiles, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	[Environment]::SetEnvironmentVariable('PATH', $newPath, [EnvironmentVariableTarget]::Machine);
# Tue, 08 Dec 2026 22:04:37 GMT
ENV DOCKER_VERSION=29.10.1
# Tue, 08 Dec 2026 22:04:37 GMT
ENV DOCKER_URL=https://download.docker.com/win/static/stable/x86_64/docker-29.10.1.zip
# Tue, 08 Dec 2026 22:04:38 GMT
ENV DOCKER_SHA256=cda7ca0c5d7f7373ffbeec50d811de64c22efc43d2cbd10a2e4c95fdea3f4a09
# Tue, 08 Dec 2026 22:04:47 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:DOCKER_URL); 	Invoke-WebRequest -Uri $env:DOCKER_URL -OutFile 'docker.zip'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:DOCKER_SHA256); 	if ((Get-FileHash docker.zip -Algorithm sha256).Hash -ne $env:DOCKER_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	Expand-Archive docker.zip -DestinationPath $env:ProgramFiles; 		Write-Host 'Removing ...'; 	Remove-Item @( 			'docker.zip', 			('{0}\docker\dockerd.exe' -f $env:ProgramFiles) 		) -Force; 		Write-Host 'Verifying install ("docker --version") ...'; 	docker --version; 		Write-Host 'Complete.';
# Tue, 08 Dec 2026 22:04:47 GMT
ENV DOCKER_BUILDX_VERSION=0.39.1
# Tue, 08 Dec 2026 22:04:48 GMT
ENV DOCKER_BUILDX_URL=https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.windows-amd64.exe
# Tue, 08 Dec 2026 22:04:48 GMT
ENV DOCKER_BUILDX_SHA256=4a665d2c71f6f87a42313cb8847b8e834e2dfb1626a1b57fcdbaacf41a6c8387
# Tue, 08 Dec 2026 22:04:56 GMT
RUN $dir = ('{0}\docker\cli-plugins' -f $env:ProgramFiles); 	Write-Host ('Creating {0} ...' -f $dir); 	New-Item -ItemType Directory $dir -Force; 		$plugin = ('{0}\docker-buildx.exe' -f $dir); 	Write-Host ('Downloading {0} ...' -f $env:DOCKER_BUILDX_URL); 	Invoke-WebRequest -Uri $env:DOCKER_BUILDX_URL -OutFile $plugin; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:DOCKER_BUILDX_SHA256); 	if ((Get-FileHash $plugin -Algorithm sha256).Hash -ne $env:DOCKER_BUILDX_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Verifying install ("docker buildx version") ...'; 	docker buildx version; 		Write-Host 'Complete.';
# Tue, 08 Dec 2026 22:04:56 GMT
ENV DOCKER_COMPOSE_VERSION=5.8.1
# Tue, 08 Dec 2026 22:04:57 GMT
ENV DOCKER_COMPOSE_URL=https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-windows-x86_64.exe
# Tue, 08 Dec 2026 22:04:57 GMT
ENV DOCKER_COMPOSE_SHA256=7a0e8c884521adfb5dbf7c6250f89172cd7f5cb68ce284c401cc3fe1a116f988
# Tue, 08 Dec 2026 22:05:04 GMT
RUN $dir = ('{0}\docker\cli-plugins' -f $env:ProgramFiles); 	Write-Host ('Creating {0} ...' -f $dir); 	New-Item -ItemType Directory $dir -Force; 		$plugin = ('{0}\docker-compose.exe' -f $dir); 	Write-Host ('Downloading {0} ...' -f $env:DOCKER_COMPOSE_URL); 	Invoke-WebRequest -Uri $env:DOCKER_COMPOSE_URL -OutFile $plugin; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:DOCKER_COMPOSE_SHA256); 	if ((Get-FileHash $plugin -Algorithm sha256).Hash -ne $env:DOCKER_COMPOSE_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Verifying install ("docker compose version") ...'; 	docker compose version; 		$link = ('{0}\docker\docker-compose.exe' -f $env:ProgramFiles); 	Write-Host ('Linking {0} to {1} ...' -f $plugin, $link); 	New-Item -ItemType SymbolicLink -Path $link -Target $plugin; 		Write-Host 'Verifying install ("docker-compose --version") ...'; 	docker-compose --version; 		Write-Host 'Complete.';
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
	-	`sha256:b769655d237ee88964048d3f7c95ffed2847d281e59d53edfd2e3c9770f81b3c`  
		Last Modified: Tue, 08 Dec 2026 22:05:13 GMT  
		Size: 1.3 KB (1288 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c9441f0011f25bcf5f55b6e9600e74de2680de61206ab27df1213d4cfb2dc5ac`  
		Last Modified: Tue, 08 Dec 2026 22:05:13 GMT  
		Size: 331.5 KB (331524 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8a1dbfb768cdf1dfa247da1571e3aaf8312ce68a375eacef032e6378e9c7ed45`  
		Last Modified: Tue, 08 Dec 2026 22:05:11 GMT  
		Size: 1.3 KB (1260 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:897268a5af842ec7e85bbd7ebd66584022fb8ff17f5b9cc8429106a9f1b1100c`  
		Last Modified: Tue, 08 Dec 2026 22:05:11 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:305236983b275acf0b22322a497c47586808c8661ef4114123656ff3770d482f`  
		Last Modified: Tue, 08 Dec 2026 22:05:11 GMT  
		Size: 1.3 KB (1262 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bacba7ed3c34a125fe5510c8351002e604349328f5a53e00ced6a30bc5250ae9`  
		Last Modified: Tue, 08 Dec 2026 22:05:14 GMT  
		Size: 25.2 MB (25217454 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ab3310788d1afd61f580f3ea6fa768d8621ec9073828fd595eb676c07f4d17b5`  
		Last Modified: Tue, 08 Dec 2026 22:05:10 GMT  
		Size: 1.3 KB (1298 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0061006432bfda58c673eb9c0449ea5c9d3275810428638c5540f139c5df8731`  
		Last Modified: Tue, 08 Dec 2026 22:05:10 GMT  
		Size: 1.3 KB (1298 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:438e37eafd3af8edd057faa26842770bc4672e9d7b96142d791512c48e8aba54`  
		Last Modified: Tue, 08 Dec 2026 22:05:10 GMT  
		Size: 1.3 KB (1301 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1879a7d0f31f5f806585b6170b608aaa34b6b1eda9dd58617305470e82911071`  
		Last Modified: Tue, 08 Dec 2026 22:05:11 GMT  
		Size: 25.0 MB (25000868 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ad3649374b239df48849d22502c16b0ab691a88f557263cbbbff6d2e306c44fa`  
		Last Modified: Tue, 08 Dec 2026 22:05:08 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6ebcb25a554851ab0dd087146166e0a1fd93a698e918617f11d2bff8fed14050`  
		Last Modified: Tue, 08 Dec 2026 22:05:08 GMT  
		Size: 1.3 KB (1263 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f581655ff3d1a2883f29e3aff8d16cc400c2ed268dde41a00eb14991495f3572`  
		Last Modified: Tue, 08 Dec 2026 22:05:08 GMT  
		Size: 1.3 KB (1264 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a72ec2cbe4fa6df8f17b13372525ec422fccf4066eed23f7bc787fd12f12f9b4`  
		Last Modified: Tue, 08 Dec 2026 22:05:10 GMT  
		Size: 12.5 MB (12504543 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `docker:29-windowsservercore` - windows version 10.0.20348.6016; amd64

```console
$ docker pull docker@sha256:0e20e2df0e56208eded13991689f0d53e9578460a36fe130cae96ce36d937061
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2324285032 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac01678966e44e0ab3fe44c4cb492f3048edfa369372accb0163223c45eca6b5`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Mon, 07 Dec 2026 01:50:05 GMT
RUN Install update 10.0.20348.6016
# Tue, 08 Dec 2026 22:03:41 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 22:03:59 GMT
RUN $newPath = ('{0}\docker;{1}' -f $env:ProgramFiles, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	[Environment]::SetEnvironmentVariable('PATH', $newPath, [EnvironmentVariableTarget]::Machine);
# Tue, 08 Dec 2026 22:04:00 GMT
ENV DOCKER_VERSION=29.10.1
# Tue, 08 Dec 2026 22:04:01 GMT
ENV DOCKER_URL=https://download.docker.com/win/static/stable/x86_64/docker-29.10.1.zip
# Tue, 08 Dec 2026 22:04:02 GMT
ENV DOCKER_SHA256=cda7ca0c5d7f7373ffbeec50d811de64c22efc43d2cbd10a2e4c95fdea3f4a09
# Tue, 08 Dec 2026 22:04:15 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:DOCKER_URL); 	Invoke-WebRequest -Uri $env:DOCKER_URL -OutFile 'docker.zip'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:DOCKER_SHA256); 	if ((Get-FileHash docker.zip -Algorithm sha256).Hash -ne $env:DOCKER_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	Expand-Archive docker.zip -DestinationPath $env:ProgramFiles; 		Write-Host 'Removing ...'; 	Remove-Item @( 			'docker.zip', 			('{0}\docker\dockerd.exe' -f $env:ProgramFiles) 		) -Force; 		Write-Host 'Verifying install ("docker --version") ...'; 	docker --version; 		Write-Host 'Complete.';
# Tue, 08 Dec 2026 22:04:16 GMT
ENV DOCKER_BUILDX_VERSION=0.39.1
# Tue, 08 Dec 2026 22:04:16 GMT
ENV DOCKER_BUILDX_URL=https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.windows-amd64.exe
# Tue, 08 Dec 2026 22:04:17 GMT
ENV DOCKER_BUILDX_SHA256=4a665d2c71f6f87a42313cb8847b8e834e2dfb1626a1b57fcdbaacf41a6c8387
# Tue, 08 Dec 2026 22:04:24 GMT
RUN $dir = ('{0}\docker\cli-plugins' -f $env:ProgramFiles); 	Write-Host ('Creating {0} ...' -f $dir); 	New-Item -ItemType Directory $dir -Force; 		$plugin = ('{0}\docker-buildx.exe' -f $dir); 	Write-Host ('Downloading {0} ...' -f $env:DOCKER_BUILDX_URL); 	Invoke-WebRequest -Uri $env:DOCKER_BUILDX_URL -OutFile $plugin; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:DOCKER_BUILDX_SHA256); 	if ((Get-FileHash $plugin -Algorithm sha256).Hash -ne $env:DOCKER_BUILDX_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Verifying install ("docker buildx version") ...'; 	docker buildx version; 		Write-Host 'Complete.';
# Tue, 08 Dec 2026 22:04:25 GMT
ENV DOCKER_COMPOSE_VERSION=5.8.1
# Tue, 08 Dec 2026 22:04:25 GMT
ENV DOCKER_COMPOSE_URL=https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-windows-x86_64.exe
# Tue, 08 Dec 2026 22:04:26 GMT
ENV DOCKER_COMPOSE_SHA256=7a0e8c884521adfb5dbf7c6250f89172cd7f5cb68ce284c401cc3fe1a116f988
# Tue, 08 Dec 2026 22:04:32 GMT
RUN $dir = ('{0}\docker\cli-plugins' -f $env:ProgramFiles); 	Write-Host ('Creating {0} ...' -f $dir); 	New-Item -ItemType Directory $dir -Force; 		$plugin = ('{0}\docker-compose.exe' -f $dir); 	Write-Host ('Downloading {0} ...' -f $env:DOCKER_COMPOSE_URL); 	Invoke-WebRequest -Uri $env:DOCKER_COMPOSE_URL -OutFile $plugin; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:DOCKER_COMPOSE_SHA256); 	if ((Get-FileHash $plugin -Algorithm sha256).Hash -ne $env:DOCKER_COMPOSE_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Verifying install ("docker compose version") ...'; 	docker compose version; 		$link = ('{0}\docker\docker-compose.exe' -f $env:ProgramFiles); 	Write-Host ('Linking {0} to {1} ...' -f $plugin, $link); 	New-Item -ItemType SymbolicLink -Path $link -Target $plugin; 		Write-Host 'Verifying install ("docker-compose --version") ...'; 	docker-compose --version; 		Write-Host 'Complete.';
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
	-	`sha256:a27d7a76b3c76a17c8482dd34bb77381112a94f6cfd7a9dea0bcd77188bcaa47`  
		Last Modified: Tue, 08 Dec 2026 22:04:42 GMT  
		Size: 343.0 KB (343008 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c6ef3ef674fe581ded39c6187fe8d2db696a84956f7cecf6e58f60ab024bd24c`  
		Last Modified: Tue, 08 Dec 2026 22:04:40 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c2b8cfadff96b3ed22165232bfb185d25f5c2c8107fb1ea4ffbcb2bbd02df610`  
		Last Modified: Tue, 08 Dec 2026 22:04:40 GMT  
		Size: 1.3 KB (1326 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:503c86698709b2b2dedf843e2779865da74fc5ae39845fc7b83d9651665b06d2`  
		Last Modified: Tue, 08 Dec 2026 22:04:40 GMT  
		Size: 1.3 KB (1323 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:487c4d99b893ca193577d6aebfb7734cfe0ee7ce3b227451b12e2c0e1ff70452`  
		Last Modified: Tue, 08 Dec 2026 22:04:42 GMT  
		Size: 25.2 MB (25175217 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6da2b33acb07f92906325230de37bef4ef8e7b9bd238404de5d3165cc9978866`  
		Last Modified: Tue, 08 Dec 2026 22:04:38 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:69bd179d14c2fa142b62189b4f188e137ddac18dfb58423aefb2610c1239aebc`  
		Last Modified: Tue, 08 Dec 2026 22:04:38 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cd3a5db995111c2c05b7def29750209d9c195ba3434aacec91993bae7d45cc29`  
		Last Modified: Tue, 08 Dec 2026 22:04:38 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a823d5198dc2b44216a9dcd664af161af4d503a248a2560170b1ab71a9f6afba`  
		Last Modified: Tue, 08 Dec 2026 22:04:39 GMT  
		Size: 25.0 MB (24988189 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:95b387b0ce7286b06b7d6be6d6e7a2463834ef8bb80858b2ac2872186bf64220`  
		Last Modified: Tue, 08 Dec 2026 22:04:36 GMT  
		Size: 1.3 KB (1338 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:321b7aea4ad363c7c6a651485531a4c266a0dc4b971c48e563da5698873ffe0c`  
		Last Modified: Tue, 08 Dec 2026 22:04:36 GMT  
		Size: 1.3 KB (1324 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:711904b0fc8a1e1ea53738996b4580dc349eb61b6cc38d5d3f6daf2b1c4f394f`  
		Last Modified: Tue, 08 Dec 2026 22:04:36 GMT  
		Size: 1.3 KB (1324 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c30bd00700348cdf427bcab28b1fe029860a6c054b5f3f4178fa85de9a5e072f`  
		Last Modified: Tue, 08 Dec 2026 22:04:38 GMT  
		Size: 12.5 MB (12487422 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
