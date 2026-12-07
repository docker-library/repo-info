## `traefik:langres-windowsservercore-ltsc2025`

```console
$ docker pull traefik@sha256:47c204b9a8fc21fe46b399cf1f64ef450a0deac514ee616cc9c4e74d3b6ef596
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.33828; amd64

### `traefik:langres-windowsservercore-ltsc2025` - windows version 10.0.26100.33828; amd64

```console
$ docker pull traefik@sha256:c5a3828104a0696ebb69cee7508e8ed73608277d5c65f52df17d665dfb065998
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2459412255 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ec80bcba60112b5697be74f46620fde810a5defb2c00688bb09974d5b022e2ff`
-	Entrypoint: `["\/traefik"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 11 Nov 2026 23:09:50 GMT
RUN Install update 10.0.26100.33828
# Mon, 07 Dec 2026 19:42:00 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Mon, 07 Dec 2026 19:43:59 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/traefik/traefik/releases/download/v3.7.21/traefik_v3.7.21_windows_amd64.zip"         -OutFile "/traefik.zip";     Expand-Archive -Path "/traefik.zip" -DestinationPath "/" -Force;     Remove-Item "/traefik.zip" -Force
# Mon, 07 Dec 2026 19:44:00 GMT
EXPOSE 80
# Mon, 07 Dec 2026 19:44:01 GMT
ENTRYPOINT ["/traefik"]
# Mon, 07 Dec 2026 19:44:02 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.7.21 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:436cf40e5ad866ead9483e28aee9cb371eb2dbb66fbb076d39ebb189e4de6269`  
		Last Modified: Mon, 07 Dec 2026 19:44:16 GMT  
		Size: 1.3 KB (1282 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:40d2d9264dfb7ce8d5cc08ec4378e974b057462114748bddb267954c785a02d8`  
		Last Modified: Mon, 07 Dec 2026 19:44:23 GMT  
		Size: 52.3 MB (52339408 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c05584588a39b6e456f68ea68d06e8e68b31096038bc14cbbc71e8c9329f6827`  
		Last Modified: Mon, 07 Dec 2026 19:44:16 GMT  
		Size: 1.3 KB (1258 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f05f6d8e8b683d8ff237b183405cadf86e961f8745c8493e40d3af66a277f969`  
		Last Modified: Mon, 07 Dec 2026 19:44:16 GMT  
		Size: 1.3 KB (1296 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3ce08e0e5309d1876f554e3626dc2d5997239fd13a45d418c627549b53c2234f`  
		Last Modified: Mon, 07 Dec 2026 19:44:16 GMT  
		Size: 1.3 KB (1291 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
