## `golang:1-nanoserver`

```console
$ docker pull golang@sha256:3b3e9710814aab061bae0dc2f788a48e9b9b505a00826d70d5be929daa74a43a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34029; amd64
	-	windows version 10.0.20348.6016; amd64

### `golang:1-nanoserver` - windows version 10.0.26100.34029; amd64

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

### `golang:1-nanoserver` - windows version 10.0.20348.6016; amd64

```console
$ docker pull golang@sha256:8175a5abd76943c48622ec927cbb8c2c91bb512537ad46b4aa32a71cf2712152
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **200.1 MB (200098459 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:93c68ba11e0180152979ff914a4b647eae6116024b18753413b940ccad10a6f5`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/S","\/C"]`

```dockerfile
# Mon, 07 Dec 2026 01:29:53 GMT
RUN Apply image 10.0.20348.6016
# Tue, 08 Dec 2026 23:16:32 GMT
SHELL [cmd /S /C]
# Tue, 08 Dec 2026 23:16:33 GMT
ENV GOPATH=C:\go
# Tue, 08 Dec 2026 23:16:34 GMT
USER ContainerAdministrator
# Tue, 08 Dec 2026 23:16:36 GMT
RUN setx /m PATH "%GOPATH%\bin;C:\Program Files\Go\bin;%PATH%"
# Tue, 08 Dec 2026 23:16:37 GMT
USER ContainerUser
# Tue, 08 Dec 2026 23:16:38 GMT
ENV GOLANG_VERSION=1.27.5
# Tue, 08 Dec 2026 23:18:21 GMT
COPY dir:d9ca626ddea26682b11fc506c6ff56233446969eb1ecfee8f3b15e10f46dfe5f in C:\Program Files\Go 
# Tue, 08 Dec 2026 23:18:23 GMT
RUN go version
# Tue, 08 Dec 2026 23:18:24 GMT
WORKDIR C:\go
```

-	Layers:
	-	`sha256:c30dc64c2e3bd5f7d413ae35842a94874dfe4ed5ed13e786d272e29666bba899`  
		Last Modified: Tue, 08 Dec 2026 19:05:37 GMT  
		Size: 126.7 MB (126656363 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4675074e0a67d82faa67fd5d7591a5336db5eecfc62c437741b66b9adef4dd6a`  
		Last Modified: Tue, 08 Dec 2026 23:18:34 GMT  
		Size: 1.1 KB (1073 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bbf220af54ee4903f82c32d3af8a15bf54c1c3622c70fd666e193e72df6e2943`  
		Last Modified: Tue, 08 Dec 2026 23:18:34 GMT  
		Size: 1.0 KB (1046 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e0bcc41e803d840c92d9dc9f04dd0ce7304e392fd38b19a9a49a0900b63a3b7b`  
		Last Modified: Tue, 08 Dec 2026 23:18:34 GMT  
		Size: 1.0 KB (1045 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:79e817ee903525c0a993d028de489820c199785a6d798e3cbe49e6d275e678d0`  
		Last Modified: Tue, 08 Dec 2026 23:18:34 GMT  
		Size: 77.9 KB (77909 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3cfb763132bbc0a55c53bdbb07ded5b996221e72d6835cc3dfdb164774f09932`  
		Last Modified: Tue, 08 Dec 2026 23:18:33 GMT  
		Size: 1.1 KB (1068 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5d97d9ccbd762d47a41642a18f53d12c6bce976fe9894fc4bacde4070fe75f32`  
		Last Modified: Tue, 08 Dec 2026 23:18:33 GMT  
		Size: 1.0 KB (1044 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ff51b4a46854f47fa5fbad3cd0b05e31dc18f9e8d97d0e92e75b516b5c15b488`  
		Last Modified: Tue, 08 Dec 2026 23:18:43 GMT  
		Size: 73.3 MB (73272115 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9e8db8e21be1514c4425c4a948c2d21d1f1db40a35f0ad704f0e78fd301154dd`  
		Last Modified: Tue, 08 Dec 2026 23:18:33 GMT  
		Size: 85.5 KB (85507 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:160a7604c87f990d5f60a21933942b4c9a7eee6bbd0747baeb546cf959065358`  
		Last Modified: Tue, 08 Dec 2026 23:18:33 GMT  
		Size: 1.3 KB (1289 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
