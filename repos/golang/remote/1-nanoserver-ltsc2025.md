## `golang:1-nanoserver-ltsc2025`

```console
$ docker pull golang@sha256:8e6471d44ad142f0beb913951636cc21b123a11c2eeac6d33ac2595df0308b1c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34029; amd64

### `golang:1-nanoserver-ltsc2025` - windows version 10.0.26100.34029; amd64

```console
$ docker pull golang@sha256:63f5c4bf2caf17e741d31295d40219bbf06b6b1b9d844357ef74b44a69bc8113
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.9 MB (273915743 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f7fc536addc19451f580c7b9543b3cfc9ed5bef6dc7d718aceb078ee443b506f`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/S","\/C"]`

```dockerfile
# Sat, 05 Dec 2026 20:30:00 GMT
RUN Apply image 10.0.26100.34029
# Tue, 08 Dec 2026 23:15:30 GMT
SHELL [cmd /S /C]
# Tue, 08 Dec 2026 23:15:30 GMT
ENV GOPATH=C:\go
# Tue, 08 Dec 2026 23:15:31 GMT
USER ContainerAdministrator
# Tue, 08 Dec 2026 23:15:33 GMT
RUN setx /m PATH "%GOPATH%\bin;C:\Program Files\Go\bin;%PATH%"
# Tue, 08 Dec 2026 23:15:33 GMT
USER ContainerUser
# Tue, 08 Dec 2026 23:15:33 GMT
ENV GOLANG_VERSION=1.27.5
# Tue, 08 Dec 2026 23:16:50 GMT
COPY dir:d9ca626ddea26682b11fc506c6ff56233446969eb1ecfee8f3b15e10f46dfe5f in C:\Program Files\Go 
# Tue, 08 Dec 2026 23:16:53 GMT
RUN go version
# Tue, 08 Dec 2026 23:16:54 GMT
WORKDIR C:\go
```

-	Layers:
	-	`sha256:2f4bb0f36745013d9f150cc30c193fc12282f83c776d4dbbc6dbcab73a515e60`  
		Last Modified: Tue, 08 Dec 2026 19:05:45 GMT  
		Size: 200.5 MB (200480225 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ad486d9753de20305da51d070d6090c93f8c2a2ef2e2f2803c82bc3263e431bc`  
		Last Modified: Tue, 08 Dec 2026 23:17:00 GMT  
		Size: 1.0 KB (1035 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:265cc4a36e7b12da4478c807e2cddf34fc0e8b48a9b527b4a711295dd75861a5`  
		Last Modified: Tue, 08 Dec 2026 23:17:00 GMT  
		Size: 1.1 KB (1063 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:019ad015c5a104a9090269ace51fb3ea485e5150d75a15fe3042046ef1086bd7`  
		Last Modified: Tue, 08 Dec 2026 23:17:00 GMT  
		Size: 1.0 KB (1032 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f62e56774674ec5e384428b1547aed54645bdb5a8a74bc8541e2e7144011ae9a`  
		Last Modified: Tue, 08 Dec 2026 23:17:00 GMT  
		Size: 72.1 KB (72064 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3e12a77b5e084bd261992729f31f34e37756ccec477ef30fd5c52ac4b40977ac`  
		Last Modified: Tue, 08 Dec 2026 23:16:59 GMT  
		Size: 1.0 KB (1010 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7dc8fe0827af267f63dc6e4363a7b63cd5c8a38a897020e067f526ade423a143`  
		Last Modified: Tue, 08 Dec 2026 23:16:59 GMT  
		Size: 1.0 KB (1009 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:74b20031671139152716c8dc1a4f42cde50cce2f4efb46135e064d2286208a4a`  
		Last Modified: Tue, 08 Dec 2026 23:17:10 GMT  
		Size: 73.3 MB (73279949 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fa96bce8266ceb0c7de6697ca4b0cfebbcfc5ceba991f7aff3ab0ec056805211`  
		Last Modified: Tue, 08 Dec 2026 23:16:59 GMT  
		Size: 77.1 KB (77108 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f89e015c46abd54f6a6b64e7daf3e3b71a2423f83e3e20ec25101baaf35d2887`  
		Last Modified: Tue, 08 Dec 2026 23:16:59 GMT  
		Size: 1.2 KB (1248 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
