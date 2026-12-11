## `golang:1-nanoserver`

```console
$ docker pull golang@sha256:650e421372593108a2b2fe469da49d30f9af3936505138e1be78de585783e06d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34034; amd64
	-	windows version 10.0.20348.6019; amd64

### `golang:1-nanoserver` - windows version 10.0.26100.34034; amd64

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

### `golang:1-nanoserver` - windows version 10.0.20348.6019; amd64

```console
$ docker pull golang@sha256:b56fc3d95d881880a0e41a1bab9b0dfd84c5b72a3a9fd5d4afd409eaaf4b5ba6
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **200.1 MB (200103255 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c216222092e5274a61d55d6b4a38f45abed41c46339584dfdf7d2ef8be6ac53e`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/S","\/C"]`

```dockerfile
# Wed, 09 Dec 2026 16:15:48 GMT
RUN Apply image 10.0.20348.6019
# Fri, 11 Dec 2026 01:33:26 GMT
SHELL [cmd /S /C]
# Fri, 11 Dec 2026 01:33:27 GMT
ENV GOPATH=C:\go
# Fri, 11 Dec 2026 01:33:27 GMT
USER ContainerAdministrator
# Fri, 11 Dec 2026 01:33:29 GMT
RUN setx /m PATH "%GOPATH%\bin;C:\Program Files\Go\bin;%PATH%"
# Fri, 11 Dec 2026 01:33:29 GMT
USER ContainerUser
# Fri, 11 Dec 2026 01:33:30 GMT
ENV GOLANG_VERSION=1.27.5
# Fri, 11 Dec 2026 01:34:30 GMT
COPY dir:d9ca626ddea26682b11fc506c6ff56233446969eb1ecfee8f3b15e10f46dfe5f in C:\Program Files\Go 
# Fri, 11 Dec 2026 01:34:32 GMT
RUN go version
# Fri, 11 Dec 2026 01:34:33 GMT
WORKDIR C:\go
```

-	Layers:
	-	`sha256:19d474e8e07a14abf46c7d65a8961be5526ae676cfbb43ebf0ac2c3c71b7a3f9`  
		Last Modified: Fri, 11 Dec 2026 00:33:55 GMT  
		Size: 126.7 MB (126655052 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a1cc18d4587b7de6d68b7e984fff2f04bf6c943a264110b97867cf1a668a34f7`  
		Last Modified: Fri, 11 Dec 2026 01:34:44 GMT  
		Size: 1.0 KB (1037 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b988c467f405047fc3ba781f9567a902ed1b97071f229c45844dcda6d78aacdd`  
		Last Modified: Fri, 11 Dec 2026 01:34:43 GMT  
		Size: 1.1 KB (1070 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a91cccf2176fee08232a79f85b1cba25d52f84b9b91f22726d466121d3858e31`  
		Last Modified: Fri, 11 Dec 2026 01:34:43 GMT  
		Size: 1.1 KB (1074 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bb424c44e990c52c4b6d8e59ac3113282c47ff9b9f57a9cf1ce72a86568f866c`  
		Last Modified: Fri, 11 Dec 2026 01:34:43 GMT  
		Size: 77.2 KB (77208 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6a02ef77d902e896d953f6d8c43c0f7c1dd870094545d740bc57f1021aec685f`  
		Last Modified: Fri, 11 Dec 2026 01:34:42 GMT  
		Size: 1.0 KB (1042 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5ed4b857520da17fca63c216e6d53945e3710eee339529767ed93a71c3aba9f2`  
		Last Modified: Fri, 11 Dec 2026 01:34:42 GMT  
		Size: 1.1 KB (1072 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5ab3cedd92569892dfba389fc14c146245a79ad9bfc3d2b855fd9882f7331cb8`  
		Last Modified: Fri, 11 Dec 2026 01:34:53 GMT  
		Size: 73.3 MB (73276648 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:49e2c37835491b8350d8200d3472ba556110150907d3340fc988f33113aea88e`  
		Last Modified: Fri, 11 Dec 2026 01:34:42 GMT  
		Size: 87.8 KB (87781 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cbf432ce538e1da80bc493e1958eb569ea5fb54cc50041ec685139a80a8afc99`  
		Last Modified: Fri, 11 Dec 2026 01:34:42 GMT  
		Size: 1.3 KB (1271 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
