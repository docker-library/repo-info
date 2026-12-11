## `golang:1-nanoserver-ltsc2022`

```console
$ docker pull golang@sha256:7fd876e3f5933c82bec97165461fd3ce851bd428c0839cf8ba92277cd03c8adf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `golang:1-nanoserver-ltsc2022` - windows version 10.0.20348.6019; amd64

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
