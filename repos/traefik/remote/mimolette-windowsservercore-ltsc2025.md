## `traefik:mimolette-windowsservercore-ltsc2025`

```console
$ docker pull traefik@sha256:8483e64a555d169e88bd703330d678451257bab82f44bccc2eed1ee0493eba75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.33828; amd64

### `traefik:mimolette-windowsservercore-ltsc2025` - windows version 10.0.26100.33828; amd64

```console
$ docker pull traefik@sha256:54adf516556f33e8bc81eecef7c541bd72884eced5e0b0dde6dd7f55dbe478bd
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2458439127 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ccb8a1498482dda312187ed127fd13d21f68afa2845c63dbd55fd1cefb20b299`
-	Entrypoint: `["\/traefik"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 11 Nov 2026 23:09:50 GMT
RUN Install update 10.0.26100.33828
# Mon, 07 Dec 2026 19:49:25 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Mon, 07 Dec 2026 19:50:54 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/traefik/traefik/releases/download/v2.11.65/traefik_v2.11.65_windows_amd64.zip"         -OutFile "/traefik.zip";     Expand-Archive -Path "/traefik.zip" -DestinationPath "/" -Force;     Remove-Item "/traefik.zip" -Force
# Mon, 07 Dec 2026 19:50:55 GMT
EXPOSE 80
# Mon, 07 Dec 2026 19:50:56 GMT
ENTRYPOINT ["/traefik"]
# Mon, 07 Dec 2026 19:50:57 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v2.11.65 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:f883beff8bac69e3505b57936ef22aa670ea60bf477b2df5d0858d77e92ea557`  
		Last Modified: Mon, 07 Dec 2026 19:51:07 GMT  
		Size: 1.3 KB (1286 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b77bd6a84d6119e9f95650f9e66a04301e53d3efcb9ff80f3157c4aad216b72a`  
		Last Modified: Mon, 07 Dec 2026 19:51:14 GMT  
		Size: 51.4 MB (51366257 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:451e94cabccff63ef6c71822950cd2b8b46e705be8ca3b0f032cd6b14ad1fcda`  
		Last Modified: Mon, 07 Dec 2026 19:51:07 GMT  
		Size: 1.3 KB (1281 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b1dc5f5911f6533767e5fe0de5722a0deb2dfcbc5318587a17bb6b3d620ac6bf`  
		Last Modified: Mon, 07 Dec 2026 19:51:08 GMT  
		Size: 1.3 KB (1299 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7201b87d3e5d1ac2f726b0e77f092107b3c5a3f1e78b944f4eeb9a9d113c1026`  
		Last Modified: Mon, 07 Dec 2026 19:51:08 GMT  
		Size: 1.3 KB (1284 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
