## `traefik:salers-windowsservercore-ltsc2022`

```console
$ docker pull traefik@sha256:5ee18d8149120905dfa59b72feeaed28566ef0dd1978410fdbff7b2ae904e15d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `traefik:salers-windowsservercore-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull traefik@sha256:677638119dc2947b506eb011d56efdc86aa57cdd00a44856729f0a0dd8747358
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2322863233 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:317bb881e028f8deb4b5b6a13f33118253089d255466bc1c52d0844a4e1dbf7a`
-	Entrypoint: `["\/traefik"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Fri, 11 Dec 2026 00:36:26 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 00:51:32 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/traefik/traefik/releases/download/v3.8.2/traefik_v3.8.2_windows_amd64.zip"         -OutFile "/traefik.zip";     Expand-Archive -Path "/traefik.zip" -DestinationPath "/" -Force;     Remove-Item "/traefik.zip" -Force
# Fri, 11 Dec 2026 00:51:34 GMT
EXPOSE 80
# Fri, 11 Dec 2026 00:51:35 GMT
ENTRYPOINT ["/traefik"]
# Fri, 11 Dec 2026 00:51:36 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.8.2 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:b6ceaf2e713f8a49d81aba527b9c749d072f005530b8c79a5b7baf4d489be805`  
		Last Modified: Fri, 11 Dec 2026 00:40:52 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:96daaf88135e6bb8bf986e0ac24e56eb9c82abdaa203e5e7d1756d5b92722b42`  
		Last Modified: Fri, 11 Dec 2026 00:52:32 GMT  
		Size: 61.5 MB (61495088 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8953a1441bd8f2cf214a284152d6afe301969987bf751b319a4957310489ec18`  
		Last Modified: Fri, 11 Dec 2026 00:51:44 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:977bbfd6a3d91721cdcccee463788a447f6eb273359b499251a4f1f9712bcca3`  
		Last Modified: Fri, 11 Dec 2026 00:51:44 GMT  
		Size: 1.3 KB (1322 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f4052407aae4bec0547b6f5ec2687ca8ed45b497657d0ad0ffc5502386617281`  
		Last Modified: Fri, 11 Dec 2026 00:51:44 GMT  
		Size: 1.3 KB (1321 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
