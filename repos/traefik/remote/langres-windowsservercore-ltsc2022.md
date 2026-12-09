## `traefik:langres-windowsservercore-ltsc2022`

```console
$ docker pull traefik@sha256:72f246df791c2973b617d2d47d48b26323b5f78d193c326567170f16fe5d2440
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6016; amd64

### `traefik:langres-windowsservercore-ltsc2022` - windows version 10.0.20348.6016; amd64

```console
$ docker pull traefik@sha256:5e17106ff003eeb67468f4bbc086600ff0be5dcf7f72ce1d92c8bd8e59feb4f8
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2313593305 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1253ef16f7f2b26bbcf7335f97bf6224a17c0975fdfe9f1aee5551a60aee701b`
-	Entrypoint: `["\/traefik"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Mon, 07 Dec 2026 01:50:05 GMT
RUN Install update 10.0.20348.6016
# Tue, 08 Dec 2026 22:03:41 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 22:11:41 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/traefik/traefik/releases/download/v3.7.21/traefik_v3.7.21_windows_amd64.zip"         -OutFile "/traefik.zip";     Expand-Archive -Path "/traefik.zip" -DestinationPath "/" -Force;     Remove-Item "/traefik.zip" -Force
# Tue, 08 Dec 2026 22:11:43 GMT
EXPOSE 80
# Tue, 08 Dec 2026 22:11:43 GMT
ENTRYPOINT ["/traefik"]
# Tue, 08 Dec 2026 22:11:44 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.7.21 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:dea3fcdc66f7e61af0aff390b02fe3f0e2281fc9e91c62028b94aaac0d2d99cf`  
		Last Modified: Tue, 08 Dec 2026 22:11:54 GMT  
		Size: 52.3 MB (52309995 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d704b2c086e186c8572d2544d54f1d2668b5a0a04946ff7954aceb8708a71080`  
		Last Modified: Tue, 08 Dec 2026 22:11:48 GMT  
		Size: 1.3 KB (1322 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e2a5b6e0870f1150090c96d2feabb96a3e1e0f4837998957d66c880b00688e48`  
		Last Modified: Tue, 08 Dec 2026 22:11:48 GMT  
		Size: 1.3 KB (1295 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0f7f48a6ab6a361a97ab5b60cbdc6749b842891d004b8aa25e629b259605cff8`  
		Last Modified: Tue, 08 Dec 2026 22:11:48 GMT  
		Size: 1.3 KB (1328 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
