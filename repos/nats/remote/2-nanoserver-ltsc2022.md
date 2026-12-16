## `nats:2-nanoserver-ltsc2022`

```console
$ docker pull nats@sha256:803f7415850c2ef081a99e0008ae6fcbfda2294697bc7c72bd173ea2351fcfa8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `nats:2-nanoserver-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull nats@sha256:24da102d8a2819404cca679eada8bd1ea759333d5eec6068b3748588cc7a6739
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **134.5 MB (134465090 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3556c379d6d3e52b44c5ba5dddfe1c020dd8dd4351b426cdcf52c460e1c9e0f3`
-	Entrypoint: `["C:\\nats-server.exe"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 09 Dec 2026 16:15:48 GMT
RUN Apply image 10.0.20348.6019
# Tue, 15 Dec 2026 22:10:06 GMT
RUN cmd /S /C #(nop)  ENV NATS_DOCKERIZED=1
# Tue, 15 Dec 2026 22:10:11 GMT
RUN cmd /S /C #(nop) COPY file:78007fd32cc3ed7e1483b917cf15cc8e5b69db4ff71977552d3189e4e08b8add in C:\nats-server.exe 
# Tue, 15 Dec 2026 22:10:12 GMT
RUN cmd /S /C #(nop) COPY file:955816fff9b6400a43d9954c1d8f3dc8ab654bfbdf5936157955e3e678752b7b in C:\nats-server.conf 
# Tue, 15 Dec 2026 22:10:12 GMT
RUN cmd /S /C #(nop)  EXPOSE 4222 6222 8222
# Tue, 15 Dec 2026 22:10:13 GMT
RUN cmd /S /C #(nop)  ENTRYPOINT ["C:\\nats-server.exe"]
# Tue, 15 Dec 2026 22:10:13 GMT
RUN cmd /S /C #(nop)  CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:19d474e8e07a14abf46c7d65a8961be5526ae676cfbb43ebf0ac2c3c71b7a3f9`  
		Last Modified: Fri, 11 Dec 2026 00:33:55 GMT  
		Size: 126.7 MB (126655052 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ecb5ce005c685444902d10ad6f2c38c30244de61a3b68738c350e3b0aca44fdf`  
		Last Modified: Tue, 15 Dec 2026 22:10:19 GMT  
		Size: 1.0 KB (1045 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d0b8ed03384d7959788e849fe408d8bab337f710610f5f7f04a0f7891099e6d6`  
		Last Modified: Tue, 15 Dec 2026 22:10:20 GMT  
		Size: 7.8 MB (7804084 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:aae808ddd317021a36a8458f61f675ec96de2aaa9040ab340991bba176fe5912`  
		Last Modified: Tue, 15 Dec 2026 22:10:18 GMT  
		Size: 1.7 KB (1717 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:be981a20f58e20a99f9380736c1ffe2dca53f1d5f7b64f9e6efa45b335261cd6`  
		Last Modified: Tue, 15 Dec 2026 22:10:18 GMT  
		Size: 1.0 KB (1041 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:471dabb133f574ccd2590b5b4d393b1a60381d2fe8a379a79a9624a04f38ccbc`  
		Last Modified: Tue, 15 Dec 2026 22:10:18 GMT  
		Size: 1.1 KB (1067 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b65977e04ab20cc3f059f921db0a5ce1e1ae4d6976ec9461dfdad4462b11b220`  
		Last Modified: Tue, 15 Dec 2026 22:10:18 GMT  
		Size: 1.1 KB (1084 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
