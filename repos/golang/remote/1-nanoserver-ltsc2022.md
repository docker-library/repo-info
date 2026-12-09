## `golang:1-nanoserver-ltsc2022`

```console
$ docker pull golang@sha256:eee99907f6255cf7d0c6c99151e0ec77109ccaaa49a4a4514d0dfcd8b7fdd580
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6016; amd64

### `golang:1-nanoserver-ltsc2022` - windows version 10.0.20348.6016; amd64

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
