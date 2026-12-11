## `traefik:salers-windowsservercore-ltsc2025`

```console
$ docker pull traefik@sha256:8418d4daa787c8abde97ea4e88b50732dfb030f12dd7d76313cacee795af27ea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34034; amd64

### `traefik:salers-windowsservercore-ltsc2025` - windows version 10.0.26100.34034; amd64

```console
$ docker pull traefik@sha256:4ed720a1a5b0f3ec58b0c38afd76b793b46c507c6da41e1e781b5fbcac15a91d
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2479381971 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f5ef399b63f89f86b6ce08a9a66734e7768d1fc0bff72a098390eb5ed013c8a`
-	Entrypoint: `["\/traefik"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 09 Dec 2026 20:38:12 GMT
RUN Install update 10.0.26100.34034
# Fri, 11 Dec 2026 00:35:23 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 00:35:40 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/traefik/traefik/releases/download/v3.8.2/traefik_v3.8.2_windows_amd64.zip"         -OutFile "/traefik.zip";     Expand-Archive -Path "/traefik.zip" -DestinationPath "/" -Force;     Remove-Item "/traefik.zip" -Force
# Fri, 11 Dec 2026 00:35:41 GMT
EXPOSE 80
# Fri, 11 Dec 2026 00:35:42 GMT
ENTRYPOINT ["/traefik"]
# Fri, 11 Dec 2026 00:35:43 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.8.2 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:edc204472aacddbdc4a2e77dbb73d4231d4b959071770ba157676edba62b6bc7`  
		Last Modified: Fri, 11 Dec 2026 00:35:48 GMT  
		Size: 1.3 KB (1317 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2b4051f01aa03c58ed5107e96772f6c1d9c9843307f6617240503ac9d37759bb`  
		Last Modified: Fri, 11 Dec 2026 00:35:55 GMT  
		Size: 61.5 MB (61507641 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3c2ba22a348f988188deb62930dd15ac12382877d26b563a98806c799ab70b01`  
		Last Modified: Fri, 11 Dec 2026 00:35:48 GMT  
		Size: 1.3 KB (1288 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6dc3a93a13322b5af44235e2774a6a4c4cf52e3f58f6c28a36d1d2c5e015c12b`  
		Last Modified: Fri, 11 Dec 2026 00:35:47 GMT  
		Size: 1.3 KB (1259 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8d9a30c2b240b16a4b36da36341aea0d48acd1eaddedfa5af147e70972e3e3fc`  
		Last Modified: Fri, 11 Dec 2026 00:35:48 GMT  
		Size: 1.3 KB (1258 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
