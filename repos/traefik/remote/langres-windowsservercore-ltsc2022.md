## `traefik:langres-windowsservercore-ltsc2022`

```console
$ docker pull traefik@sha256:267532c191704ccac12f772adcaa66f06ca8d637362bc1e33ea4e35a85fb23a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `traefik:langres-windowsservercore-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull traefik@sha256:bb0cdae6239ae3b0416159fd71654b0ab21f587a3db9247f31a2cd9fb3aeaff1
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2313832839 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4fa2d44426cc670625e842141e1d89c968ae86e3109503a5dfefdc8383693989`
-	Entrypoint: `["\/traefik"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Thu, 17 Dec 2026 19:52:33 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Thu, 17 Dec 2026 19:53:46 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/traefik/traefik/releases/download/v3.7.23/traefik_v3.7.23_windows_amd64.zip"         -OutFile "/traefik.zip";     Expand-Archive -Path "/traefik.zip" -DestinationPath "/" -Force;     Remove-Item "/traefik.zip" -Force
# Thu, 17 Dec 2026 19:53:47 GMT
EXPOSE 80
# Thu, 17 Dec 2026 19:53:48 GMT
ENTRYPOINT ["/traefik"]
# Thu, 17 Dec 2026 19:53:49 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.7.23 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:0a2822e9215206753f6cd48dd28fd96bc73c8570559927d050c773f8637a420c`  
		Last Modified: Thu, 17 Dec 2026 19:54:00 GMT  
		Size: 1.3 KB (1317 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:616efc3b2b208d073ab01782158f464d5182f2a6baefb2562c9bd8b4cb7ac431`  
		Last Modified: Thu, 17 Dec 2026 19:54:25 GMT  
		Size: 52.5 MB (52464727 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cafc7e9302949623cc0c275eab61badf5d987befd3031e4fb88ad5cad169cbc8`  
		Last Modified: Thu, 17 Dec 2026 19:54:00 GMT  
		Size: 1.3 KB (1291 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1c8eb35be4099a9509f1d95bb56243352164a7553686fa273efffcd6cc4814a8`  
		Last Modified: Thu, 17 Dec 2026 19:54:00 GMT  
		Size: 1.3 KB (1325 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:db6b0e07922ef5bbf757618333ef5a9eb3e88fa4d561e31ed0a97c95c78d75db`  
		Last Modified: Thu, 17 Dec 2026 19:54:00 GMT  
		Size: 1.3 KB (1288 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
