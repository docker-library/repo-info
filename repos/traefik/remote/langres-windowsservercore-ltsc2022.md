## `traefik:langres-windowsservercore-ltsc2022`

```console
$ docker pull traefik@sha256:c3cd2d23ab8a6ed2c33facca89b273d1e7b036807283de5dae1116eba4d8832d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.5873; amd64

### `traefik:langres-windowsservercore-ltsc2022` - windows version 10.0.20348.5873; amd64

```console
$ docker pull traefik@sha256:c2d107fe02871bc38e78bbec86bb3b5df7eba739cdd817d06e39c15464d7fde5
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2298415586 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a02956fee7e9922cfa620fe3966b0157a260b5792cbad5c2783bdb9697af558`
-	Entrypoint: `["\/traefik"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Thu, 12 Nov 2026 02:40:01 GMT
RUN Install update 10.0.20348.5873
# Mon, 07 Dec 2026 19:42:45 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Mon, 07 Dec 2026 19:44:25 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/traefik/traefik/releases/download/v3.7.21/traefik_v3.7.21_windows_amd64.zip"         -OutFile "/traefik.zip";     Expand-Archive -Path "/traefik.zip" -DestinationPath "/" -Force;     Remove-Item "/traefik.zip" -Force
# Mon, 07 Dec 2026 19:44:26 GMT
EXPOSE 80
# Mon, 07 Dec 2026 19:44:27 GMT
ENTRYPOINT ["/traefik"]
# Mon, 07 Dec 2026 19:44:28 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.7.21 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:7a35675896d89fcd96442cd7b0f8f0b4a536092557f9c6fc81a886ba7abea7af`  
		Last Modified: Mon, 07 Dec 2026 19:44:42 GMT  
		Size: 1.3 KB (1312 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:76ee3eb699f6ca1ec6e7d201df9650b092f84a87eba50a6e10f5f80e59cac59d`  
		Last Modified: Mon, 07 Dec 2026 19:45:18 GMT  
		Size: 52.3 MB (52319670 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:27521f918cd3f34a1dd95e087d656f588cdf38811947010423b15b5dc6abf0f4`  
		Last Modified: Mon, 07 Dec 2026 19:44:42 GMT  
		Size: 1.3 KB (1316 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:63072eab104bfb1cb7a2d6b46c0fe3d582ce4285bf1fdd801013bcef6a9ee85a`  
		Last Modified: Mon, 07 Dec 2026 19:44:42 GMT  
		Size: 1.3 KB (1321 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d1116250b37f11cd475e0a0010727ea4b7da470aa3527a1a86c286f8db13a844`  
		Last Modified: Mon, 07 Dec 2026 19:44:42 GMT  
		Size: 1.3 KB (1289 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
