## `nats:latest`

```console
$ docker pull nats@sha256:c58f81476876aed0bd851c2374f00dd9379ac51569e1fade5f9c0787dc2f502e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 13
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v6
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown
	-	windows version 10.0.20348.6019; amd64

### `nats:latest` - linux; amd64

```console
$ docker pull nats@sha256:335c076aa65f676cfc8596834e149bc4ff40006f6d0b3ec9c9e30b2c877de366
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.6 MB (7590473 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eb9e84c5552cdf22b4eb9cef65fec2e1bc2d92be213df74237ddf478ecfb6192`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 20:44:31 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 20:44:31 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 20:44:31 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:44:31 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:44:31 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 20:44:31 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:1952f4c60b67342921bff10e35e3690f310bde84a55f7ab2c67bfcdf2f9e6c66`  
		Last Modified: Tue, 15 Dec 2026 14:49:35 GMT  
		Size: 7.6 MB (7589964 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d3ffc4e3bab06495deb01b12a23b4b5b77ec871010bd674b391f84e8be239c9`  
		Last Modified: Tue, 15 Dec 2026 20:44:36 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:latest` - unknown; unknown

```console
$ docker pull nats@sha256:075777a75133299afd690fa98df58b605efa3e6b72717a3a2a1f1cf28ab5b24f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.4 KB (10423 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:059202ed583a8a8c7e0f2ad39bbaae350e786c3324268f2e846f9075f4e856db`

```dockerfile
```

-	Layers:
	-	`sha256:faff4711634e1c6db71f4fc2bd7cf9c6ac966d8900e1e60a75da1f0e0c57ed4a`  
		Last Modified: Tue, 15 Dec 2026 20:44:36 GMT  
		Size: 10.4 KB (10423 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:latest` - linux; arm variant v6

```console
$ docker pull nats@sha256:b0e6966ecfee40842a97dc7fcb62a3d9a254544a9868e35f4c21195b406ec3a9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7328322 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9c753d18c7177e7dd46eca99e308a6459d8ef43bdd45e7e12ed58c580b2aa80`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 20:44:19 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 20:44:19 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 20:44:19 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:44:19 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:44:19 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 20:44:19 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:233c0d3510231d7c1cb4badd6f895b116cae492ea3246869d1c891d0840a9010`  
		Last Modified: Tue, 15 Dec 2026 14:49:31 GMT  
		Size: 7.3 MB (7327815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45b459f4516a6b38d930fa91e9a3e3cc2f4bb53ff41871d8c270bf13eca3609d`  
		Last Modified: Tue, 15 Dec 2026 20:44:23 GMT  
		Size: 507.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:latest` - unknown; unknown

```console
$ docker pull nats@sha256:f9bf6bc7b703974f6aefe3778668dd7510f37046b4a48fcdc11a8c4661b0e7a9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 KB (10554 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f0d74f5d32737c70d8b1e96c5e80af19570612916ad5375e0950e1db1e4494cd`

```dockerfile
```

-	Layers:
	-	`sha256:257a1057fb382736e146d3624d7136a563bc2452d60348cb4e05f888ef5e4940`  
		Last Modified: Tue, 15 Dec 2026 20:44:23 GMT  
		Size: 10.6 KB (10554 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:latest` - linux; arm variant v7

```console
$ docker pull nats@sha256:17fd43ef639b9183162d0d1b4d88d1eb04f137962052fa302f3c1749b0e2f3dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7319579 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:233b355fffd5b8d0793dd6c9a25967e52af102c68fffa0d419679b9ff1d570e0`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 20:44:09 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 20:44:09 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 20:44:10 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:44:10 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:44:10 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 20:44:10 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:4e58108bbb093c2797c4bd7770f1a0681e7970f0f332f44d304d49e8a3e5f98e`  
		Last Modified: Tue, 15 Dec 2026 14:49:31 GMT  
		Size: 7.3 MB (7319070 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:800d4ca08e7135637d9e309f20f3f80d18e71a8b1ba5dda496bb6161a60ad5fa`  
		Last Modified: Tue, 15 Dec 2026 20:44:14 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:latest` - unknown; unknown

```console
$ docker pull nats@sha256:99652ee9460a9a8130273cd41fa27cbf5cd432693e813d1605559e5ad8d55699
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 KB (10554 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f3d98e049785411514b2d2200bd73b333901b9e5d4babd0ab04f501191403494`

```dockerfile
```

-	Layers:
	-	`sha256:ca12788a726163c39130ea4f9abcf2b7dc2682dda532a69ebb49c07a7ab41345`  
		Last Modified: Tue, 15 Dec 2026 20:44:14 GMT  
		Size: 10.6 KB (10554 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:latest` - linux; arm64 variant v8

```console
$ docker pull nats@sha256:03ae727f0d26db7ec4474a9a102da2c7e76e68f731af851f3e956a68203203da
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.9 MB (6873818 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:528a9bf34ad99b612cee60683a96ff88340705a62c3362c0269364adbf609ff9`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 20:44:32 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 20:44:32 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 20:44:32 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:44:32 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:44:32 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 20:44:32 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:cf9fc4116480c0d1410d54a5eaba94e44f0e819276310086b3904472d50c467a`  
		Last Modified: Tue, 15 Dec 2026 14:49:34 GMT  
		Size: 6.9 MB (6873309 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d8efd2f45d25ea6364ec0e49e65237468421f0e4cb8710c583497bf8fa3525fb`  
		Last Modified: Tue, 15 Dec 2026 20:44:36 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:latest` - unknown; unknown

```console
$ docker pull nats@sha256:940d356b7d6a43e4f88b2311da244c40c4a121eb078e56302962d979bd42f989
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 KB (10608 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:874555dc2db0a956323b2ec3bbe066d16a1dcefb67b5c3e07aa12d3c404f50dd`

```dockerfile
```

-	Layers:
	-	`sha256:c19b988feb6be6d0e9b7b8ee0f7c4191bfda24e5b11cb46224cf686958491da6`  
		Last Modified: Tue, 15 Dec 2026 20:44:36 GMT  
		Size: 10.6 KB (10608 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:latest` - linux; ppc64le

```console
$ docker pull nats@sha256:9bc21a326060a090552fadd79c5a15f3cf115b50694e68d268c5f836f627287c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.9 MB (6948009 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:33374e6f968ef99e0698aa762314580a575ab4f721fceba5b483d4ef0e0dbdbd`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 20:43:03 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 20:43:03 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 20:43:03 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:43:03 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:43:03 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 20:43:03 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:7f39d09ea6bc66353fd9c71e9bef70a0809803a4f6bc97c87f9a0d73a9ba4670`  
		Last Modified: Tue, 15 Dec 2026 14:49:34 GMT  
		Size: 6.9 MB (6947501 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67ac3082db63fb7c9c32cb282ff508e939dc690874442e8693ab104cc5e748ae`  
		Last Modified: Tue, 15 Dec 2026 20:43:12 GMT  
		Size: 508.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:latest` - unknown; unknown

```console
$ docker pull nats@sha256:28df6ed9069490e53d1f4e67cd96686c0cbbce6af4d5db0836b6ff00208f3651
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.5 KB (10513 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:452f47a1f918698646060e3cfcca8d534d0f53c486581cafdce8556a62667b83`

```dockerfile
```

-	Layers:
	-	`sha256:48207171ef2bf18d06a233b303927d9df7734e05c8acecde0f8cd4499185c390`  
		Last Modified: Tue, 15 Dec 2026 20:43:12 GMT  
		Size: 10.5 KB (10513 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:latest` - linux; s390x

```console
$ docker pull nats@sha256:85e2aca2cadf938e4499a01a730b29faa72577fce72dbc6a29b0c20bdf4e71ef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7380520 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ed94b5d69261befacccfcd14d1a9f5b864506908424628b43e4e68c4eaf9909`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 22:57:45 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 22:57:45 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 22:57:46 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 22:57:46 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 22:57:46 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 22:57:46 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:5d8e14ef6976db03cb93a91a330f16dc86762ecc6ac7c1478bcb3c0a0789e052`  
		Last Modified: Tue, 15 Dec 2026 14:49:34 GMT  
		Size: 7.4 MB (7380011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2844bb8974c9b6c2ad4c1f95363fe67101eb02b08b1df7c66abfb849adff6655`  
		Last Modified: Tue, 15 Dec 2026 22:58:07 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:latest` - unknown; unknown

```console
$ docker pull nats@sha256:c58bbcd9f40456f75b7cdee25c677d163666a9fa4c71a41fdd92a4d93ac89578
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.4 KB (10423 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dc0e6c63c7a6c2013f48869917c592db47bc3f8fae4c4b579c1e28100f3dae34`

```dockerfile
```

-	Layers:
	-	`sha256:a256ea748cf2dbb47fd4ff35aa45799c9e6e5865065c02b4e66a7467ecd95fec`  
		Last Modified: Tue, 15 Dec 2026 22:58:07 GMT  
		Size: 10.4 KB (10423 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:latest` - windows version 10.0.20348.6019; amd64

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
