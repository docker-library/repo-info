## `golang:1-nanoserver-ltsc2025`

```console
$ docker pull golang@sha256:8afbb21e582dceafbe17283e19e5f056152c043189f8a03e6ef4f88576788e51
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34034; amd64

### `golang:1-nanoserver-ltsc2025` - windows version 10.0.26100.34034; amd64

```console
$ docker pull golang@sha256:70cb4aa3b9b19ca3ef330909707f6c59df11ac75c2214f24df5fe9ac2f324ee2
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.9 MB (273930319 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c775cd0b0091da13592dd4f37300849cb1532b435d9a00c117792c7920ef0cd2`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/S","\/C"]`

```dockerfile
# Wed, 09 Dec 2026 20:17:49 GMT
RUN Apply image 10.0.26100.34034
# Fri, 11 Dec 2026 01:39:14 GMT
SHELL [cmd /S /C]
# Fri, 11 Dec 2026 01:39:14 GMT
ENV GOPATH=C:\go
# Fri, 11 Dec 2026 01:39:15 GMT
USER ContainerAdministrator
# Fri, 11 Dec 2026 01:39:17 GMT
RUN setx /m PATH "%GOPATH%\bin;C:\Program Files\Go\bin;%PATH%"
# Fri, 11 Dec 2026 01:39:17 GMT
USER ContainerUser
# Fri, 11 Dec 2026 01:39:18 GMT
ENV GOLANG_VERSION=1.27.5
# Fri, 11 Dec 2026 01:40:31 GMT
COPY dir:d9ca626ddea26682b11fc506c6ff56233446969eb1ecfee8f3b15e10f46dfe5f in C:\Program Files\Go 
# Fri, 11 Dec 2026 01:40:33 GMT
RUN go version
# Fri, 11 Dec 2026 01:40:34 GMT
WORKDIR C:\go
```

-	Layers:
	-	`sha256:c3a87e995b04a1c9a14d50d9ca3dad05d570e0f645c39141879cf0b2dd38c868`  
		Last Modified: Thu, 10 Dec 2026 19:05:24 GMT  
		Size: 200.5 MB (200494499 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2c6bfbf70c8249140e07e67defc0219bb3ebb7932736a9f8f17cc05daa7e946e`  
		Last Modified: Fri, 11 Dec 2026 01:40:45 GMT  
		Size: 1.0 KB (1006 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b17084b585c600f8b1ce8ca5b99a535dcc816a64e50da08da46edbf25fe7cc7c`  
		Last Modified: Fri, 11 Dec 2026 01:40:45 GMT  
		Size: 1.1 KB (1051 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9d66bcbde0f4c16b2ab76295e73cc2d95fa8ffdc7b709a4ce1553c3a9cbfc159`  
		Last Modified: Fri, 11 Dec 2026 01:40:45 GMT  
		Size: 1.0 KB (1010 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4a43b79323eb4cc490fc77328f27262d5c6161e216e9672eaa821b70776d8a3a`  
		Last Modified: Fri, 11 Dec 2026 01:40:45 GMT  
		Size: 72.0 KB (72024 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:96c0f1742ad3b774a778b91f567e960e9aded2475139b6300027c527cbd1a51a`  
		Last Modified: Fri, 11 Dec 2026 01:40:43 GMT  
		Size: 1.0 KB (1006 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:56f96b94e1b4bca0acc7c9ae0134571bc73d4a82239b5a2dc15f4c5a36c50cd0`  
		Last Modified: Fri, 11 Dec 2026 01:40:43 GMT  
		Size: 1.0 KB (1010 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:eb833f802c6cff99fbb523b0fa3f94ad2a763fce090f8c15ab5b481bbcdfb03f`  
		Last Modified: Fri, 11 Dec 2026 01:40:54 GMT  
		Size: 73.3 MB (73278601 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:dfca3ee83dd3264963d1d259d8f049e32b79cdece51408ab6b116efb84bb9c36`  
		Last Modified: Fri, 11 Dec 2026 01:40:43 GMT  
		Size: 78.9 KB (78857 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b30575f56b84386c69e029b450ca60a08ee073d2df225881cbc68077f548c8bd`  
		Last Modified: Fri, 11 Dec 2026 01:40:43 GMT  
		Size: 1.3 KB (1255 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
