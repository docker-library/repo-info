## `traefik:salers-windowsservercore-ltsc2022`

```console
$ docker pull traefik@sha256:10acbb60af4fa4b67a70f13187da875754aa56710d123f5a08aeda7684298f02
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.5873; amd64

### `traefik:salers-windowsservercore-ltsc2022` - windows version 10.0.20348.5873; amd64

```console
$ docker pull traefik@sha256:5ba740f7b1044979d2ab4ff50a47d1227d9b72832fde047bfd1bde0fe86178cb
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2307302156 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:10a6a918fd03fdc54f435046fc273c250d3d11072e39d19cc2cf7ac65053b87f`
-	Entrypoint: `["\/traefik"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Thu, 12 Nov 2026 02:40:01 GMT
RUN Install update 10.0.20348.5873
# Mon, 07 Dec 2026 19:40:58 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Mon, 07 Dec 2026 19:43:12 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/traefik/traefik/releases/download/v3.8.1/traefik_v3.8.1_windows_amd64.zip"         -OutFile "/traefik.zip";     Expand-Archive -Path "/traefik.zip" -DestinationPath "/" -Force;     Remove-Item "/traefik.zip" -Force
# Mon, 07 Dec 2026 19:43:13 GMT
EXPOSE 80
# Mon, 07 Dec 2026 19:43:15 GMT
ENTRYPOINT ["/traefik"]
# Mon, 07 Dec 2026 19:43:17 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.8.1 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:b595a6b87e76754223cf2cd3ca92826359d7e285bd469d4342f868591e51ab4e`  
		Last Modified: Mon, 07 Dec 2026 19:43:26 GMT  
		Size: 1.3 KB (1316 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7c376b4843a9bee240d9c8d91432c54dd07e9a2a99cb470261e7e958df69e02e`  
		Last Modified: Mon, 07 Dec 2026 19:44:19 GMT  
		Size: 61.2 MB (61206186 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9b284d6351bb6702f4ae4c67564a0bb7411e40e9a109577f7473cc182526d656`  
		Last Modified: Mon, 07 Dec 2026 19:43:26 GMT  
		Size: 1.3 KB (1321 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:58c2d1e0b06e2cc01a1049e8dfdeeefa3fc3692be5fa0a4244067bc9815f97ed`  
		Last Modified: Mon, 07 Dec 2026 19:43:26 GMT  
		Size: 1.3 KB (1327 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2a0e42954031753128ea9d84b045158165b1a10b0ba8f20005100537ee953541`  
		Last Modified: Mon, 07 Dec 2026 19:43:26 GMT  
		Size: 1.3 KB (1328 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
