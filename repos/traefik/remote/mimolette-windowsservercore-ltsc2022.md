## `traefik:mimolette-windowsservercore-ltsc2022`

```console
$ docker pull traefik@sha256:f198c0703568ac54a100b2d002e8622730534508497e31b4a2198fd6e4668948
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.5873; amd64

### `traefik:mimolette-windowsservercore-ltsc2022` - windows version 10.0.20348.5873; amd64

```console
$ docker pull traefik@sha256:978024a34482840d667d158b2c672d4b7ac0ff660ac448238fcd0cd1c61c23a3
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2297435278 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf1c44ca484fb9510b7219ec9298d15f3079e82d7709ae716fe3ffc624edad6b`
-	Entrypoint: `["\/traefik"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Thu, 12 Nov 2026 02:40:01 GMT
RUN Install update 10.0.20348.5873
# Mon, 07 Dec 2026 19:50:14 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Mon, 07 Dec 2026 19:51:41 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/traefik/traefik/releases/download/v2.11.65/traefik_v2.11.65_windows_amd64.zip"         -OutFile "/traefik.zip";     Expand-Archive -Path "/traefik.zip" -DestinationPath "/" -Force;     Remove-Item "/traefik.zip" -Force
# Mon, 07 Dec 2026 19:51:42 GMT
EXPOSE 80
# Mon, 07 Dec 2026 19:51:44 GMT
ENTRYPOINT ["/traefik"]
# Mon, 07 Dec 2026 19:51:46 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v2.11.65 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:f58eecced95d275e482a42d7d463528feb17eba2685c49b98cc831ec66f6475e`  
		Last Modified: Mon, 07 Dec 2026 19:51:57 GMT  
		Size: 1.3 KB (1333 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:381c8aab0d63dde34d2a6e0e4e3ac052068b0cd7c37b66de6b1913b53d102a3b`  
		Last Modified: Mon, 07 Dec 2026 19:52:32 GMT  
		Size: 51.3 MB (51339327 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e8653dc00d8a5b573416584c75794261f41579d8af2e4ba6d07e7ac739dc263a`  
		Last Modified: Mon, 07 Dec 2026 19:51:57 GMT  
		Size: 1.3 KB (1332 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c4b51a2925b05a5f59701ea2ca3d890e5ca2a71ddf4b854ebddf94328a56e845`  
		Last Modified: Mon, 07 Dec 2026 19:51:57 GMT  
		Size: 1.3 KB (1318 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3c9e46be6597ca5bff2ff3efee6c5448ce088f3e10adb2f4f7ce15d701f41a0a`  
		Last Modified: Mon, 07 Dec 2026 19:51:57 GMT  
		Size: 1.3 KB (1290 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
