<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `nats`

-	[`nats:2`](#nats2)
-	[`nats:2-alpine`](#nats2-alpine)
-	[`nats:2-alpine3.25`](#nats2-alpine325)
-	[`nats:2-linux`](#nats2-linux)
-	[`nats:2-nanoserver`](#nats2-nanoserver)
-	[`nats:2-nanoserver-ltsc2022`](#nats2-nanoserver-ltsc2022)
-	[`nats:2-scratch`](#nats2-scratch)
-	[`nats:2-windowsservercore`](#nats2-windowsservercore)
-	[`nats:2-windowsservercore-ltsc2022`](#nats2-windowsservercore-ltsc2022)
-	[`nats:2.14`](#nats214)
-	[`nats:2.14-alpine`](#nats214-alpine)
-	[`nats:2.14-alpine3.25`](#nats214-alpine325)
-	[`nats:2.14-linux`](#nats214-linux)
-	[`nats:2.14-nanoserver`](#nats214-nanoserver)
-	[`nats:2.14-nanoserver-ltsc2022`](#nats214-nanoserver-ltsc2022)
-	[`nats:2.14-scratch`](#nats214-scratch)
-	[`nats:2.14-windowsservercore`](#nats214-windowsservercore)
-	[`nats:2.14-windowsservercore-ltsc2022`](#nats214-windowsservercore-ltsc2022)
-	[`nats:2.14.11`](#nats21411)
-	[`nats:2.14.11-alpine`](#nats21411-alpine)
-	[`nats:2.14.11-alpine3.25`](#nats21411-alpine325)
-	[`nats:2.14.11-linux`](#nats21411-linux)
-	[`nats:2.14.11-nanoserver`](#nats21411-nanoserver)
-	[`nats:2.14.11-nanoserver-ltsc2022`](#nats21411-nanoserver-ltsc2022)
-	[`nats:2.14.11-scratch`](#nats21411-scratch)
-	[`nats:2.14.11-windowsservercore`](#nats21411-windowsservercore)
-	[`nats:2.14.11-windowsservercore-ltsc2022`](#nats21411-windowsservercore-ltsc2022)
-	[`nats:2.15`](#nats215)
-	[`nats:2.15-alpine`](#nats215-alpine)
-	[`nats:2.15-alpine3.25`](#nats215-alpine325)
-	[`nats:2.15-linux`](#nats215-linux)
-	[`nats:2.15-nanoserver`](#nats215-nanoserver)
-	[`nats:2.15-nanoserver-ltsc2022`](#nats215-nanoserver-ltsc2022)
-	[`nats:2.15-scratch`](#nats215-scratch)
-	[`nats:2.15-windowsservercore`](#nats215-windowsservercore)
-	[`nats:2.15-windowsservercore-ltsc2022`](#nats215-windowsservercore-ltsc2022)
-	[`nats:2.15.4`](#nats2154)
-	[`nats:2.15.4-alpine`](#nats2154-alpine)
-	[`nats:2.15.4-alpine3.25`](#nats2154-alpine325)
-	[`nats:2.15.4-linux`](#nats2154-linux)
-	[`nats:2.15.4-nanoserver`](#nats2154-nanoserver)
-	[`nats:2.15.4-nanoserver-ltsc2022`](#nats2154-nanoserver-ltsc2022)
-	[`nats:2.15.4-scratch`](#nats2154-scratch)
-	[`nats:2.15.4-windowsservercore`](#nats2154-windowsservercore)
-	[`nats:2.15.4-windowsservercore-ltsc2022`](#nats2154-windowsservercore-ltsc2022)
-	[`nats:alpine`](#natsalpine)
-	[`nats:alpine3.25`](#natsalpine325)
-	[`nats:latest`](#natslatest)
-	[`nats:linux`](#natslinux)
-	[`nats:nanoserver`](#natsnanoserver)
-	[`nats:nanoserver-ltsc2022`](#natsnanoserver-ltsc2022)
-	[`nats:scratch`](#natsscratch)
-	[`nats:windowsservercore`](#natswindowsservercore)
-	[`nats:windowsservercore-ltsc2022`](#natswindowsservercore-ltsc2022)

## `nats:2`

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

### `nats:2` - linux; amd64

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

### `nats:2` - unknown; unknown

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

### `nats:2` - linux; arm variant v6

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

### `nats:2` - unknown; unknown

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

### `nats:2` - linux; arm variant v7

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

### `nats:2` - unknown; unknown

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

### `nats:2` - linux; arm64 variant v8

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

### `nats:2` - unknown; unknown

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

### `nats:2` - linux; ppc64le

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

### `nats:2` - unknown; unknown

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

### `nats:2` - linux; s390x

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

### `nats:2` - unknown; unknown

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

### `nats:2` - windows version 10.0.20348.6019; amd64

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

## `nats:2-alpine`

```console
$ docker pull nats@sha256:0050e7ff21d17eb1930e244db2c8aa5e1e420920926ee66afbcd8b267add1243
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 12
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

### `nats:2-alpine` - linux; amd64

```console
$ docker pull nats@sha256:332a0a5c14e866c1797474b6d8ca611ea06f92e02604bb981c4ee5f6e346af58
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.9 MB (11875383 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1868826a595ed86267ef92902c2bd2a07e7a24126d780a896c3616fce1a9f4c6`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:33:30 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:33:30 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:33:30 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:33:30 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:33:30 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:33:30 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:33:30 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:33:30 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b4c1030679b35a744306eb67df93c67e91cc1a2acbe54b3e4593caa9c254134`  
		Last Modified: Tue, 15 Dec 2026 20:33:35 GMT  
		Size: 8.0 MB (8004331 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc63e31d0938b3b05336236a1fefce76d2eced2e3ca2c18eae14764a1995ce26`  
		Last Modified: Tue, 15 Dec 2026 20:33:35 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:886bb7f14f326a5d547363443df40bfb3cc1ebe41e93070fe8a92a3db6cac5a6`  
		Last Modified: Tue, 15 Dec 2026 20:33:35 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:a4ae96bd764b62760201ca553c60ae86a38cd96f02c6fa57e472065154283b25
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.4 KB (15404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a76199f57bf6e6211a237bf9f33a602fc6edffd53d85084ee28cc9ee229dea13`

```dockerfile
```

-	Layers:
	-	`sha256:ea16aa93ff5049183725ff08aa8bbec1eb60b70812a0fa8944600e1e45c94c58`  
		Last Modified: Tue, 15 Dec 2026 20:33:35 GMT  
		Size: 15.4 KB (15404 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2-alpine` - linux; arm variant v6

```console
$ docker pull nats@sha256:46645f016a9f063e1318c9e451bebace79ab93993b67d1bd7660f356a098c96c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.3 MB (11321705 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f360b78b223928d712c179a676119505b2182492da153dee496804146447d94d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:26:10 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:26:10 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:26:10 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:26:10 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:26:10 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:26:10 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:26:10 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:26:10 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff890f05fd864e6ac0fc0ce12964f41b6ea0a32d7f2fa25256de607bc5d9b3dd`  
		Last Modified: Tue, 15 Dec 2026 20:26:15 GMT  
		Size: 7.7 MB (7742533 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f479ba60e5f0b9301d9fdc27560d71d57b80c8f497096ba7d016b0076b8aa8ea`  
		Last Modified: Tue, 15 Dec 2026 20:26:15 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f9977b7624c5c3550a289dc5da1472dbf561d01f30b8616d3765a57fb1dcf57`  
		Last Modified: Tue, 15 Dec 2026 20:26:15 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:e5cfa02f75993a903cc6a779d45db9365dbc40467b1298c10c8134bd70ec9a97
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15515 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9d07d4f614205cc66bdec741088092c1afb5dd39c050a5dafad4c417b292b1f2`

```dockerfile
```

-	Layers:
	-	`sha256:d678aaf0bdf7a1fea0371c192a6e97ad4a2d18337da3e207fa5333153b05c1f4`  
		Last Modified: Tue, 15 Dec 2026 20:26:15 GMT  
		Size: 15.5 KB (15515 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2-alpine` - linux; arm variant v7

```console
$ docker pull nats@sha256:ae4d4291849ece291f3d8a3a84dd84acb88b3e849b4c6290cb10bb2096ba7014
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.0 MB (11020587 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2db7f0ed4779674b6ef399e6f2017010f68986a50d8e28186eb4e983f219e29c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:25:27 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:25:27 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:25:27 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:25:27 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:25:27 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:25:27 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:25:27 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:25:27 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bac65bc4241d3923db3f66875ab11443bd160bb6bd5933daebe0aa0f1eaad9f`  
		Last Modified: Tue, 15 Dec 2026 20:25:32 GMT  
		Size: 7.7 MB (7734102 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:595d7669fd109235e6e405f681dcd67b353385ea40a256fb2fb9e2071786bbd8`  
		Last Modified: Tue, 15 Dec 2026 20:25:31 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61c6d32baea6d61f61cc7e87cedbc78e8fda25a79557c6d3cc61c2d1a1d70174`  
		Last Modified: Tue, 15 Dec 2026 20:25:31 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:51e6386f30cb4f9cce1cad8ebf3aa7d8cdb4d9765eec49402f63927df43eba84
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15515 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:88feedf762f5ef4c7fb76f7cfddf0b2ebe4c9cebab9dea6a3870a870d257a549`

```dockerfile
```

-	Layers:
	-	`sha256:0ae1892bb9ef321ff39c9ac469efb6a62856c2bade121e599e1976651d2920c4`  
		Last Modified: Tue, 15 Dec 2026 20:25:31 GMT  
		Size: 15.5 KB (15515 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2-alpine` - linux; arm64 variant v8

```console
$ docker pull nats@sha256:ce9c1f497da3d6c239f06c2c38879c678fe9b8c6ba65354094ca245f914e0dfd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.5 MB (11495913 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:88c4774116dbddc878b3c2bbc04a7db82d1c4fe46044c01a8cae340a327cad1d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:34:26 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:34:26 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:34:26 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:34:26 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:34:26 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:34:26 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:34:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:34:26 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51424311f061d3bc5ccf00dc2ed801b2ba3e9da6d2491f608919ab70a1bd7c01`  
		Last Modified: Tue, 15 Dec 2026 20:34:31 GMT  
		Size: 7.3 MB (7289626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7fa6a8285f552213abbd9c0bd4fa4bd4f82765af1e902f52e2c7bac1ab4a0caa`  
		Last Modified: Tue, 15 Dec 2026 20:34:30 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6c3e988ae0a07fa97425e161497eb676e353ca1ff2a84644b964531690b7fde`  
		Last Modified: Tue, 15 Dec 2026 20:34:31 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:341abfe7a6fc1831bc71931ca161a80838d85f0db68ec3c74057d884251900d5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.6 KB (15556 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:45fd9be1036e2c7afc3ec7b98aa04c74f05c21ab71ec8f6b98c9282f8ff948b1`

```dockerfile
```

-	Layers:
	-	`sha256:41aced6500877d232fb27b1ba95b3aa99701db0a80df0180c30d90f23bf73543`  
		Last Modified: Tue, 15 Dec 2026 20:34:31 GMT  
		Size: 15.6 KB (15556 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2-alpine` - linux; ppc64le

```console
$ docker pull nats@sha256:900a9feaddea26e5e863d3c53cdfaebf7d93ba79b06e5b7941e1c1155ca7807f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.2 MB (11201836 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b015b78059ba5a0b62044f57ebbc18572f2db0e5f4fca28418d4976e0429d360`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:46:28 GMT
ADD alpine-minirootfs-3.25.0-ppc64le.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:46:28 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:24:10 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:24:10 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:24:10 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:24:11 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:24:12 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:24:12 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:24:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:24:12 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:27566861a3922d00c54c643ab0ecde690b5e51cfc5481300eed1d56fdbc4a6d9`  
		Last Modified: Fri, 04 Dec 2026 01:46:40 GMT  
		Size: 3.8 MB (3837217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98e47a75351accb21626a391a06e9497621d6a38216d6ec9473307e5e3c354ed`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 7.4 MB (7363650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6103c87f16e6ec73c5bf798047f8106b3f7fc5bbe2d5d15949271724d329822`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cc1a03de35ed5a5e40854dcfeb2e86c651dd9c123d7e97e86e69df058e7e978`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:0f5e7cf7c88d6f435d8a3ffc07e7bd999060d8a3001057aff83193d3f986353e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c2d7c9b6c9e9c3cf9ad392359dfee88f2a9e21756e5cc53e4721028830334103`

```dockerfile
```

-	Layers:
	-	`sha256:abba02da3f1fede2d2549f4ba380ec991cdd404fd5ff190ad24d3a132cb14b90`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 15.5 KB (15472 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2-alpine` - linux; s390x

```console
$ docker pull nats@sha256:f0552a78665b937a703611ee91f800c02a2e0e66086f1541c0c78b03a1fdb90a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.5 MB (11526336 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cbd3f7da2b362e0d0f448c53c3b63a8d4ec77e6cc2e9191831832323aa43c140`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 02:02:01 GMT
ADD alpine-minirootfs-3.25.0-s390x.tar.gz / # buildkit
# Fri, 04 Dec 2026 02:02:01 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 22:22:21 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 22:22:21 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 22:22:21 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 22:22:23 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 22:22:26 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 22:22:26 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 22:22:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 22:22:26 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:678dd8ae712dc370f8fc08deb563042dd55cacf36703086c9c76cd928e23b4f2`  
		Last Modified: Fri, 04 Dec 2026 02:02:55 GMT  
		Size: 3.7 MB (3729409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afc0654cb8d242c09144f48bfa0a1059792b4c63e81df9e59f832f9ac76693d5`  
		Last Modified: Tue, 15 Dec 2026 22:22:56 GMT  
		Size: 7.8 MB (7795956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a001d46249f3a9bcd079054b0e3a1fc4612f5bad788a47b210b5b10141b65e7f`  
		Last Modified: Tue, 15 Dec 2026 22:22:55 GMT  
		Size: 561.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91ff8d6d7651068edb1793d328d5ceef6e2e1f7b3adb68ff3df3dc0aaf80bd63`  
		Last Modified: Tue, 15 Dec 2026 22:22:55 GMT  
		Size: 410.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:0fb25789ed07ea9d795527d97d04d260a5e0d0a2b9c3b30bfd26972415cec41e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.4 KB (15404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0759e73d47082de7dddd5acc0281dc155c9960e6bd3c978127e8a02acc4f325b`

```dockerfile
```

-	Layers:
	-	`sha256:d667622251112e3aefb1f18e6a4742e044c62e576e8e3142df06490be6c33cf2`  
		Last Modified: Tue, 15 Dec 2026 22:22:55 GMT  
		Size: 15.4 KB (15404 bytes)  
		MIME: application/vnd.in-toto+json

## `nats:2-alpine3.25`

```console
$ docker pull nats@sha256:0050e7ff21d17eb1930e244db2c8aa5e1e420920926ee66afbcd8b267add1243
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 12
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

### `nats:2-alpine3.25` - linux; amd64

```console
$ docker pull nats@sha256:332a0a5c14e866c1797474b6d8ca611ea06f92e02604bb981c4ee5f6e346af58
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.9 MB (11875383 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1868826a595ed86267ef92902c2bd2a07e7a24126d780a896c3616fce1a9f4c6`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:33:30 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:33:30 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:33:30 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:33:30 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:33:30 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:33:30 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:33:30 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:33:30 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b4c1030679b35a744306eb67df93c67e91cc1a2acbe54b3e4593caa9c254134`  
		Last Modified: Tue, 15 Dec 2026 20:33:35 GMT  
		Size: 8.0 MB (8004331 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc63e31d0938b3b05336236a1fefce76d2eced2e3ca2c18eae14764a1995ce26`  
		Last Modified: Tue, 15 Dec 2026 20:33:35 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:886bb7f14f326a5d547363443df40bfb3cc1ebe41e93070fe8a92a3db6cac5a6`  
		Last Modified: Tue, 15 Dec 2026 20:33:35 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:a4ae96bd764b62760201ca553c60ae86a38cd96f02c6fa57e472065154283b25
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.4 KB (15404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a76199f57bf6e6211a237bf9f33a602fc6edffd53d85084ee28cc9ee229dea13`

```dockerfile
```

-	Layers:
	-	`sha256:ea16aa93ff5049183725ff08aa8bbec1eb60b70812a0fa8944600e1e45c94c58`  
		Last Modified: Tue, 15 Dec 2026 20:33:35 GMT  
		Size: 15.4 KB (15404 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2-alpine3.25` - linux; arm variant v6

```console
$ docker pull nats@sha256:46645f016a9f063e1318c9e451bebace79ab93993b67d1bd7660f356a098c96c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.3 MB (11321705 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f360b78b223928d712c179a676119505b2182492da153dee496804146447d94d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:26:10 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:26:10 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:26:10 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:26:10 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:26:10 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:26:10 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:26:10 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:26:10 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff890f05fd864e6ac0fc0ce12964f41b6ea0a32d7f2fa25256de607bc5d9b3dd`  
		Last Modified: Tue, 15 Dec 2026 20:26:15 GMT  
		Size: 7.7 MB (7742533 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f479ba60e5f0b9301d9fdc27560d71d57b80c8f497096ba7d016b0076b8aa8ea`  
		Last Modified: Tue, 15 Dec 2026 20:26:15 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f9977b7624c5c3550a289dc5da1472dbf561d01f30b8616d3765a57fb1dcf57`  
		Last Modified: Tue, 15 Dec 2026 20:26:15 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:e5cfa02f75993a903cc6a779d45db9365dbc40467b1298c10c8134bd70ec9a97
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15515 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9d07d4f614205cc66bdec741088092c1afb5dd39c050a5dafad4c417b292b1f2`

```dockerfile
```

-	Layers:
	-	`sha256:d678aaf0bdf7a1fea0371c192a6e97ad4a2d18337da3e207fa5333153b05c1f4`  
		Last Modified: Tue, 15 Dec 2026 20:26:15 GMT  
		Size: 15.5 KB (15515 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2-alpine3.25` - linux; arm variant v7

```console
$ docker pull nats@sha256:ae4d4291849ece291f3d8a3a84dd84acb88b3e849b4c6290cb10bb2096ba7014
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.0 MB (11020587 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2db7f0ed4779674b6ef399e6f2017010f68986a50d8e28186eb4e983f219e29c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:25:27 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:25:27 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:25:27 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:25:27 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:25:27 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:25:27 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:25:27 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:25:27 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bac65bc4241d3923db3f66875ab11443bd160bb6bd5933daebe0aa0f1eaad9f`  
		Last Modified: Tue, 15 Dec 2026 20:25:32 GMT  
		Size: 7.7 MB (7734102 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:595d7669fd109235e6e405f681dcd67b353385ea40a256fb2fb9e2071786bbd8`  
		Last Modified: Tue, 15 Dec 2026 20:25:31 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61c6d32baea6d61f61cc7e87cedbc78e8fda25a79557c6d3cc61c2d1a1d70174`  
		Last Modified: Tue, 15 Dec 2026 20:25:31 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:51e6386f30cb4f9cce1cad8ebf3aa7d8cdb4d9765eec49402f63927df43eba84
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15515 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:88feedf762f5ef4c7fb76f7cfddf0b2ebe4c9cebab9dea6a3870a870d257a549`

```dockerfile
```

-	Layers:
	-	`sha256:0ae1892bb9ef321ff39c9ac469efb6a62856c2bade121e599e1976651d2920c4`  
		Last Modified: Tue, 15 Dec 2026 20:25:31 GMT  
		Size: 15.5 KB (15515 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2-alpine3.25` - linux; arm64 variant v8

```console
$ docker pull nats@sha256:ce9c1f497da3d6c239f06c2c38879c678fe9b8c6ba65354094ca245f914e0dfd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.5 MB (11495913 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:88c4774116dbddc878b3c2bbc04a7db82d1c4fe46044c01a8cae340a327cad1d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:34:26 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:34:26 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:34:26 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:34:26 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:34:26 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:34:26 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:34:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:34:26 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51424311f061d3bc5ccf00dc2ed801b2ba3e9da6d2491f608919ab70a1bd7c01`  
		Last Modified: Tue, 15 Dec 2026 20:34:31 GMT  
		Size: 7.3 MB (7289626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7fa6a8285f552213abbd9c0bd4fa4bd4f82765af1e902f52e2c7bac1ab4a0caa`  
		Last Modified: Tue, 15 Dec 2026 20:34:30 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6c3e988ae0a07fa97425e161497eb676e353ca1ff2a84644b964531690b7fde`  
		Last Modified: Tue, 15 Dec 2026 20:34:31 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:341abfe7a6fc1831bc71931ca161a80838d85f0db68ec3c74057d884251900d5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.6 KB (15556 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:45fd9be1036e2c7afc3ec7b98aa04c74f05c21ab71ec8f6b98c9282f8ff948b1`

```dockerfile
```

-	Layers:
	-	`sha256:41aced6500877d232fb27b1ba95b3aa99701db0a80df0180c30d90f23bf73543`  
		Last Modified: Tue, 15 Dec 2026 20:34:31 GMT  
		Size: 15.6 KB (15556 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2-alpine3.25` - linux; ppc64le

```console
$ docker pull nats@sha256:900a9feaddea26e5e863d3c53cdfaebf7d93ba79b06e5b7941e1c1155ca7807f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.2 MB (11201836 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b015b78059ba5a0b62044f57ebbc18572f2db0e5f4fca28418d4976e0429d360`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:46:28 GMT
ADD alpine-minirootfs-3.25.0-ppc64le.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:46:28 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:24:10 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:24:10 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:24:10 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:24:11 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:24:12 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:24:12 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:24:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:24:12 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:27566861a3922d00c54c643ab0ecde690b5e51cfc5481300eed1d56fdbc4a6d9`  
		Last Modified: Fri, 04 Dec 2026 01:46:40 GMT  
		Size: 3.8 MB (3837217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98e47a75351accb21626a391a06e9497621d6a38216d6ec9473307e5e3c354ed`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 7.4 MB (7363650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6103c87f16e6ec73c5bf798047f8106b3f7fc5bbe2d5d15949271724d329822`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cc1a03de35ed5a5e40854dcfeb2e86c651dd9c123d7e97e86e69df058e7e978`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:0f5e7cf7c88d6f435d8a3ffc07e7bd999060d8a3001057aff83193d3f986353e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c2d7c9b6c9e9c3cf9ad392359dfee88f2a9e21756e5cc53e4721028830334103`

```dockerfile
```

-	Layers:
	-	`sha256:abba02da3f1fede2d2549f4ba380ec991cdd404fd5ff190ad24d3a132cb14b90`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 15.5 KB (15472 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2-alpine3.25` - linux; s390x

```console
$ docker pull nats@sha256:f0552a78665b937a703611ee91f800c02a2e0e66086f1541c0c78b03a1fdb90a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.5 MB (11526336 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cbd3f7da2b362e0d0f448c53c3b63a8d4ec77e6cc2e9191831832323aa43c140`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 02:02:01 GMT
ADD alpine-minirootfs-3.25.0-s390x.tar.gz / # buildkit
# Fri, 04 Dec 2026 02:02:01 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 22:22:21 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 22:22:21 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 22:22:21 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 22:22:23 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 22:22:26 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 22:22:26 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 22:22:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 22:22:26 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:678dd8ae712dc370f8fc08deb563042dd55cacf36703086c9c76cd928e23b4f2`  
		Last Modified: Fri, 04 Dec 2026 02:02:55 GMT  
		Size: 3.7 MB (3729409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afc0654cb8d242c09144f48bfa0a1059792b4c63e81df9e59f832f9ac76693d5`  
		Last Modified: Tue, 15 Dec 2026 22:22:56 GMT  
		Size: 7.8 MB (7795956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a001d46249f3a9bcd079054b0e3a1fc4612f5bad788a47b210b5b10141b65e7f`  
		Last Modified: Tue, 15 Dec 2026 22:22:55 GMT  
		Size: 561.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91ff8d6d7651068edb1793d328d5ceef6e2e1f7b3adb68ff3df3dc0aaf80bd63`  
		Last Modified: Tue, 15 Dec 2026 22:22:55 GMT  
		Size: 410.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:0fb25789ed07ea9d795527d97d04d260a5e0d0a2b9c3b30bfd26972415cec41e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.4 KB (15404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0759e73d47082de7dddd5acc0281dc155c9960e6bd3c978127e8a02acc4f325b`

```dockerfile
```

-	Layers:
	-	`sha256:d667622251112e3aefb1f18e6a4742e044c62e576e8e3142df06490be6c33cf2`  
		Last Modified: Tue, 15 Dec 2026 22:22:55 GMT  
		Size: 15.4 KB (15404 bytes)  
		MIME: application/vnd.in-toto+json

## `nats:2-linux`

```console
$ docker pull nats@sha256:accc0ea90adb9bdfda75d3ccd9b42f2f3780547a7a5bad7d2df805115f2a5409
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 12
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

### `nats:2-linux` - linux; amd64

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

### `nats:2-linux` - unknown; unknown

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

### `nats:2-linux` - linux; arm variant v6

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

### `nats:2-linux` - unknown; unknown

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

### `nats:2-linux` - linux; arm variant v7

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

### `nats:2-linux` - unknown; unknown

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

### `nats:2-linux` - linux; arm64 variant v8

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

### `nats:2-linux` - unknown; unknown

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

### `nats:2-linux` - linux; ppc64le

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

### `nats:2-linux` - unknown; unknown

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

### `nats:2-linux` - linux; s390x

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

### `nats:2-linux` - unknown; unknown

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

## `nats:2-nanoserver`

```console
$ docker pull nats@sha256:803f7415850c2ef081a99e0008ae6fcbfda2294697bc7c72bd173ea2351fcfa8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `nats:2-nanoserver` - windows version 10.0.20348.6019; amd64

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

## `nats:2-scratch`

```console
$ docker pull nats@sha256:accc0ea90adb9bdfda75d3ccd9b42f2f3780547a7a5bad7d2df805115f2a5409
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 12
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

### `nats:2-scratch` - linux; amd64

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

### `nats:2-scratch` - unknown; unknown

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

### `nats:2-scratch` - linux; arm variant v6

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

### `nats:2-scratch` - unknown; unknown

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

### `nats:2-scratch` - linux; arm variant v7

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

### `nats:2-scratch` - unknown; unknown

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

### `nats:2-scratch` - linux; arm64 variant v8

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

### `nats:2-scratch` - unknown; unknown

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

### `nats:2-scratch` - linux; ppc64le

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

### `nats:2-scratch` - unknown; unknown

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

### `nats:2-scratch` - linux; s390x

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

### `nats:2-scratch` - unknown; unknown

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

## `nats:2-windowsservercore`

```console
$ docker pull nats@sha256:7afc62671c91f3023b806a33a52051b8c96977ab0d6b3934d2c614962710e7bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `nats:2-windowsservercore` - windows version 10.0.20348.6019; amd64

```console
$ docker pull nats@sha256:478110eba99f2a1515c34f107b3ccceb948d588fd67d82f44f2ae094f217cd88
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2269858163 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5b549492b1f63c840d9dfabcec9e6186a4ceb0768f17334eea66a10e800da042`
-	Entrypoint: `["C:\\nats-server.exe"]`
-	Default Command: `["--config","nats-server.conf"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Tue, 15 Dec 2026 21:14:22 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop';]
# Tue, 15 Dec 2026 21:14:24 GMT
ENV NATS_DOCKERIZED=1
# Tue, 15 Dec 2026 21:14:25 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 21:14:26 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 21:14:27 GMT
ENV NATS_SERVER_DOWNLOAD=https://github.com/nats-io/nats-server/releases/download/v2.15.4/nats-server-v2.15.4-windows-amd64.zip
# Tue, 15 Dec 2026 21:14:28 GMT
ENV NATS_SERVER_SHASUM=77775b4a249eaceb3c582c3332cd8861ad0588fbdfaef07107cacb8ab601530e
# Tue, 15 Dec 2026 21:15:10 GMT
RUN Set-PSDebug -Trace 2
# Tue, 15 Dec 2026 21:15:29 GMT
RUN Write-Host ('downloading from {0} ...' -f $env:NATS_SERVER_DOWNLOAD); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:NATS_SERVER_DOWNLOAD -OutFile nats.zip; 		Write-Host ('verifying sha256 ({0}) ...' -f $env:NATS_SERVER_SHASUM); 	if ((Get-FileHash nats.zip -Algorithm sha256).Hash -ne $env:NATS_SERVER_SHASUM) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 	Write-Host 'extracting nats.zip'; 	Expand-Archive -Path 'nats.zip' -DestinationPath .; 		Write-Host 'copying binary'; 	Copy-Item nats-server-v*/nats-server.exe -Destination C:\\nats-server.exe; 		Write-Host 'cleaning up'; 	Remove-Item -Force nats.zip; 	Remove-Item -Recurse -Force nats-server-v*; 		Write-Host 'complete.';
# Tue, 15 Dec 2026 21:15:30 GMT
COPY file:955816fff9b6400a43d9954c1d8f3dc8ab654bfbdf5936157955e3e678752b7b in C:\nats-server.conf 
# Tue, 15 Dec 2026 21:15:31 GMT
EXPOSE 4222 6222 8222
# Tue, 15 Dec 2026 21:15:31 GMT
ENTRYPOINT ["C:\\nats-server.exe"]
# Tue, 15 Dec 2026 21:15:32 GMT
CMD ["--config" "nats-server.conf"]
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
	-	`sha256:2143a7ca7c5b100e5db8a34e22fd4866f12493dd9073a432adaf241162572dfb`  
		Last Modified: Tue, 15 Dec 2026 21:15:40 GMT  
		Size: 1.3 KB (1315 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1d10ce1bca8257a6960303e4319287f9668413a5cdce335b6b18fee51be0f988`  
		Last Modified: Tue, 15 Dec 2026 21:15:40 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b4ce7181532bff5a82da67da40cbf2dacb3711f90f216798a7801ece0a54599e`  
		Last Modified: Tue, 15 Dec 2026 21:15:40 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:14b02ce431b580bd74e18618e4580a560ffed2ce617b2c35cae62e9c4155201c`  
		Last Modified: Tue, 15 Dec 2026 21:15:38 GMT  
		Size: 1.3 KB (1337 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2df9e1d37ceb84928b05dd9f20ffe471583551399fcf8f1ef621a5bada6601db`  
		Last Modified: Tue, 15 Dec 2026 21:15:38 GMT  
		Size: 1.3 KB (1312 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5793fbd9e24804e90ff8a84d027d938d871750c183aeea7b5ec10c6299a803c8`  
		Last Modified: Tue, 15 Dec 2026 21:15:38 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b3ffea8ec270dfe5fa8188d3dad8fb6c39eee7e7fb7fc130bcdf30104bcf3984`  
		Last Modified: Tue, 15 Dec 2026 21:15:38 GMT  
		Size: 344.6 KB (344581 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b5164f1fc760a68d3af2bf5ac26642ec0357263ebb45920821fa55a1406a4098`  
		Last Modified: Tue, 15 Dec 2026 21:15:41 GMT  
		Size: 8.1 MB (8137077 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1a205f486aae953c175f2925896f947bcc84e410c3dfa99c0819f62a8a58cd3e`  
		Last Modified: Tue, 15 Dec 2026 21:15:36 GMT  
		Size: 1.9 KB (1889 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3d862124e23410b6fdc40576b47a7ef1cfb66e805483eade53125e03409aebc4`  
		Last Modified: Tue, 15 Dec 2026 21:15:36 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ee24ae0dea031899830d35b38b5788a4e5e1dabdb39a5906fdd1821b5e7b2af1`  
		Last Modified: Tue, 15 Dec 2026 21:15:36 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:66f56da358441ddac2dfb41ad60e7ffc56fb889cab00e1cd9b4c64e8464afa20`  
		Last Modified: Tue, 15 Dec 2026 21:15:36 GMT  
		Size: 1.3 KB (1296 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

## `nats:2-windowsservercore-ltsc2022`

```console
$ docker pull nats@sha256:7afc62671c91f3023b806a33a52051b8c96977ab0d6b3934d2c614962710e7bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `nats:2-windowsservercore-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull nats@sha256:478110eba99f2a1515c34f107b3ccceb948d588fd67d82f44f2ae094f217cd88
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2269858163 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5b549492b1f63c840d9dfabcec9e6186a4ceb0768f17334eea66a10e800da042`
-	Entrypoint: `["C:\\nats-server.exe"]`
-	Default Command: `["--config","nats-server.conf"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Tue, 15 Dec 2026 21:14:22 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop';]
# Tue, 15 Dec 2026 21:14:24 GMT
ENV NATS_DOCKERIZED=1
# Tue, 15 Dec 2026 21:14:25 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 21:14:26 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 21:14:27 GMT
ENV NATS_SERVER_DOWNLOAD=https://github.com/nats-io/nats-server/releases/download/v2.15.4/nats-server-v2.15.4-windows-amd64.zip
# Tue, 15 Dec 2026 21:14:28 GMT
ENV NATS_SERVER_SHASUM=77775b4a249eaceb3c582c3332cd8861ad0588fbdfaef07107cacb8ab601530e
# Tue, 15 Dec 2026 21:15:10 GMT
RUN Set-PSDebug -Trace 2
# Tue, 15 Dec 2026 21:15:29 GMT
RUN Write-Host ('downloading from {0} ...' -f $env:NATS_SERVER_DOWNLOAD); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:NATS_SERVER_DOWNLOAD -OutFile nats.zip; 		Write-Host ('verifying sha256 ({0}) ...' -f $env:NATS_SERVER_SHASUM); 	if ((Get-FileHash nats.zip -Algorithm sha256).Hash -ne $env:NATS_SERVER_SHASUM) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 	Write-Host 'extracting nats.zip'; 	Expand-Archive -Path 'nats.zip' -DestinationPath .; 		Write-Host 'copying binary'; 	Copy-Item nats-server-v*/nats-server.exe -Destination C:\\nats-server.exe; 		Write-Host 'cleaning up'; 	Remove-Item -Force nats.zip; 	Remove-Item -Recurse -Force nats-server-v*; 		Write-Host 'complete.';
# Tue, 15 Dec 2026 21:15:30 GMT
COPY file:955816fff9b6400a43d9954c1d8f3dc8ab654bfbdf5936157955e3e678752b7b in C:\nats-server.conf 
# Tue, 15 Dec 2026 21:15:31 GMT
EXPOSE 4222 6222 8222
# Tue, 15 Dec 2026 21:15:31 GMT
ENTRYPOINT ["C:\\nats-server.exe"]
# Tue, 15 Dec 2026 21:15:32 GMT
CMD ["--config" "nats-server.conf"]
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
	-	`sha256:2143a7ca7c5b100e5db8a34e22fd4866f12493dd9073a432adaf241162572dfb`  
		Last Modified: Tue, 15 Dec 2026 21:15:40 GMT  
		Size: 1.3 KB (1315 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1d10ce1bca8257a6960303e4319287f9668413a5cdce335b6b18fee51be0f988`  
		Last Modified: Tue, 15 Dec 2026 21:15:40 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b4ce7181532bff5a82da67da40cbf2dacb3711f90f216798a7801ece0a54599e`  
		Last Modified: Tue, 15 Dec 2026 21:15:40 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:14b02ce431b580bd74e18618e4580a560ffed2ce617b2c35cae62e9c4155201c`  
		Last Modified: Tue, 15 Dec 2026 21:15:38 GMT  
		Size: 1.3 KB (1337 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2df9e1d37ceb84928b05dd9f20ffe471583551399fcf8f1ef621a5bada6601db`  
		Last Modified: Tue, 15 Dec 2026 21:15:38 GMT  
		Size: 1.3 KB (1312 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5793fbd9e24804e90ff8a84d027d938d871750c183aeea7b5ec10c6299a803c8`  
		Last Modified: Tue, 15 Dec 2026 21:15:38 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b3ffea8ec270dfe5fa8188d3dad8fb6c39eee7e7fb7fc130bcdf30104bcf3984`  
		Last Modified: Tue, 15 Dec 2026 21:15:38 GMT  
		Size: 344.6 KB (344581 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b5164f1fc760a68d3af2bf5ac26642ec0357263ebb45920821fa55a1406a4098`  
		Last Modified: Tue, 15 Dec 2026 21:15:41 GMT  
		Size: 8.1 MB (8137077 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1a205f486aae953c175f2925896f947bcc84e410c3dfa99c0819f62a8a58cd3e`  
		Last Modified: Tue, 15 Dec 2026 21:15:36 GMT  
		Size: 1.9 KB (1889 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3d862124e23410b6fdc40576b47a7ef1cfb66e805483eade53125e03409aebc4`  
		Last Modified: Tue, 15 Dec 2026 21:15:36 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ee24ae0dea031899830d35b38b5788a4e5e1dabdb39a5906fdd1821b5e7b2af1`  
		Last Modified: Tue, 15 Dec 2026 21:15:36 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:66f56da358441ddac2dfb41ad60e7ffc56fb889cab00e1cd9b4c64e8464afa20`  
		Last Modified: Tue, 15 Dec 2026 21:15:36 GMT  
		Size: 1.3 KB (1296 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

## `nats:2.14`

```console
$ docker pull nats@sha256:d9fa735647368c164936569d207ce0e134602f1a135d67d9662b0a125222e675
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

### `nats:2.14` - linux; amd64

```console
$ docker pull nats@sha256:e21e1256fc18674c56f8f8fbfc608a44a4f84a9bb4eee1d5d29294d13b9effa7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7307773 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b85fabc3ae9d609ef06a97c79c3bcea8dc617ec7acc9bd03401227c44dae2cd4`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 20:44:42 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 20:44:42 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 20:44:43 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:44:43 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:44:43 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 20:44:43 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:49acbc59f4d5cd47bcb5ee4adde7751b180c4997ff20dfbcc156a5b91ef0f7e5`  
		Last Modified: Tue, 15 Dec 2026 14:49:27 GMT  
		Size: 7.3 MB (7307263 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8badb9d1c4c5d484dd18263f437bf5a92c0dffae2c98189de44c90d166935777`  
		Last Modified: Tue, 15 Dec 2026 20:44:47 GMT  
		Size: 510.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14` - unknown; unknown

```console
$ docker pull nats@sha256:9566eaaf795f5e19f0786d4882d3f74ffdde2d2ae1908dca7d608fc8ed19fdf3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 KB (8668 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:824505a26f8205b480bee8419b48198244be450507d0552c6e93658076003b77`

```dockerfile
```

-	Layers:
	-	`sha256:d280be184589c49ba8de6724d26b0eddbd29c1bc7ebd0c7b7025b1b365603bed`  
		Last Modified: Tue, 15 Dec 2026 20:44:47 GMT  
		Size: 8.7 KB (8668 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14` - linux; arm variant v6

```console
$ docker pull nats@sha256:356f18d9eb966d499a56e25ada5673c067f0c73849d1cdcc5a47449b57571ac1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7061996 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:634638fe7a7ca22c117cd677f1ccd79490358df1a0decfdabc8f7c574faf8221`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 20:44:38 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 20:44:38 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 20:44:38 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:44:38 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:44:38 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 20:44:38 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:ca628b1d4099762952f53ea6ec93538982af72d24a5979f577354fd7de7ed096`  
		Last Modified: Tue, 15 Dec 2026 14:49:24 GMT  
		Size: 7.1 MB (7061487 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf7749fd8d8f5f7efa32bab3f088bcaca20b9c5be1da4cb3344c0b1ad2962680`  
		Last Modified: Tue, 15 Dec 2026 20:44:42 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14` - unknown; unknown

```console
$ docker pull nats@sha256:e28551552726602dc504a63d050123f15e4621cb9d791fca818c238d0840a4de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.8 KB (8751 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd255c5839971f9ffdae83274c6ed6e0b7426848be5a4c7e55733e52047a9120`

```dockerfile
```

-	Layers:
	-	`sha256:31064877aed423347a914bc68fb8344dd3323d8fceda543070151ba3dd2433e1`  
		Last Modified: Tue, 15 Dec 2026 20:44:42 GMT  
		Size: 8.8 KB (8751 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14` - linux; arm variant v7

```console
$ docker pull nats@sha256:86b6cf38dbaf4d6b6e335853350e427fdcfe72015a59d2d5b1cd1015fb7a5ab5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7051734 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:75fe77ded22144fdb105931cabe092d3e2dd5e38e7b2110abb1f15c1926a8144`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 20:44:48 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 20:44:48 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 20:44:48 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:44:48 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:44:48 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 20:44:48 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:dec00b7cc327d09125527553e10b84b79134881dcfda204d3929500a8f1fc183`  
		Last Modified: Tue, 15 Dec 2026 14:49:27 GMT  
		Size: 7.1 MB (7051226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f0aac89be3a1ed9cde8d0dce7a16b3c394b3a783c64ac49d8be058695656e04b`  
		Last Modified: Tue, 15 Dec 2026 20:44:53 GMT  
		Size: 508.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14` - unknown; unknown

```console
$ docker pull nats@sha256:ce64f77e6aad392e6e7d50a3128161d00c0f6a4cba4eeb504378483c71624bfc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.8 KB (8751 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6f18f8b1c4bb152f3f9024772f900fc340be6b594deb5c4bc631bce30a5f49a8`

```dockerfile
```

-	Layers:
	-	`sha256:5a418e159c8854c930f2d2947f8abb184bf61919a2ef3b0d129417b5d759ec3c`  
		Last Modified: Tue, 15 Dec 2026 20:44:52 GMT  
		Size: 8.8 KB (8751 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14` - linux; arm64 variant v8

```console
$ docker pull nats@sha256:ad76748e3a7449041e7bc6695cca45a8228a8cbc210307e8a2159871c0e36421
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6617440 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ffa5c10a29435207397d64a8d6d58bb829bb3185de38d7284ffb00ba4e48193`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 20:44:43 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 20:44:43 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 20:44:43 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:44:43 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:44:43 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 20:44:43 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:5a422b12fb56a76e61e5cd927b4b8ff3d587f8538b71c3469153f1e37433d0cc`  
		Last Modified: Tue, 15 Dec 2026 14:49:24 GMT  
		Size: 6.6 MB (6616930 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8badb9d1c4c5d484dd18263f437bf5a92c0dffae2c98189de44c90d166935777`  
		Last Modified: Tue, 15 Dec 2026 20:44:47 GMT  
		Size: 510.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14` - unknown; unknown

```console
$ docker pull nats@sha256:cd1130105115759d0f07f80b22497bf56b941dc8136ca39c71d04319a75bd7bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.8 KB (8781 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8d9a205987b9098d0f2f5325e6e33ad40bf8f1446c5ab3f26072dce6ff229c22`

```dockerfile
```

-	Layers:
	-	`sha256:bde7d39a65dfcc85fcc439392519fe1b8a49105235119d8170e1fd09f1833d6c`  
		Last Modified: Tue, 15 Dec 2026 20:44:47 GMT  
		Size: 8.8 KB (8781 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14` - linux; ppc64le

```console
$ docker pull nats@sha256:356caf97d8e3a6be048040a8b414c1a4660161200f2ad76022a05c9d559d9d71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.7 MB (6687784 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3415b82f8dcf892118052e7a6d673aab91e53165cd1caa844920e0c92c880aff`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 20:43:05 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 20:43:05 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 20:43:06 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:43:06 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:43:06 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 20:43:06 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:c1c891fa44fc2e80ce888f9170c210680f68d0b4b428e4964c8ea9c544029e62`  
		Last Modified: Tue, 15 Dec 2026 14:49:25 GMT  
		Size: 6.7 MB (6687275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de480d8d9fc43320a39d24d7a61b342396b87b98e0100fe314b6c5af058cda8f`  
		Last Modified: Tue, 15 Dec 2026 20:43:13 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14` - unknown; unknown

```console
$ docker pull nats@sha256:c0d17db62ef3952a900443acd32861499ddaa80e6f93fbdae159bf83ce8186e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 KB (8722 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e3378daae915273faa3583be9d9a2f66dfdd5854fd532f6e5d6319937dcf79e4`

```dockerfile
```

-	Layers:
	-	`sha256:b792adab17d89d7500f69a6ff019d0f849df7beac5c27fbadd3165140a71405c`  
		Last Modified: Tue, 15 Dec 2026 20:43:13 GMT  
		Size: 8.7 KB (8722 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14` - linux; s390x

```console
$ docker pull nats@sha256:d647acec25f7c4e13c4258ec3c396b19681d90ce976e67df10567ef34ecc6bdc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7105059 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d0d05c2695126eabe080c299a819ff438f64d42035aa9a24195b30d6c09447e8`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 22:57:26 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 22:57:26 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 22:57:29 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 22:57:29 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 22:57:29 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 22:57:29 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:e7987bee09f6db5bc97c91d1bce6d7e2567463abdea2c0cc1db1acddfae79f64`  
		Last Modified: Tue, 15 Dec 2026 14:49:27 GMT  
		Size: 7.1 MB (7104551 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4338af27521361311803031ad095afaf96fa66ba019f176dbc3da2b660f9c8f3`  
		Last Modified: Tue, 15 Dec 2026 22:57:53 GMT  
		Size: 508.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14` - unknown; unknown

```console
$ docker pull nats@sha256:4b269559365df0c84caaca7dfaeb76bc90976b504ee608e702606dd8667e1c45
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 KB (8668 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cc2f9c9ca8098fb9d80c90dfe11c87a34fa35a7261a0e1440685a1bad2cc890f`

```dockerfile
```

-	Layers:
	-	`sha256:1a93014d37994bb04f209e273cca98a1da575f0f9805a908a584b296cee51fd3`  
		Last Modified: Tue, 15 Dec 2026 22:57:52 GMT  
		Size: 8.7 KB (8668 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14` - windows version 10.0.20348.6019; amd64

```console
$ docker pull nats@sha256:72eb1260fa90240026e4081078caff18dfabf79a114022b658cfa00b0643c0a3
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **134.2 MB (134163267 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5a6460d29639bc182d1b6f90bb40b64a4644afdc632526401987c8a039f0e1ba`
-	Entrypoint: `["C:\\nats-server.exe"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 09 Dec 2026 16:15:48 GMT
RUN Apply image 10.0.20348.6019
# Tue, 15 Dec 2026 22:10:06 GMT
RUN cmd /S /C #(nop)  ENV NATS_DOCKERIZED=1
# Tue, 15 Dec 2026 22:12:15 GMT
RUN cmd /S /C #(nop) COPY file:6b14c2e34b1c60d782c57297449bb427efe53c957f64d51e0c6f60c94b608fa2 in C:\nats-server.exe 
# Tue, 15 Dec 2026 22:12:15 GMT
RUN cmd /S /C #(nop) COPY file:955816fff9b6400a43d9954c1d8f3dc8ab654bfbdf5936157955e3e678752b7b in C:\nats-server.conf 
# Tue, 15 Dec 2026 22:12:16 GMT
RUN cmd /S /C #(nop)  EXPOSE 4222 6222 8222
# Tue, 15 Dec 2026 22:12:16 GMT
RUN cmd /S /C #(nop)  ENTRYPOINT ["C:\\nats-server.exe"]
# Tue, 15 Dec 2026 22:12:17 GMT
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
	-	`sha256:388114050c548780d4d84626d8af8a79ad7c040d5c04002fce53e4b7eaae49a5`  
		Last Modified: Tue, 15 Dec 2026 22:12:24 GMT  
		Size: 7.5 MB (7502273 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8049186fccbff9bf6d787038e5fa0ed82c4149a8c1d52c0963ea1ab924fba876`  
		Last Modified: Tue, 15 Dec 2026 22:12:21 GMT  
		Size: 1.7 KB (1705 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2b0e8dbbfd5cee729b9f6ab1dc52961632ce16967d7fd1cade36e9d06c961d0c`  
		Last Modified: Tue, 15 Dec 2026 22:12:21 GMT  
		Size: 1.1 KB (1077 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:29c487b60363d44111413a5990c1bc07532482bfccb799398eb1244748802740`  
		Last Modified: Tue, 15 Dec 2026 22:12:21 GMT  
		Size: 1.1 KB (1076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4623428a75934dbf043988615df5bf06fabe74b42fa01f40abfaf0e8962c2781`  
		Last Modified: Tue, 15 Dec 2026 22:12:21 GMT  
		Size: 1.0 KB (1039 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

## `nats:2.14-alpine`

```console
$ docker pull nats@sha256:bbfc32a05f344e69c7c59b1ddd97e32aecef98a5830f7150391c7fc24e0d9b95
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 12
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

### `nats:2.14-alpine` - linux; amd64

```console
$ docker pull nats@sha256:8c0c263f9d37edb2afc799f4079a1db1bce5083e316aa01a761a75fe6d14a02b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.6 MB (11591641 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ddb4425ac92cf2718c06b6d058afd8e7f0a43bd27dba76bd279a400828da6480`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:33:34 GMT
ENV NATS_SERVER=2.14.11
# Tue, 15 Dec 2026 20:33:34 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Tue, 15 Dec 2026 20:33:34 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:33:34 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:33:34 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:33:34 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:33:34 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:33:34 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6681315da86a00ac1360d3d0333635e050e38ccbcca066a017bbf9c52925c84d`  
		Last Modified: Tue, 15 Dec 2026 20:33:39 GMT  
		Size: 7.7 MB (7720588 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01d3366f4c76567c2b04b3b97b4a7467fbe7fcf9d2e060df941c98b895384915`  
		Last Modified: Tue, 15 Dec 2026 20:33:39 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7bf12b798a4292160d19a7afa6da8bc7edc85de5a528d74a81b36986e8e32290`  
		Last Modified: Tue, 15 Dec 2026 20:33:39 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:7cbdef47f50cd1c992abe78676aa0b4a2cb07dac249c85861a6f5fdbee5de5b4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.2 KB (14209 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fd74e3e9a6719867cf04d5ce2f32e349eb38e72cd423e50db4353e3aef1f5dc6`

```dockerfile
```

-	Layers:
	-	`sha256:13d4cd0ca34026470a0904f48c0de3b7b39ecf4efb8a65b49445a547f726f00d`  
		Last Modified: Tue, 15 Dec 2026 20:33:39 GMT  
		Size: 14.2 KB (14209 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14-alpine` - linux; arm variant v6

```console
$ docker pull nats@sha256:a8c238b66247f185fbe916eeae049556cf0c239a2ed4d5103573ce62e8422abf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.1 MB (11056611 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a5a34945fe33bf3fbb4b146af819b2ccb1cf055577b43e06fcac68e63898a262`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:26:46 GMT
ENV NATS_SERVER=2.14.11
# Tue, 15 Dec 2026 20:26:46 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Tue, 15 Dec 2026 20:26:46 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:26:46 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:26:47 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:26:47 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:26:47 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:26:47 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:802186eca735b433ece857cdf3657ac7cd0efabae2735939e4d422592434dbac`  
		Last Modified: Tue, 15 Dec 2026 20:26:51 GMT  
		Size: 7.5 MB (7477437 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:368615992539f1eec9e062ab9a8d0bb8f2494efb181ecf0b7221df050a4136b2`  
		Last Modified: Tue, 15 Dec 2026 20:26:51 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3ff9b056851a1053a901c68a35e47a7d80a7a3a8c852a2a54c5feaeec8a7285`  
		Last Modified: Tue, 15 Dec 2026 20:26:51 GMT  
		Size: 410.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:ac6ed3e37865b7d10a2bb606745783212737ee13d0d4cd8363ded2b5e5358b5f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.3 KB (14289 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:325fc038d8d694ab52adbc7d404b48573f678d894283ed8744c83e7ddd11704d`

```dockerfile
```

-	Layers:
	-	`sha256:64cf07eff2dd0b6e6a800e6a8298c83779ec974d7ef39e0e4fc9dd6ef8411128`  
		Last Modified: Tue, 15 Dec 2026 20:26:51 GMT  
		Size: 14.3 KB (14289 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14-alpine` - linux; arm variant v7

```console
$ docker pull nats@sha256:3db025e1a30d19c3a3551e75c1110b0fc88f18c666cb853a14feb11015b8405c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.8 MB (10752909 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4eb397a78a05897ee247a2c791a3529ebdbc54bc25f280a9af6cba37a1b4fd0f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:25:39 GMT
ENV NATS_SERVER=2.14.11
# Tue, 15 Dec 2026 20:25:39 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Tue, 15 Dec 2026 20:25:39 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:25:39 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:25:39 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:25:39 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:25:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:25:39 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:625d94594761154890e58ef138754b6d04c92441864f1368bdb81c41c7618b1a`  
		Last Modified: Tue, 15 Dec 2026 20:25:43 GMT  
		Size: 7.5 MB (7466423 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e5d71d54fc26d140f22731077ff485baa9b2eca30630485a92cc21218254245`  
		Last Modified: Tue, 15 Dec 2026 20:25:43 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b5bfa03d2fc2f200e3b621208ef76238827d6a1f5fcfd489fd9a4f4f5c4b47b`  
		Last Modified: Tue, 15 Dec 2026 20:25:43 GMT  
		Size: 410.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:5daf8547cb97ee623bd5649cb2de19ced98e5c690ad72b280f92ea409fa01eb5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.3 KB (14289 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c2deba24ad9a4d35418d2aad76cb0339aca063155d8b4dcb0e4ac53b8714a5b6`

```dockerfile
```

-	Layers:
	-	`sha256:58b7f1cfec702a56453eba6e39acbe073f34490ee0eaadaf33b09f58f9c18891`  
		Last Modified: Tue, 15 Dec 2026 20:25:43 GMT  
		Size: 14.3 KB (14289 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14-alpine` - linux; arm64 variant v8

```console
$ docker pull nats@sha256:d73deb13726bce51d8835194a9dc19c22a559a9c7c0195e97bfafdb53e8233d4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.2 MB (11239325 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6419c60e07833066d67fefc787497fc4cd2174c67dfca56cb4302729bb74046b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:34:07 GMT
ENV NATS_SERVER=2.14.11
# Tue, 15 Dec 2026 20:34:07 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Tue, 15 Dec 2026 20:34:07 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:34:07 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:34:07 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:34:07 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:34:07 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:34:07 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a64f16d3b50d67d0341cd66762967f6a566506796255a4553fab605ec3154832`  
		Last Modified: Tue, 15 Dec 2026 20:34:12 GMT  
		Size: 7.0 MB (7033036 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:136334a46d4be2bce01e484bc655bce478588d9c3f766b889fe89456261b89f2`  
		Last Modified: Tue, 15 Dec 2026 20:34:11 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3004d54948502cb46bd9c37326921df8e55a6af97a34b39c35a97d78b6e8279f`  
		Last Modified: Tue, 15 Dec 2026 20:34:11 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:4e99c9fcf5d376f0d71782223c0357802ff9701a38524b69413341d9206de4db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.3 KB (14313 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8527eee8207abde0c5235ce5061f3d7a4566efa848e027b5d8ebf37ce2cd1850`

```dockerfile
```

-	Layers:
	-	`sha256:31c7cce074492590144e6080560779bdd77778755a734278ae9cd346790cb0ec`  
		Last Modified: Tue, 15 Dec 2026 20:34:11 GMT  
		Size: 14.3 KB (14313 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14-alpine` - linux; ppc64le

```console
$ docker pull nats@sha256:bafae11bc5f455a375d8a0f14983250bae5106b0b5b427d6767a45fc1dfc2fad
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.9 MB (10941598 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5826a7de1f9fc97a19438225c16a85e99865d7ab465e512f837dc5a4a0bc9df`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:46:28 GMT
ADD alpine-minirootfs-3.25.0-ppc64le.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:46:28 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:24:10 GMT
ENV NATS_SERVER=2.14.11
# Tue, 15 Dec 2026 20:24:10 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Tue, 15 Dec 2026 20:24:10 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:24:11 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:24:12 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:24:12 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:24:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:24:12 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:27566861a3922d00c54c643ab0ecde690b5e51cfc5481300eed1d56fdbc4a6d9`  
		Last Modified: Fri, 04 Dec 2026 01:46:40 GMT  
		Size: 3.8 MB (3837217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05b356b1fc18f1eb9d3d837ee4afbb35011acefa64f65d0db86357cdeeb6ca3c`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 7.1 MB (7103410 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99d407bd5916e7f9304e2b279f12e5dc757103e5420c5021e745dcbd941865ec`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 561.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ee8dbf6f13b953dece7ff49b84c1b5742acdd39379cc605db7e0cb5b14f1569`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 410.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:ab7ae8df771c579dbe1b777f40aca9c127e332e0322d30180a3b801a8cc507e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.3 KB (14253 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3edccd38b641a44689319e00414aa63c937903789793763d9459b41ec2ce353f`

```dockerfile
```

-	Layers:
	-	`sha256:c4a2e2cc7a6b7aee6fd6f58e4e2ca9380868604c9608311757807de70966f8e6`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 14.3 KB (14253 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14-alpine` - linux; s390x

```console
$ docker pull nats@sha256:ee31ff1edaeb9cc933bceaca39d2ebda48002025c4e648291a9fa085417df681
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.2 MB (11249691 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:42b80d62636b5411fdd64f82ccf93c7d2ec4c00d7e4ba9caa27efe2d500512ac`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 02:02:01 GMT
ADD alpine-minirootfs-3.25.0-s390x.tar.gz / # buildkit
# Fri, 04 Dec 2026 02:02:01 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 22:22:20 GMT
ENV NATS_SERVER=2.14.11
# Tue, 15 Dec 2026 22:22:20 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Tue, 15 Dec 2026 22:22:20 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 22:22:23 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 22:22:26 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 22:22:26 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 22:22:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 22:22:26 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:678dd8ae712dc370f8fc08deb563042dd55cacf36703086c9c76cd928e23b4f2`  
		Last Modified: Fri, 04 Dec 2026 02:02:55 GMT  
		Size: 3.7 MB (3729409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:495f45dd7bb0a1962d4794270aaba51f9bb162e80278fa671d2da00b55656ac9`  
		Last Modified: Tue, 15 Dec 2026 22:22:56 GMT  
		Size: 7.5 MB (7519311 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:481faf19e1dfe33ce07f24bdb921225b35fdf5844a2981e2afb5858e73befeee`  
		Last Modified: Tue, 15 Dec 2026 22:22:55 GMT  
		Size: 561.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25778bc79a706104a329711ff769e6324f2af83c1c9dffa6ca5a3cbff8036a72`  
		Last Modified: Tue, 15 Dec 2026 22:22:55 GMT  
		Size: 410.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:12779847b37f41f976c8d892b3ae841eac36bc6b7f9941076f5d65722bec86ba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.2 KB (14209 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:28997d517dcad4b49e5230c4f6c3e6ca7dee3fef8aca4c3c35afb17834aa80b5`

```dockerfile
```

-	Layers:
	-	`sha256:4d893afdeb42a117b315fbf3d327a393443edf04eb420de0c9f6621928239cd3`  
		Last Modified: Tue, 15 Dec 2026 22:22:55 GMT  
		Size: 14.2 KB (14209 bytes)  
		MIME: application/vnd.in-toto+json

## `nats:2.14-alpine3.25`

```console
$ docker pull nats@sha256:bbfc32a05f344e69c7c59b1ddd97e32aecef98a5830f7150391c7fc24e0d9b95
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 12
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

### `nats:2.14-alpine3.25` - linux; amd64

```console
$ docker pull nats@sha256:8c0c263f9d37edb2afc799f4079a1db1bce5083e316aa01a761a75fe6d14a02b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.6 MB (11591641 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ddb4425ac92cf2718c06b6d058afd8e7f0a43bd27dba76bd279a400828da6480`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:33:34 GMT
ENV NATS_SERVER=2.14.11
# Tue, 15 Dec 2026 20:33:34 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Tue, 15 Dec 2026 20:33:34 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:33:34 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:33:34 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:33:34 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:33:34 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:33:34 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6681315da86a00ac1360d3d0333635e050e38ccbcca066a017bbf9c52925c84d`  
		Last Modified: Tue, 15 Dec 2026 20:33:39 GMT  
		Size: 7.7 MB (7720588 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01d3366f4c76567c2b04b3b97b4a7467fbe7fcf9d2e060df941c98b895384915`  
		Last Modified: Tue, 15 Dec 2026 20:33:39 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7bf12b798a4292160d19a7afa6da8bc7edc85de5a528d74a81b36986e8e32290`  
		Last Modified: Tue, 15 Dec 2026 20:33:39 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:7cbdef47f50cd1c992abe78676aa0b4a2cb07dac249c85861a6f5fdbee5de5b4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.2 KB (14209 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fd74e3e9a6719867cf04d5ce2f32e349eb38e72cd423e50db4353e3aef1f5dc6`

```dockerfile
```

-	Layers:
	-	`sha256:13d4cd0ca34026470a0904f48c0de3b7b39ecf4efb8a65b49445a547f726f00d`  
		Last Modified: Tue, 15 Dec 2026 20:33:39 GMT  
		Size: 14.2 KB (14209 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14-alpine3.25` - linux; arm variant v6

```console
$ docker pull nats@sha256:a8c238b66247f185fbe916eeae049556cf0c239a2ed4d5103573ce62e8422abf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.1 MB (11056611 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a5a34945fe33bf3fbb4b146af819b2ccb1cf055577b43e06fcac68e63898a262`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:26:46 GMT
ENV NATS_SERVER=2.14.11
# Tue, 15 Dec 2026 20:26:46 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Tue, 15 Dec 2026 20:26:46 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:26:46 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:26:47 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:26:47 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:26:47 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:26:47 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:802186eca735b433ece857cdf3657ac7cd0efabae2735939e4d422592434dbac`  
		Last Modified: Tue, 15 Dec 2026 20:26:51 GMT  
		Size: 7.5 MB (7477437 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:368615992539f1eec9e062ab9a8d0bb8f2494efb181ecf0b7221df050a4136b2`  
		Last Modified: Tue, 15 Dec 2026 20:26:51 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3ff9b056851a1053a901c68a35e47a7d80a7a3a8c852a2a54c5feaeec8a7285`  
		Last Modified: Tue, 15 Dec 2026 20:26:51 GMT  
		Size: 410.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:ac6ed3e37865b7d10a2bb606745783212737ee13d0d4cd8363ded2b5e5358b5f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.3 KB (14289 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:325fc038d8d694ab52adbc7d404b48573f678d894283ed8744c83e7ddd11704d`

```dockerfile
```

-	Layers:
	-	`sha256:64cf07eff2dd0b6e6a800e6a8298c83779ec974d7ef39e0e4fc9dd6ef8411128`  
		Last Modified: Tue, 15 Dec 2026 20:26:51 GMT  
		Size: 14.3 KB (14289 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14-alpine3.25` - linux; arm variant v7

```console
$ docker pull nats@sha256:3db025e1a30d19c3a3551e75c1110b0fc88f18c666cb853a14feb11015b8405c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.8 MB (10752909 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4eb397a78a05897ee247a2c791a3529ebdbc54bc25f280a9af6cba37a1b4fd0f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:25:39 GMT
ENV NATS_SERVER=2.14.11
# Tue, 15 Dec 2026 20:25:39 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Tue, 15 Dec 2026 20:25:39 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:25:39 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:25:39 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:25:39 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:25:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:25:39 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:625d94594761154890e58ef138754b6d04c92441864f1368bdb81c41c7618b1a`  
		Last Modified: Tue, 15 Dec 2026 20:25:43 GMT  
		Size: 7.5 MB (7466423 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e5d71d54fc26d140f22731077ff485baa9b2eca30630485a92cc21218254245`  
		Last Modified: Tue, 15 Dec 2026 20:25:43 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b5bfa03d2fc2f200e3b621208ef76238827d6a1f5fcfd489fd9a4f4f5c4b47b`  
		Last Modified: Tue, 15 Dec 2026 20:25:43 GMT  
		Size: 410.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:5daf8547cb97ee623bd5649cb2de19ced98e5c690ad72b280f92ea409fa01eb5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.3 KB (14289 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c2deba24ad9a4d35418d2aad76cb0339aca063155d8b4dcb0e4ac53b8714a5b6`

```dockerfile
```

-	Layers:
	-	`sha256:58b7f1cfec702a56453eba6e39acbe073f34490ee0eaadaf33b09f58f9c18891`  
		Last Modified: Tue, 15 Dec 2026 20:25:43 GMT  
		Size: 14.3 KB (14289 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14-alpine3.25` - linux; arm64 variant v8

```console
$ docker pull nats@sha256:d73deb13726bce51d8835194a9dc19c22a559a9c7c0195e97bfafdb53e8233d4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.2 MB (11239325 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6419c60e07833066d67fefc787497fc4cd2174c67dfca56cb4302729bb74046b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:34:07 GMT
ENV NATS_SERVER=2.14.11
# Tue, 15 Dec 2026 20:34:07 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Tue, 15 Dec 2026 20:34:07 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:34:07 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:34:07 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:34:07 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:34:07 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:34:07 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a64f16d3b50d67d0341cd66762967f6a566506796255a4553fab605ec3154832`  
		Last Modified: Tue, 15 Dec 2026 20:34:12 GMT  
		Size: 7.0 MB (7033036 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:136334a46d4be2bce01e484bc655bce478588d9c3f766b889fe89456261b89f2`  
		Last Modified: Tue, 15 Dec 2026 20:34:11 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3004d54948502cb46bd9c37326921df8e55a6af97a34b39c35a97d78b6e8279f`  
		Last Modified: Tue, 15 Dec 2026 20:34:11 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:4e99c9fcf5d376f0d71782223c0357802ff9701a38524b69413341d9206de4db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.3 KB (14313 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8527eee8207abde0c5235ce5061f3d7a4566efa848e027b5d8ebf37ce2cd1850`

```dockerfile
```

-	Layers:
	-	`sha256:31c7cce074492590144e6080560779bdd77778755a734278ae9cd346790cb0ec`  
		Last Modified: Tue, 15 Dec 2026 20:34:11 GMT  
		Size: 14.3 KB (14313 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14-alpine3.25` - linux; ppc64le

```console
$ docker pull nats@sha256:bafae11bc5f455a375d8a0f14983250bae5106b0b5b427d6767a45fc1dfc2fad
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.9 MB (10941598 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5826a7de1f9fc97a19438225c16a85e99865d7ab465e512f837dc5a4a0bc9df`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:46:28 GMT
ADD alpine-minirootfs-3.25.0-ppc64le.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:46:28 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:24:10 GMT
ENV NATS_SERVER=2.14.11
# Tue, 15 Dec 2026 20:24:10 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Tue, 15 Dec 2026 20:24:10 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:24:11 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:24:12 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:24:12 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:24:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:24:12 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:27566861a3922d00c54c643ab0ecde690b5e51cfc5481300eed1d56fdbc4a6d9`  
		Last Modified: Fri, 04 Dec 2026 01:46:40 GMT  
		Size: 3.8 MB (3837217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05b356b1fc18f1eb9d3d837ee4afbb35011acefa64f65d0db86357cdeeb6ca3c`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 7.1 MB (7103410 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99d407bd5916e7f9304e2b279f12e5dc757103e5420c5021e745dcbd941865ec`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 561.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ee8dbf6f13b953dece7ff49b84c1b5742acdd39379cc605db7e0cb5b14f1569`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 410.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:ab7ae8df771c579dbe1b777f40aca9c127e332e0322d30180a3b801a8cc507e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.3 KB (14253 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3edccd38b641a44689319e00414aa63c937903789793763d9459b41ec2ce353f`

```dockerfile
```

-	Layers:
	-	`sha256:c4a2e2cc7a6b7aee6fd6f58e4e2ca9380868604c9608311757807de70966f8e6`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 14.3 KB (14253 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14-alpine3.25` - linux; s390x

```console
$ docker pull nats@sha256:ee31ff1edaeb9cc933bceaca39d2ebda48002025c4e648291a9fa085417df681
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.2 MB (11249691 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:42b80d62636b5411fdd64f82ccf93c7d2ec4c00d7e4ba9caa27efe2d500512ac`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 02:02:01 GMT
ADD alpine-minirootfs-3.25.0-s390x.tar.gz / # buildkit
# Fri, 04 Dec 2026 02:02:01 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 22:22:20 GMT
ENV NATS_SERVER=2.14.11
# Tue, 15 Dec 2026 22:22:20 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Tue, 15 Dec 2026 22:22:20 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 22:22:23 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 22:22:26 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 22:22:26 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 22:22:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 22:22:26 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:678dd8ae712dc370f8fc08deb563042dd55cacf36703086c9c76cd928e23b4f2`  
		Last Modified: Fri, 04 Dec 2026 02:02:55 GMT  
		Size: 3.7 MB (3729409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:495f45dd7bb0a1962d4794270aaba51f9bb162e80278fa671d2da00b55656ac9`  
		Last Modified: Tue, 15 Dec 2026 22:22:56 GMT  
		Size: 7.5 MB (7519311 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:481faf19e1dfe33ce07f24bdb921225b35fdf5844a2981e2afb5858e73befeee`  
		Last Modified: Tue, 15 Dec 2026 22:22:55 GMT  
		Size: 561.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25778bc79a706104a329711ff769e6324f2af83c1c9dffa6ca5a3cbff8036a72`  
		Last Modified: Tue, 15 Dec 2026 22:22:55 GMT  
		Size: 410.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:12779847b37f41f976c8d892b3ae841eac36bc6b7f9941076f5d65722bec86ba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.2 KB (14209 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:28997d517dcad4b49e5230c4f6c3e6ca7dee3fef8aca4c3c35afb17834aa80b5`

```dockerfile
```

-	Layers:
	-	`sha256:4d893afdeb42a117b315fbf3d327a393443edf04eb420de0c9f6621928239cd3`  
		Last Modified: Tue, 15 Dec 2026 22:22:55 GMT  
		Size: 14.2 KB (14209 bytes)  
		MIME: application/vnd.in-toto+json

## `nats:2.14-linux`

```console
$ docker pull nats@sha256:e94f0178df64ac58e66dca36adcd28f4c457b2a50ae011721f6af6bfc6ad850d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 12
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

### `nats:2.14-linux` - linux; amd64

```console
$ docker pull nats@sha256:e21e1256fc18674c56f8f8fbfc608a44a4f84a9bb4eee1d5d29294d13b9effa7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7307773 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b85fabc3ae9d609ef06a97c79c3bcea8dc617ec7acc9bd03401227c44dae2cd4`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 20:44:42 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 20:44:42 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 20:44:43 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:44:43 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:44:43 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 20:44:43 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:49acbc59f4d5cd47bcb5ee4adde7751b180c4997ff20dfbcc156a5b91ef0f7e5`  
		Last Modified: Tue, 15 Dec 2026 14:49:27 GMT  
		Size: 7.3 MB (7307263 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8badb9d1c4c5d484dd18263f437bf5a92c0dffae2c98189de44c90d166935777`  
		Last Modified: Tue, 15 Dec 2026 20:44:47 GMT  
		Size: 510.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14-linux` - unknown; unknown

```console
$ docker pull nats@sha256:9566eaaf795f5e19f0786d4882d3f74ffdde2d2ae1908dca7d608fc8ed19fdf3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 KB (8668 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:824505a26f8205b480bee8419b48198244be450507d0552c6e93658076003b77`

```dockerfile
```

-	Layers:
	-	`sha256:d280be184589c49ba8de6724d26b0eddbd29c1bc7ebd0c7b7025b1b365603bed`  
		Last Modified: Tue, 15 Dec 2026 20:44:47 GMT  
		Size: 8.7 KB (8668 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14-linux` - linux; arm variant v6

```console
$ docker pull nats@sha256:356f18d9eb966d499a56e25ada5673c067f0c73849d1cdcc5a47449b57571ac1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7061996 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:634638fe7a7ca22c117cd677f1ccd79490358df1a0decfdabc8f7c574faf8221`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 20:44:38 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 20:44:38 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 20:44:38 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:44:38 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:44:38 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 20:44:38 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:ca628b1d4099762952f53ea6ec93538982af72d24a5979f577354fd7de7ed096`  
		Last Modified: Tue, 15 Dec 2026 14:49:24 GMT  
		Size: 7.1 MB (7061487 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf7749fd8d8f5f7efa32bab3f088bcaca20b9c5be1da4cb3344c0b1ad2962680`  
		Last Modified: Tue, 15 Dec 2026 20:44:42 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14-linux` - unknown; unknown

```console
$ docker pull nats@sha256:e28551552726602dc504a63d050123f15e4621cb9d791fca818c238d0840a4de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.8 KB (8751 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd255c5839971f9ffdae83274c6ed6e0b7426848be5a4c7e55733e52047a9120`

```dockerfile
```

-	Layers:
	-	`sha256:31064877aed423347a914bc68fb8344dd3323d8fceda543070151ba3dd2433e1`  
		Last Modified: Tue, 15 Dec 2026 20:44:42 GMT  
		Size: 8.8 KB (8751 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14-linux` - linux; arm variant v7

```console
$ docker pull nats@sha256:86b6cf38dbaf4d6b6e335853350e427fdcfe72015a59d2d5b1cd1015fb7a5ab5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7051734 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:75fe77ded22144fdb105931cabe092d3e2dd5e38e7b2110abb1f15c1926a8144`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 20:44:48 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 20:44:48 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 20:44:48 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:44:48 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:44:48 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 20:44:48 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:dec00b7cc327d09125527553e10b84b79134881dcfda204d3929500a8f1fc183`  
		Last Modified: Tue, 15 Dec 2026 14:49:27 GMT  
		Size: 7.1 MB (7051226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f0aac89be3a1ed9cde8d0dce7a16b3c394b3a783c64ac49d8be058695656e04b`  
		Last Modified: Tue, 15 Dec 2026 20:44:53 GMT  
		Size: 508.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14-linux` - unknown; unknown

```console
$ docker pull nats@sha256:ce64f77e6aad392e6e7d50a3128161d00c0f6a4cba4eeb504378483c71624bfc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.8 KB (8751 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6f18f8b1c4bb152f3f9024772f900fc340be6b594deb5c4bc631bce30a5f49a8`

```dockerfile
```

-	Layers:
	-	`sha256:5a418e159c8854c930f2d2947f8abb184bf61919a2ef3b0d129417b5d759ec3c`  
		Last Modified: Tue, 15 Dec 2026 20:44:52 GMT  
		Size: 8.8 KB (8751 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14-linux` - linux; arm64 variant v8

```console
$ docker pull nats@sha256:ad76748e3a7449041e7bc6695cca45a8228a8cbc210307e8a2159871c0e36421
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6617440 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ffa5c10a29435207397d64a8d6d58bb829bb3185de38d7284ffb00ba4e48193`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 20:44:43 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 20:44:43 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 20:44:43 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:44:43 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:44:43 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 20:44:43 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:5a422b12fb56a76e61e5cd927b4b8ff3d587f8538b71c3469153f1e37433d0cc`  
		Last Modified: Tue, 15 Dec 2026 14:49:24 GMT  
		Size: 6.6 MB (6616930 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8badb9d1c4c5d484dd18263f437bf5a92c0dffae2c98189de44c90d166935777`  
		Last Modified: Tue, 15 Dec 2026 20:44:47 GMT  
		Size: 510.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14-linux` - unknown; unknown

```console
$ docker pull nats@sha256:cd1130105115759d0f07f80b22497bf56b941dc8136ca39c71d04319a75bd7bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.8 KB (8781 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8d9a205987b9098d0f2f5325e6e33ad40bf8f1446c5ab3f26072dce6ff229c22`

```dockerfile
```

-	Layers:
	-	`sha256:bde7d39a65dfcc85fcc439392519fe1b8a49105235119d8170e1fd09f1833d6c`  
		Last Modified: Tue, 15 Dec 2026 20:44:47 GMT  
		Size: 8.8 KB (8781 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14-linux` - linux; ppc64le

```console
$ docker pull nats@sha256:356caf97d8e3a6be048040a8b414c1a4660161200f2ad76022a05c9d559d9d71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.7 MB (6687784 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3415b82f8dcf892118052e7a6d673aab91e53165cd1caa844920e0c92c880aff`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 20:43:05 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 20:43:05 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 20:43:06 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:43:06 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:43:06 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 20:43:06 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:c1c891fa44fc2e80ce888f9170c210680f68d0b4b428e4964c8ea9c544029e62`  
		Last Modified: Tue, 15 Dec 2026 14:49:25 GMT  
		Size: 6.7 MB (6687275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de480d8d9fc43320a39d24d7a61b342396b87b98e0100fe314b6c5af058cda8f`  
		Last Modified: Tue, 15 Dec 2026 20:43:13 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14-linux` - unknown; unknown

```console
$ docker pull nats@sha256:c0d17db62ef3952a900443acd32861499ddaa80e6f93fbdae159bf83ce8186e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 KB (8722 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e3378daae915273faa3583be9d9a2f66dfdd5854fd532f6e5d6319937dcf79e4`

```dockerfile
```

-	Layers:
	-	`sha256:b792adab17d89d7500f69a6ff019d0f849df7beac5c27fbadd3165140a71405c`  
		Last Modified: Tue, 15 Dec 2026 20:43:13 GMT  
		Size: 8.7 KB (8722 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14-linux` - linux; s390x

```console
$ docker pull nats@sha256:d647acec25f7c4e13c4258ec3c396b19681d90ce976e67df10567ef34ecc6bdc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7105059 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d0d05c2695126eabe080c299a819ff438f64d42035aa9a24195b30d6c09447e8`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 22:57:26 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 22:57:26 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 22:57:29 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 22:57:29 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 22:57:29 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 22:57:29 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:e7987bee09f6db5bc97c91d1bce6d7e2567463abdea2c0cc1db1acddfae79f64`  
		Last Modified: Tue, 15 Dec 2026 14:49:27 GMT  
		Size: 7.1 MB (7104551 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4338af27521361311803031ad095afaf96fa66ba019f176dbc3da2b660f9c8f3`  
		Last Modified: Tue, 15 Dec 2026 22:57:53 GMT  
		Size: 508.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14-linux` - unknown; unknown

```console
$ docker pull nats@sha256:4b269559365df0c84caaca7dfaeb76bc90976b504ee608e702606dd8667e1c45
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 KB (8668 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cc2f9c9ca8098fb9d80c90dfe11c87a34fa35a7261a0e1440685a1bad2cc890f`

```dockerfile
```

-	Layers:
	-	`sha256:1a93014d37994bb04f209e273cca98a1da575f0f9805a908a584b296cee51fd3`  
		Last Modified: Tue, 15 Dec 2026 22:57:52 GMT  
		Size: 8.7 KB (8668 bytes)  
		MIME: application/vnd.in-toto+json

## `nats:2.14-nanoserver`

```console
$ docker pull nats@sha256:72bd9e8bf7c8f2b5f294f9fbf7581a19f999a7b9cd1f851c91455c80430ce81f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `nats:2.14-nanoserver` - windows version 10.0.20348.6019; amd64

```console
$ docker pull nats@sha256:72eb1260fa90240026e4081078caff18dfabf79a114022b658cfa00b0643c0a3
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **134.2 MB (134163267 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5a6460d29639bc182d1b6f90bb40b64a4644afdc632526401987c8a039f0e1ba`
-	Entrypoint: `["C:\\nats-server.exe"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 09 Dec 2026 16:15:48 GMT
RUN Apply image 10.0.20348.6019
# Tue, 15 Dec 2026 22:10:06 GMT
RUN cmd /S /C #(nop)  ENV NATS_DOCKERIZED=1
# Tue, 15 Dec 2026 22:12:15 GMT
RUN cmd /S /C #(nop) COPY file:6b14c2e34b1c60d782c57297449bb427efe53c957f64d51e0c6f60c94b608fa2 in C:\nats-server.exe 
# Tue, 15 Dec 2026 22:12:15 GMT
RUN cmd /S /C #(nop) COPY file:955816fff9b6400a43d9954c1d8f3dc8ab654bfbdf5936157955e3e678752b7b in C:\nats-server.conf 
# Tue, 15 Dec 2026 22:12:16 GMT
RUN cmd /S /C #(nop)  EXPOSE 4222 6222 8222
# Tue, 15 Dec 2026 22:12:16 GMT
RUN cmd /S /C #(nop)  ENTRYPOINT ["C:\\nats-server.exe"]
# Tue, 15 Dec 2026 22:12:17 GMT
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
	-	`sha256:388114050c548780d4d84626d8af8a79ad7c040d5c04002fce53e4b7eaae49a5`  
		Last Modified: Tue, 15 Dec 2026 22:12:24 GMT  
		Size: 7.5 MB (7502273 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8049186fccbff9bf6d787038e5fa0ed82c4149a8c1d52c0963ea1ab924fba876`  
		Last Modified: Tue, 15 Dec 2026 22:12:21 GMT  
		Size: 1.7 KB (1705 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2b0e8dbbfd5cee729b9f6ab1dc52961632ce16967d7fd1cade36e9d06c961d0c`  
		Last Modified: Tue, 15 Dec 2026 22:12:21 GMT  
		Size: 1.1 KB (1077 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:29c487b60363d44111413a5990c1bc07532482bfccb799398eb1244748802740`  
		Last Modified: Tue, 15 Dec 2026 22:12:21 GMT  
		Size: 1.1 KB (1076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4623428a75934dbf043988615df5bf06fabe74b42fa01f40abfaf0e8962c2781`  
		Last Modified: Tue, 15 Dec 2026 22:12:21 GMT  
		Size: 1.0 KB (1039 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

## `nats:2.14-nanoserver-ltsc2022`

```console
$ docker pull nats@sha256:72bd9e8bf7c8f2b5f294f9fbf7581a19f999a7b9cd1f851c91455c80430ce81f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `nats:2.14-nanoserver-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull nats@sha256:72eb1260fa90240026e4081078caff18dfabf79a114022b658cfa00b0643c0a3
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **134.2 MB (134163267 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5a6460d29639bc182d1b6f90bb40b64a4644afdc632526401987c8a039f0e1ba`
-	Entrypoint: `["C:\\nats-server.exe"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 09 Dec 2026 16:15:48 GMT
RUN Apply image 10.0.20348.6019
# Tue, 15 Dec 2026 22:10:06 GMT
RUN cmd /S /C #(nop)  ENV NATS_DOCKERIZED=1
# Tue, 15 Dec 2026 22:12:15 GMT
RUN cmd /S /C #(nop) COPY file:6b14c2e34b1c60d782c57297449bb427efe53c957f64d51e0c6f60c94b608fa2 in C:\nats-server.exe 
# Tue, 15 Dec 2026 22:12:15 GMT
RUN cmd /S /C #(nop) COPY file:955816fff9b6400a43d9954c1d8f3dc8ab654bfbdf5936157955e3e678752b7b in C:\nats-server.conf 
# Tue, 15 Dec 2026 22:12:16 GMT
RUN cmd /S /C #(nop)  EXPOSE 4222 6222 8222
# Tue, 15 Dec 2026 22:12:16 GMT
RUN cmd /S /C #(nop)  ENTRYPOINT ["C:\\nats-server.exe"]
# Tue, 15 Dec 2026 22:12:17 GMT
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
	-	`sha256:388114050c548780d4d84626d8af8a79ad7c040d5c04002fce53e4b7eaae49a5`  
		Last Modified: Tue, 15 Dec 2026 22:12:24 GMT  
		Size: 7.5 MB (7502273 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8049186fccbff9bf6d787038e5fa0ed82c4149a8c1d52c0963ea1ab924fba876`  
		Last Modified: Tue, 15 Dec 2026 22:12:21 GMT  
		Size: 1.7 KB (1705 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2b0e8dbbfd5cee729b9f6ab1dc52961632ce16967d7fd1cade36e9d06c961d0c`  
		Last Modified: Tue, 15 Dec 2026 22:12:21 GMT  
		Size: 1.1 KB (1077 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:29c487b60363d44111413a5990c1bc07532482bfccb799398eb1244748802740`  
		Last Modified: Tue, 15 Dec 2026 22:12:21 GMT  
		Size: 1.1 KB (1076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4623428a75934dbf043988615df5bf06fabe74b42fa01f40abfaf0e8962c2781`  
		Last Modified: Tue, 15 Dec 2026 22:12:21 GMT  
		Size: 1.0 KB (1039 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

## `nats:2.14-scratch`

```console
$ docker pull nats@sha256:e94f0178df64ac58e66dca36adcd28f4c457b2a50ae011721f6af6bfc6ad850d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 12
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

### `nats:2.14-scratch` - linux; amd64

```console
$ docker pull nats@sha256:e21e1256fc18674c56f8f8fbfc608a44a4f84a9bb4eee1d5d29294d13b9effa7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7307773 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b85fabc3ae9d609ef06a97c79c3bcea8dc617ec7acc9bd03401227c44dae2cd4`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 20:44:42 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 20:44:42 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 20:44:43 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:44:43 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:44:43 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 20:44:43 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:49acbc59f4d5cd47bcb5ee4adde7751b180c4997ff20dfbcc156a5b91ef0f7e5`  
		Last Modified: Tue, 15 Dec 2026 14:49:27 GMT  
		Size: 7.3 MB (7307263 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8badb9d1c4c5d484dd18263f437bf5a92c0dffae2c98189de44c90d166935777`  
		Last Modified: Tue, 15 Dec 2026 20:44:47 GMT  
		Size: 510.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14-scratch` - unknown; unknown

```console
$ docker pull nats@sha256:9566eaaf795f5e19f0786d4882d3f74ffdde2d2ae1908dca7d608fc8ed19fdf3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 KB (8668 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:824505a26f8205b480bee8419b48198244be450507d0552c6e93658076003b77`

```dockerfile
```

-	Layers:
	-	`sha256:d280be184589c49ba8de6724d26b0eddbd29c1bc7ebd0c7b7025b1b365603bed`  
		Last Modified: Tue, 15 Dec 2026 20:44:47 GMT  
		Size: 8.7 KB (8668 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14-scratch` - linux; arm variant v6

```console
$ docker pull nats@sha256:356f18d9eb966d499a56e25ada5673c067f0c73849d1cdcc5a47449b57571ac1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7061996 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:634638fe7a7ca22c117cd677f1ccd79490358df1a0decfdabc8f7c574faf8221`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 20:44:38 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 20:44:38 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 20:44:38 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:44:38 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:44:38 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 20:44:38 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:ca628b1d4099762952f53ea6ec93538982af72d24a5979f577354fd7de7ed096`  
		Last Modified: Tue, 15 Dec 2026 14:49:24 GMT  
		Size: 7.1 MB (7061487 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf7749fd8d8f5f7efa32bab3f088bcaca20b9c5be1da4cb3344c0b1ad2962680`  
		Last Modified: Tue, 15 Dec 2026 20:44:42 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14-scratch` - unknown; unknown

```console
$ docker pull nats@sha256:e28551552726602dc504a63d050123f15e4621cb9d791fca818c238d0840a4de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.8 KB (8751 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd255c5839971f9ffdae83274c6ed6e0b7426848be5a4c7e55733e52047a9120`

```dockerfile
```

-	Layers:
	-	`sha256:31064877aed423347a914bc68fb8344dd3323d8fceda543070151ba3dd2433e1`  
		Last Modified: Tue, 15 Dec 2026 20:44:42 GMT  
		Size: 8.8 KB (8751 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14-scratch` - linux; arm variant v7

```console
$ docker pull nats@sha256:86b6cf38dbaf4d6b6e335853350e427fdcfe72015a59d2d5b1cd1015fb7a5ab5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7051734 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:75fe77ded22144fdb105931cabe092d3e2dd5e38e7b2110abb1f15c1926a8144`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 20:44:48 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 20:44:48 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 20:44:48 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:44:48 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:44:48 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 20:44:48 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:dec00b7cc327d09125527553e10b84b79134881dcfda204d3929500a8f1fc183`  
		Last Modified: Tue, 15 Dec 2026 14:49:27 GMT  
		Size: 7.1 MB (7051226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f0aac89be3a1ed9cde8d0dce7a16b3c394b3a783c64ac49d8be058695656e04b`  
		Last Modified: Tue, 15 Dec 2026 20:44:53 GMT  
		Size: 508.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14-scratch` - unknown; unknown

```console
$ docker pull nats@sha256:ce64f77e6aad392e6e7d50a3128161d00c0f6a4cba4eeb504378483c71624bfc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.8 KB (8751 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6f18f8b1c4bb152f3f9024772f900fc340be6b594deb5c4bc631bce30a5f49a8`

```dockerfile
```

-	Layers:
	-	`sha256:5a418e159c8854c930f2d2947f8abb184bf61919a2ef3b0d129417b5d759ec3c`  
		Last Modified: Tue, 15 Dec 2026 20:44:52 GMT  
		Size: 8.8 KB (8751 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14-scratch` - linux; arm64 variant v8

```console
$ docker pull nats@sha256:ad76748e3a7449041e7bc6695cca45a8228a8cbc210307e8a2159871c0e36421
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6617440 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ffa5c10a29435207397d64a8d6d58bb829bb3185de38d7284ffb00ba4e48193`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 20:44:43 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 20:44:43 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 20:44:43 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:44:43 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:44:43 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 20:44:43 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:5a422b12fb56a76e61e5cd927b4b8ff3d587f8538b71c3469153f1e37433d0cc`  
		Last Modified: Tue, 15 Dec 2026 14:49:24 GMT  
		Size: 6.6 MB (6616930 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8badb9d1c4c5d484dd18263f437bf5a92c0dffae2c98189de44c90d166935777`  
		Last Modified: Tue, 15 Dec 2026 20:44:47 GMT  
		Size: 510.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14-scratch` - unknown; unknown

```console
$ docker pull nats@sha256:cd1130105115759d0f07f80b22497bf56b941dc8136ca39c71d04319a75bd7bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.8 KB (8781 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8d9a205987b9098d0f2f5325e6e33ad40bf8f1446c5ab3f26072dce6ff229c22`

```dockerfile
```

-	Layers:
	-	`sha256:bde7d39a65dfcc85fcc439392519fe1b8a49105235119d8170e1fd09f1833d6c`  
		Last Modified: Tue, 15 Dec 2026 20:44:47 GMT  
		Size: 8.8 KB (8781 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14-scratch` - linux; ppc64le

```console
$ docker pull nats@sha256:356caf97d8e3a6be048040a8b414c1a4660161200f2ad76022a05c9d559d9d71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.7 MB (6687784 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3415b82f8dcf892118052e7a6d673aab91e53165cd1caa844920e0c92c880aff`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 20:43:05 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 20:43:05 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 20:43:06 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:43:06 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:43:06 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 20:43:06 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:c1c891fa44fc2e80ce888f9170c210680f68d0b4b428e4964c8ea9c544029e62`  
		Last Modified: Tue, 15 Dec 2026 14:49:25 GMT  
		Size: 6.7 MB (6687275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de480d8d9fc43320a39d24d7a61b342396b87b98e0100fe314b6c5af058cda8f`  
		Last Modified: Tue, 15 Dec 2026 20:43:13 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14-scratch` - unknown; unknown

```console
$ docker pull nats@sha256:c0d17db62ef3952a900443acd32861499ddaa80e6f93fbdae159bf83ce8186e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 KB (8722 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e3378daae915273faa3583be9d9a2f66dfdd5854fd532f6e5d6319937dcf79e4`

```dockerfile
```

-	Layers:
	-	`sha256:b792adab17d89d7500f69a6ff019d0f849df7beac5c27fbadd3165140a71405c`  
		Last Modified: Tue, 15 Dec 2026 20:43:13 GMT  
		Size: 8.7 KB (8722 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14-scratch` - linux; s390x

```console
$ docker pull nats@sha256:d647acec25f7c4e13c4258ec3c396b19681d90ce976e67df10567ef34ecc6bdc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7105059 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d0d05c2695126eabe080c299a819ff438f64d42035aa9a24195b30d6c09447e8`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 22:57:26 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 22:57:26 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 22:57:29 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 22:57:29 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 22:57:29 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 22:57:29 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:e7987bee09f6db5bc97c91d1bce6d7e2567463abdea2c0cc1db1acddfae79f64`  
		Last Modified: Tue, 15 Dec 2026 14:49:27 GMT  
		Size: 7.1 MB (7104551 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4338af27521361311803031ad095afaf96fa66ba019f176dbc3da2b660f9c8f3`  
		Last Modified: Tue, 15 Dec 2026 22:57:53 GMT  
		Size: 508.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14-scratch` - unknown; unknown

```console
$ docker pull nats@sha256:4b269559365df0c84caaca7dfaeb76bc90976b504ee608e702606dd8667e1c45
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 KB (8668 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cc2f9c9ca8098fb9d80c90dfe11c87a34fa35a7261a0e1440685a1bad2cc890f`

```dockerfile
```

-	Layers:
	-	`sha256:1a93014d37994bb04f209e273cca98a1da575f0f9805a908a584b296cee51fd3`  
		Last Modified: Tue, 15 Dec 2026 22:57:52 GMT  
		Size: 8.7 KB (8668 bytes)  
		MIME: application/vnd.in-toto+json

## `nats:2.14-windowsservercore`

```console
$ docker pull nats@sha256:6ac9a3fe41c5ce6c55c0d135a6c77b7a3d380b939d17d018f16cb955a37e7334
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `nats:2.14-windowsservercore` - windows version 10.0.20348.6019; amd64

```console
$ docker pull nats@sha256:27d61e0edfaddbf38fe1c1e9645df4bd12bf83c0fae9b8b08b170339c0e57e5c
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2269548743 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c36489ebfd57c553bcac1cfd1e980afb42f39648d1228b8c8af2514c7b9e43ae`
-	Entrypoint: `["C:\\nats-server.exe"]`
-	Default Command: `["--config","nats-server.conf"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Tue, 15 Dec 2026 21:14:22 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop';]
# Tue, 15 Dec 2026 21:14:24 GMT
ENV NATS_DOCKERIZED=1
# Tue, 15 Dec 2026 21:23:04 GMT
ENV NATS_SERVER=2.14.11
# Tue, 15 Dec 2026 21:23:05 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Tue, 15 Dec 2026 21:23:05 GMT
ENV NATS_SERVER_DOWNLOAD=https://github.com/nats-io/nats-server/releases/download/v2.14.11/nats-server-v2.14.11-windows-amd64.zip
# Tue, 15 Dec 2026 21:23:06 GMT
ENV NATS_SERVER_SHASUM=9e95b15abe3cb667900a497a29daffd27b455cfd49c1e2382600743f1c1bc4ec
# Tue, 15 Dec 2026 21:23:11 GMT
RUN Set-PSDebug -Trace 2
# Tue, 15 Dec 2026 21:23:23 GMT
RUN Write-Host ('downloading from {0} ...' -f $env:NATS_SERVER_DOWNLOAD); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:NATS_SERVER_DOWNLOAD -OutFile nats.zip; 		Write-Host ('verifying sha256 ({0}) ...' -f $env:NATS_SERVER_SHASUM); 	if ((Get-FileHash nats.zip -Algorithm sha256).Hash -ne $env:NATS_SERVER_SHASUM) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 	Write-Host 'extracting nats.zip'; 	Expand-Archive -Path 'nats.zip' -DestinationPath .; 		Write-Host 'copying binary'; 	Copy-Item nats-server-v*/nats-server.exe -Destination C:\\nats-server.exe; 		Write-Host 'cleaning up'; 	Remove-Item -Force nats.zip; 	Remove-Item -Recurse -Force nats-server-v*; 		Write-Host 'complete.';
# Tue, 15 Dec 2026 21:23:24 GMT
COPY file:955816fff9b6400a43d9954c1d8f3dc8ab654bfbdf5936157955e3e678752b7b in C:\nats-server.conf 
# Tue, 15 Dec 2026 21:23:25 GMT
EXPOSE 4222 6222 8222
# Tue, 15 Dec 2026 21:23:25 GMT
ENTRYPOINT ["C:\\nats-server.exe"]
# Tue, 15 Dec 2026 21:23:26 GMT
CMD ["--config" "nats-server.conf"]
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
	-	`sha256:2143a7ca7c5b100e5db8a34e22fd4866f12493dd9073a432adaf241162572dfb`  
		Last Modified: Tue, 15 Dec 2026 21:15:40 GMT  
		Size: 1.3 KB (1315 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1d10ce1bca8257a6960303e4319287f9668413a5cdce335b6b18fee51be0f988`  
		Last Modified: Tue, 15 Dec 2026 21:15:40 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:aedf59f6e17d3c108de1132f823b54d4b32f1f599f91cd1ab9e7050f6338a6b9`  
		Last Modified: Tue, 15 Dec 2026 21:23:33 GMT  
		Size: 1.3 KB (1322 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f228f8e2f5242e823634b939b9f45617a51a45eb5ae20719fba5aeb525ccdedc`  
		Last Modified: Tue, 15 Dec 2026 21:23:32 GMT  
		Size: 1.3 KB (1297 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cfdbf781d4ee86ab731664fc2a06d03b4a402733523be078802449762cb4698b`  
		Last Modified: Tue, 15 Dec 2026 21:23:32 GMT  
		Size: 1.3 KB (1295 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:93c43962f646ae7cf461bb7ee806940d5f80ef4c7f98dda433668bcea058ee9d`  
		Last Modified: Tue, 15 Dec 2026 21:23:32 GMT  
		Size: 1.3 KB (1291 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:332fef25cd4ba015d89689c127fafafc34fe7ce034790eb49de1132869d93997`  
		Last Modified: Tue, 15 Dec 2026 21:23:32 GMT  
		Size: 338.4 KB (338440 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:741b1b21563c217e621201fb600d03f2cc3b40fb6c92f2663f41514051d236fa`  
		Last Modified: Tue, 15 Dec 2026 21:23:34 GMT  
		Size: 7.8 MB (7833781 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7b1cc3e48e7c1fb0c69d2f1dca19bdd0599319189ac1b891fa932f3b8e55d054`  
		Last Modified: Tue, 15 Dec 2026 21:23:30 GMT  
		Size: 1.9 KB (1857 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:58d4503c16b8fbde8d92fe39843a25abfb723cbf6e8bb5b9461150378e5f1b43`  
		Last Modified: Tue, 15 Dec 2026 21:23:30 GMT  
		Size: 1.3 KB (1330 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:df8f1b6bef9adf11b6be03b9d82992a423097f44bd988417a90cbc2c49cca44d`  
		Last Modified: Tue, 15 Dec 2026 21:23:30 GMT  
		Size: 1.3 KB (1338 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c5212fcb5999ea30a1ab304355a234111467f4c2836f87bd4f717808c3aae275`  
		Last Modified: Tue, 15 Dec 2026 21:23:30 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

## `nats:2.14-windowsservercore-ltsc2022`

```console
$ docker pull nats@sha256:6ac9a3fe41c5ce6c55c0d135a6c77b7a3d380b939d17d018f16cb955a37e7334
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `nats:2.14-windowsservercore-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull nats@sha256:27d61e0edfaddbf38fe1c1e9645df4bd12bf83c0fae9b8b08b170339c0e57e5c
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2269548743 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c36489ebfd57c553bcac1cfd1e980afb42f39648d1228b8c8af2514c7b9e43ae`
-	Entrypoint: `["C:\\nats-server.exe"]`
-	Default Command: `["--config","nats-server.conf"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Tue, 15 Dec 2026 21:14:22 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop';]
# Tue, 15 Dec 2026 21:14:24 GMT
ENV NATS_DOCKERIZED=1
# Tue, 15 Dec 2026 21:23:04 GMT
ENV NATS_SERVER=2.14.11
# Tue, 15 Dec 2026 21:23:05 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Tue, 15 Dec 2026 21:23:05 GMT
ENV NATS_SERVER_DOWNLOAD=https://github.com/nats-io/nats-server/releases/download/v2.14.11/nats-server-v2.14.11-windows-amd64.zip
# Tue, 15 Dec 2026 21:23:06 GMT
ENV NATS_SERVER_SHASUM=9e95b15abe3cb667900a497a29daffd27b455cfd49c1e2382600743f1c1bc4ec
# Tue, 15 Dec 2026 21:23:11 GMT
RUN Set-PSDebug -Trace 2
# Tue, 15 Dec 2026 21:23:23 GMT
RUN Write-Host ('downloading from {0} ...' -f $env:NATS_SERVER_DOWNLOAD); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:NATS_SERVER_DOWNLOAD -OutFile nats.zip; 		Write-Host ('verifying sha256 ({0}) ...' -f $env:NATS_SERVER_SHASUM); 	if ((Get-FileHash nats.zip -Algorithm sha256).Hash -ne $env:NATS_SERVER_SHASUM) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 	Write-Host 'extracting nats.zip'; 	Expand-Archive -Path 'nats.zip' -DestinationPath .; 		Write-Host 'copying binary'; 	Copy-Item nats-server-v*/nats-server.exe -Destination C:\\nats-server.exe; 		Write-Host 'cleaning up'; 	Remove-Item -Force nats.zip; 	Remove-Item -Recurse -Force nats-server-v*; 		Write-Host 'complete.';
# Tue, 15 Dec 2026 21:23:24 GMT
COPY file:955816fff9b6400a43d9954c1d8f3dc8ab654bfbdf5936157955e3e678752b7b in C:\nats-server.conf 
# Tue, 15 Dec 2026 21:23:25 GMT
EXPOSE 4222 6222 8222
# Tue, 15 Dec 2026 21:23:25 GMT
ENTRYPOINT ["C:\\nats-server.exe"]
# Tue, 15 Dec 2026 21:23:26 GMT
CMD ["--config" "nats-server.conf"]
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
	-	`sha256:2143a7ca7c5b100e5db8a34e22fd4866f12493dd9073a432adaf241162572dfb`  
		Last Modified: Tue, 15 Dec 2026 21:15:40 GMT  
		Size: 1.3 KB (1315 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1d10ce1bca8257a6960303e4319287f9668413a5cdce335b6b18fee51be0f988`  
		Last Modified: Tue, 15 Dec 2026 21:15:40 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:aedf59f6e17d3c108de1132f823b54d4b32f1f599f91cd1ab9e7050f6338a6b9`  
		Last Modified: Tue, 15 Dec 2026 21:23:33 GMT  
		Size: 1.3 KB (1322 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f228f8e2f5242e823634b939b9f45617a51a45eb5ae20719fba5aeb525ccdedc`  
		Last Modified: Tue, 15 Dec 2026 21:23:32 GMT  
		Size: 1.3 KB (1297 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cfdbf781d4ee86ab731664fc2a06d03b4a402733523be078802449762cb4698b`  
		Last Modified: Tue, 15 Dec 2026 21:23:32 GMT  
		Size: 1.3 KB (1295 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:93c43962f646ae7cf461bb7ee806940d5f80ef4c7f98dda433668bcea058ee9d`  
		Last Modified: Tue, 15 Dec 2026 21:23:32 GMT  
		Size: 1.3 KB (1291 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:332fef25cd4ba015d89689c127fafafc34fe7ce034790eb49de1132869d93997`  
		Last Modified: Tue, 15 Dec 2026 21:23:32 GMT  
		Size: 338.4 KB (338440 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:741b1b21563c217e621201fb600d03f2cc3b40fb6c92f2663f41514051d236fa`  
		Last Modified: Tue, 15 Dec 2026 21:23:34 GMT  
		Size: 7.8 MB (7833781 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7b1cc3e48e7c1fb0c69d2f1dca19bdd0599319189ac1b891fa932f3b8e55d054`  
		Last Modified: Tue, 15 Dec 2026 21:23:30 GMT  
		Size: 1.9 KB (1857 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:58d4503c16b8fbde8d92fe39843a25abfb723cbf6e8bb5b9461150378e5f1b43`  
		Last Modified: Tue, 15 Dec 2026 21:23:30 GMT  
		Size: 1.3 KB (1330 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:df8f1b6bef9adf11b6be03b9d82992a423097f44bd988417a90cbc2c49cca44d`  
		Last Modified: Tue, 15 Dec 2026 21:23:30 GMT  
		Size: 1.3 KB (1338 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c5212fcb5999ea30a1ab304355a234111467f4c2836f87bd4f717808c3aae275`  
		Last Modified: Tue, 15 Dec 2026 21:23:30 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

## `nats:2.14.11`

```console
$ docker pull nats@sha256:d9fa735647368c164936569d207ce0e134602f1a135d67d9662b0a125222e675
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

### `nats:2.14.11` - linux; amd64

```console
$ docker pull nats@sha256:e21e1256fc18674c56f8f8fbfc608a44a4f84a9bb4eee1d5d29294d13b9effa7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7307773 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b85fabc3ae9d609ef06a97c79c3bcea8dc617ec7acc9bd03401227c44dae2cd4`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 20:44:42 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 20:44:42 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 20:44:43 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:44:43 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:44:43 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 20:44:43 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:49acbc59f4d5cd47bcb5ee4adde7751b180c4997ff20dfbcc156a5b91ef0f7e5`  
		Last Modified: Tue, 15 Dec 2026 14:49:27 GMT  
		Size: 7.3 MB (7307263 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8badb9d1c4c5d484dd18263f437bf5a92c0dffae2c98189de44c90d166935777`  
		Last Modified: Tue, 15 Dec 2026 20:44:47 GMT  
		Size: 510.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11` - unknown; unknown

```console
$ docker pull nats@sha256:9566eaaf795f5e19f0786d4882d3f74ffdde2d2ae1908dca7d608fc8ed19fdf3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 KB (8668 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:824505a26f8205b480bee8419b48198244be450507d0552c6e93658076003b77`

```dockerfile
```

-	Layers:
	-	`sha256:d280be184589c49ba8de6724d26b0eddbd29c1bc7ebd0c7b7025b1b365603bed`  
		Last Modified: Tue, 15 Dec 2026 20:44:47 GMT  
		Size: 8.7 KB (8668 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14.11` - linux; arm variant v6

```console
$ docker pull nats@sha256:356f18d9eb966d499a56e25ada5673c067f0c73849d1cdcc5a47449b57571ac1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7061996 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:634638fe7a7ca22c117cd677f1ccd79490358df1a0decfdabc8f7c574faf8221`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 20:44:38 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 20:44:38 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 20:44:38 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:44:38 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:44:38 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 20:44:38 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:ca628b1d4099762952f53ea6ec93538982af72d24a5979f577354fd7de7ed096`  
		Last Modified: Tue, 15 Dec 2026 14:49:24 GMT  
		Size: 7.1 MB (7061487 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf7749fd8d8f5f7efa32bab3f088bcaca20b9c5be1da4cb3344c0b1ad2962680`  
		Last Modified: Tue, 15 Dec 2026 20:44:42 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11` - unknown; unknown

```console
$ docker pull nats@sha256:e28551552726602dc504a63d050123f15e4621cb9d791fca818c238d0840a4de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.8 KB (8751 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd255c5839971f9ffdae83274c6ed6e0b7426848be5a4c7e55733e52047a9120`

```dockerfile
```

-	Layers:
	-	`sha256:31064877aed423347a914bc68fb8344dd3323d8fceda543070151ba3dd2433e1`  
		Last Modified: Tue, 15 Dec 2026 20:44:42 GMT  
		Size: 8.8 KB (8751 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14.11` - linux; arm variant v7

```console
$ docker pull nats@sha256:86b6cf38dbaf4d6b6e335853350e427fdcfe72015a59d2d5b1cd1015fb7a5ab5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7051734 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:75fe77ded22144fdb105931cabe092d3e2dd5e38e7b2110abb1f15c1926a8144`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 20:44:48 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 20:44:48 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 20:44:48 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:44:48 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:44:48 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 20:44:48 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:dec00b7cc327d09125527553e10b84b79134881dcfda204d3929500a8f1fc183`  
		Last Modified: Tue, 15 Dec 2026 14:49:27 GMT  
		Size: 7.1 MB (7051226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f0aac89be3a1ed9cde8d0dce7a16b3c394b3a783c64ac49d8be058695656e04b`  
		Last Modified: Tue, 15 Dec 2026 20:44:53 GMT  
		Size: 508.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11` - unknown; unknown

```console
$ docker pull nats@sha256:ce64f77e6aad392e6e7d50a3128161d00c0f6a4cba4eeb504378483c71624bfc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.8 KB (8751 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6f18f8b1c4bb152f3f9024772f900fc340be6b594deb5c4bc631bce30a5f49a8`

```dockerfile
```

-	Layers:
	-	`sha256:5a418e159c8854c930f2d2947f8abb184bf61919a2ef3b0d129417b5d759ec3c`  
		Last Modified: Tue, 15 Dec 2026 20:44:52 GMT  
		Size: 8.8 KB (8751 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14.11` - linux; arm64 variant v8

```console
$ docker pull nats@sha256:ad76748e3a7449041e7bc6695cca45a8228a8cbc210307e8a2159871c0e36421
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6617440 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ffa5c10a29435207397d64a8d6d58bb829bb3185de38d7284ffb00ba4e48193`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 20:44:43 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 20:44:43 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 20:44:43 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:44:43 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:44:43 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 20:44:43 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:5a422b12fb56a76e61e5cd927b4b8ff3d587f8538b71c3469153f1e37433d0cc`  
		Last Modified: Tue, 15 Dec 2026 14:49:24 GMT  
		Size: 6.6 MB (6616930 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8badb9d1c4c5d484dd18263f437bf5a92c0dffae2c98189de44c90d166935777`  
		Last Modified: Tue, 15 Dec 2026 20:44:47 GMT  
		Size: 510.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11` - unknown; unknown

```console
$ docker pull nats@sha256:cd1130105115759d0f07f80b22497bf56b941dc8136ca39c71d04319a75bd7bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.8 KB (8781 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8d9a205987b9098d0f2f5325e6e33ad40bf8f1446c5ab3f26072dce6ff229c22`

```dockerfile
```

-	Layers:
	-	`sha256:bde7d39a65dfcc85fcc439392519fe1b8a49105235119d8170e1fd09f1833d6c`  
		Last Modified: Tue, 15 Dec 2026 20:44:47 GMT  
		Size: 8.8 KB (8781 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14.11` - linux; ppc64le

```console
$ docker pull nats@sha256:356caf97d8e3a6be048040a8b414c1a4660161200f2ad76022a05c9d559d9d71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.7 MB (6687784 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3415b82f8dcf892118052e7a6d673aab91e53165cd1caa844920e0c92c880aff`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 20:43:05 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 20:43:05 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 20:43:06 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:43:06 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:43:06 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 20:43:06 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:c1c891fa44fc2e80ce888f9170c210680f68d0b4b428e4964c8ea9c544029e62`  
		Last Modified: Tue, 15 Dec 2026 14:49:25 GMT  
		Size: 6.7 MB (6687275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de480d8d9fc43320a39d24d7a61b342396b87b98e0100fe314b6c5af058cda8f`  
		Last Modified: Tue, 15 Dec 2026 20:43:13 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11` - unknown; unknown

```console
$ docker pull nats@sha256:c0d17db62ef3952a900443acd32861499ddaa80e6f93fbdae159bf83ce8186e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 KB (8722 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e3378daae915273faa3583be9d9a2f66dfdd5854fd532f6e5d6319937dcf79e4`

```dockerfile
```

-	Layers:
	-	`sha256:b792adab17d89d7500f69a6ff019d0f849df7beac5c27fbadd3165140a71405c`  
		Last Modified: Tue, 15 Dec 2026 20:43:13 GMT  
		Size: 8.7 KB (8722 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14.11` - linux; s390x

```console
$ docker pull nats@sha256:d647acec25f7c4e13c4258ec3c396b19681d90ce976e67df10567ef34ecc6bdc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7105059 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d0d05c2695126eabe080c299a819ff438f64d42035aa9a24195b30d6c09447e8`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 22:57:26 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 22:57:26 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 22:57:29 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 22:57:29 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 22:57:29 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 22:57:29 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:e7987bee09f6db5bc97c91d1bce6d7e2567463abdea2c0cc1db1acddfae79f64`  
		Last Modified: Tue, 15 Dec 2026 14:49:27 GMT  
		Size: 7.1 MB (7104551 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4338af27521361311803031ad095afaf96fa66ba019f176dbc3da2b660f9c8f3`  
		Last Modified: Tue, 15 Dec 2026 22:57:53 GMT  
		Size: 508.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11` - unknown; unknown

```console
$ docker pull nats@sha256:4b269559365df0c84caaca7dfaeb76bc90976b504ee608e702606dd8667e1c45
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 KB (8668 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cc2f9c9ca8098fb9d80c90dfe11c87a34fa35a7261a0e1440685a1bad2cc890f`

```dockerfile
```

-	Layers:
	-	`sha256:1a93014d37994bb04f209e273cca98a1da575f0f9805a908a584b296cee51fd3`  
		Last Modified: Tue, 15 Dec 2026 22:57:52 GMT  
		Size: 8.7 KB (8668 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14.11` - windows version 10.0.20348.6019; amd64

```console
$ docker pull nats@sha256:72eb1260fa90240026e4081078caff18dfabf79a114022b658cfa00b0643c0a3
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **134.2 MB (134163267 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5a6460d29639bc182d1b6f90bb40b64a4644afdc632526401987c8a039f0e1ba`
-	Entrypoint: `["C:\\nats-server.exe"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 09 Dec 2026 16:15:48 GMT
RUN Apply image 10.0.20348.6019
# Tue, 15 Dec 2026 22:10:06 GMT
RUN cmd /S /C #(nop)  ENV NATS_DOCKERIZED=1
# Tue, 15 Dec 2026 22:12:15 GMT
RUN cmd /S /C #(nop) COPY file:6b14c2e34b1c60d782c57297449bb427efe53c957f64d51e0c6f60c94b608fa2 in C:\nats-server.exe 
# Tue, 15 Dec 2026 22:12:15 GMT
RUN cmd /S /C #(nop) COPY file:955816fff9b6400a43d9954c1d8f3dc8ab654bfbdf5936157955e3e678752b7b in C:\nats-server.conf 
# Tue, 15 Dec 2026 22:12:16 GMT
RUN cmd /S /C #(nop)  EXPOSE 4222 6222 8222
# Tue, 15 Dec 2026 22:12:16 GMT
RUN cmd /S /C #(nop)  ENTRYPOINT ["C:\\nats-server.exe"]
# Tue, 15 Dec 2026 22:12:17 GMT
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
	-	`sha256:388114050c548780d4d84626d8af8a79ad7c040d5c04002fce53e4b7eaae49a5`  
		Last Modified: Tue, 15 Dec 2026 22:12:24 GMT  
		Size: 7.5 MB (7502273 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8049186fccbff9bf6d787038e5fa0ed82c4149a8c1d52c0963ea1ab924fba876`  
		Last Modified: Tue, 15 Dec 2026 22:12:21 GMT  
		Size: 1.7 KB (1705 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2b0e8dbbfd5cee729b9f6ab1dc52961632ce16967d7fd1cade36e9d06c961d0c`  
		Last Modified: Tue, 15 Dec 2026 22:12:21 GMT  
		Size: 1.1 KB (1077 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:29c487b60363d44111413a5990c1bc07532482bfccb799398eb1244748802740`  
		Last Modified: Tue, 15 Dec 2026 22:12:21 GMT  
		Size: 1.1 KB (1076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4623428a75934dbf043988615df5bf06fabe74b42fa01f40abfaf0e8962c2781`  
		Last Modified: Tue, 15 Dec 2026 22:12:21 GMT  
		Size: 1.0 KB (1039 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

## `nats:2.14.11-alpine`

```console
$ docker pull nats@sha256:bbfc32a05f344e69c7c59b1ddd97e32aecef98a5830f7150391c7fc24e0d9b95
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 12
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

### `nats:2.14.11-alpine` - linux; amd64

```console
$ docker pull nats@sha256:8c0c263f9d37edb2afc799f4079a1db1bce5083e316aa01a761a75fe6d14a02b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.6 MB (11591641 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ddb4425ac92cf2718c06b6d058afd8e7f0a43bd27dba76bd279a400828da6480`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:33:34 GMT
ENV NATS_SERVER=2.14.11
# Tue, 15 Dec 2026 20:33:34 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Tue, 15 Dec 2026 20:33:34 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:33:34 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:33:34 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:33:34 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:33:34 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:33:34 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6681315da86a00ac1360d3d0333635e050e38ccbcca066a017bbf9c52925c84d`  
		Last Modified: Tue, 15 Dec 2026 20:33:39 GMT  
		Size: 7.7 MB (7720588 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01d3366f4c76567c2b04b3b97b4a7467fbe7fcf9d2e060df941c98b895384915`  
		Last Modified: Tue, 15 Dec 2026 20:33:39 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7bf12b798a4292160d19a7afa6da8bc7edc85de5a528d74a81b36986e8e32290`  
		Last Modified: Tue, 15 Dec 2026 20:33:39 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:7cbdef47f50cd1c992abe78676aa0b4a2cb07dac249c85861a6f5fdbee5de5b4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.2 KB (14209 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fd74e3e9a6719867cf04d5ce2f32e349eb38e72cd423e50db4353e3aef1f5dc6`

```dockerfile
```

-	Layers:
	-	`sha256:13d4cd0ca34026470a0904f48c0de3b7b39ecf4efb8a65b49445a547f726f00d`  
		Last Modified: Tue, 15 Dec 2026 20:33:39 GMT  
		Size: 14.2 KB (14209 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14.11-alpine` - linux; arm variant v6

```console
$ docker pull nats@sha256:a8c238b66247f185fbe916eeae049556cf0c239a2ed4d5103573ce62e8422abf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.1 MB (11056611 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a5a34945fe33bf3fbb4b146af819b2ccb1cf055577b43e06fcac68e63898a262`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:26:46 GMT
ENV NATS_SERVER=2.14.11
# Tue, 15 Dec 2026 20:26:46 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Tue, 15 Dec 2026 20:26:46 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:26:46 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:26:47 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:26:47 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:26:47 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:26:47 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:802186eca735b433ece857cdf3657ac7cd0efabae2735939e4d422592434dbac`  
		Last Modified: Tue, 15 Dec 2026 20:26:51 GMT  
		Size: 7.5 MB (7477437 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:368615992539f1eec9e062ab9a8d0bb8f2494efb181ecf0b7221df050a4136b2`  
		Last Modified: Tue, 15 Dec 2026 20:26:51 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3ff9b056851a1053a901c68a35e47a7d80a7a3a8c852a2a54c5feaeec8a7285`  
		Last Modified: Tue, 15 Dec 2026 20:26:51 GMT  
		Size: 410.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:ac6ed3e37865b7d10a2bb606745783212737ee13d0d4cd8363ded2b5e5358b5f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.3 KB (14289 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:325fc038d8d694ab52adbc7d404b48573f678d894283ed8744c83e7ddd11704d`

```dockerfile
```

-	Layers:
	-	`sha256:64cf07eff2dd0b6e6a800e6a8298c83779ec974d7ef39e0e4fc9dd6ef8411128`  
		Last Modified: Tue, 15 Dec 2026 20:26:51 GMT  
		Size: 14.3 KB (14289 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14.11-alpine` - linux; arm variant v7

```console
$ docker pull nats@sha256:3db025e1a30d19c3a3551e75c1110b0fc88f18c666cb853a14feb11015b8405c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.8 MB (10752909 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4eb397a78a05897ee247a2c791a3529ebdbc54bc25f280a9af6cba37a1b4fd0f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:25:39 GMT
ENV NATS_SERVER=2.14.11
# Tue, 15 Dec 2026 20:25:39 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Tue, 15 Dec 2026 20:25:39 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:25:39 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:25:39 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:25:39 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:25:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:25:39 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:625d94594761154890e58ef138754b6d04c92441864f1368bdb81c41c7618b1a`  
		Last Modified: Tue, 15 Dec 2026 20:25:43 GMT  
		Size: 7.5 MB (7466423 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e5d71d54fc26d140f22731077ff485baa9b2eca30630485a92cc21218254245`  
		Last Modified: Tue, 15 Dec 2026 20:25:43 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b5bfa03d2fc2f200e3b621208ef76238827d6a1f5fcfd489fd9a4f4f5c4b47b`  
		Last Modified: Tue, 15 Dec 2026 20:25:43 GMT  
		Size: 410.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:5daf8547cb97ee623bd5649cb2de19ced98e5c690ad72b280f92ea409fa01eb5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.3 KB (14289 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c2deba24ad9a4d35418d2aad76cb0339aca063155d8b4dcb0e4ac53b8714a5b6`

```dockerfile
```

-	Layers:
	-	`sha256:58b7f1cfec702a56453eba6e39acbe073f34490ee0eaadaf33b09f58f9c18891`  
		Last Modified: Tue, 15 Dec 2026 20:25:43 GMT  
		Size: 14.3 KB (14289 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14.11-alpine` - linux; arm64 variant v8

```console
$ docker pull nats@sha256:d73deb13726bce51d8835194a9dc19c22a559a9c7c0195e97bfafdb53e8233d4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.2 MB (11239325 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6419c60e07833066d67fefc787497fc4cd2174c67dfca56cb4302729bb74046b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:34:07 GMT
ENV NATS_SERVER=2.14.11
# Tue, 15 Dec 2026 20:34:07 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Tue, 15 Dec 2026 20:34:07 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:34:07 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:34:07 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:34:07 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:34:07 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:34:07 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a64f16d3b50d67d0341cd66762967f6a566506796255a4553fab605ec3154832`  
		Last Modified: Tue, 15 Dec 2026 20:34:12 GMT  
		Size: 7.0 MB (7033036 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:136334a46d4be2bce01e484bc655bce478588d9c3f766b889fe89456261b89f2`  
		Last Modified: Tue, 15 Dec 2026 20:34:11 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3004d54948502cb46bd9c37326921df8e55a6af97a34b39c35a97d78b6e8279f`  
		Last Modified: Tue, 15 Dec 2026 20:34:11 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:4e99c9fcf5d376f0d71782223c0357802ff9701a38524b69413341d9206de4db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.3 KB (14313 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8527eee8207abde0c5235ce5061f3d7a4566efa848e027b5d8ebf37ce2cd1850`

```dockerfile
```

-	Layers:
	-	`sha256:31c7cce074492590144e6080560779bdd77778755a734278ae9cd346790cb0ec`  
		Last Modified: Tue, 15 Dec 2026 20:34:11 GMT  
		Size: 14.3 KB (14313 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14.11-alpine` - linux; ppc64le

```console
$ docker pull nats@sha256:bafae11bc5f455a375d8a0f14983250bae5106b0b5b427d6767a45fc1dfc2fad
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.9 MB (10941598 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5826a7de1f9fc97a19438225c16a85e99865d7ab465e512f837dc5a4a0bc9df`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:46:28 GMT
ADD alpine-minirootfs-3.25.0-ppc64le.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:46:28 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:24:10 GMT
ENV NATS_SERVER=2.14.11
# Tue, 15 Dec 2026 20:24:10 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Tue, 15 Dec 2026 20:24:10 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:24:11 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:24:12 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:24:12 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:24:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:24:12 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:27566861a3922d00c54c643ab0ecde690b5e51cfc5481300eed1d56fdbc4a6d9`  
		Last Modified: Fri, 04 Dec 2026 01:46:40 GMT  
		Size: 3.8 MB (3837217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05b356b1fc18f1eb9d3d837ee4afbb35011acefa64f65d0db86357cdeeb6ca3c`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 7.1 MB (7103410 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99d407bd5916e7f9304e2b279f12e5dc757103e5420c5021e745dcbd941865ec`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 561.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ee8dbf6f13b953dece7ff49b84c1b5742acdd39379cc605db7e0cb5b14f1569`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 410.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:ab7ae8df771c579dbe1b777f40aca9c127e332e0322d30180a3b801a8cc507e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.3 KB (14253 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3edccd38b641a44689319e00414aa63c937903789793763d9459b41ec2ce353f`

```dockerfile
```

-	Layers:
	-	`sha256:c4a2e2cc7a6b7aee6fd6f58e4e2ca9380868604c9608311757807de70966f8e6`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 14.3 KB (14253 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14.11-alpine` - linux; s390x

```console
$ docker pull nats@sha256:ee31ff1edaeb9cc933bceaca39d2ebda48002025c4e648291a9fa085417df681
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.2 MB (11249691 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:42b80d62636b5411fdd64f82ccf93c7d2ec4c00d7e4ba9caa27efe2d500512ac`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 02:02:01 GMT
ADD alpine-minirootfs-3.25.0-s390x.tar.gz / # buildkit
# Fri, 04 Dec 2026 02:02:01 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 22:22:20 GMT
ENV NATS_SERVER=2.14.11
# Tue, 15 Dec 2026 22:22:20 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Tue, 15 Dec 2026 22:22:20 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 22:22:23 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 22:22:26 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 22:22:26 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 22:22:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 22:22:26 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:678dd8ae712dc370f8fc08deb563042dd55cacf36703086c9c76cd928e23b4f2`  
		Last Modified: Fri, 04 Dec 2026 02:02:55 GMT  
		Size: 3.7 MB (3729409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:495f45dd7bb0a1962d4794270aaba51f9bb162e80278fa671d2da00b55656ac9`  
		Last Modified: Tue, 15 Dec 2026 22:22:56 GMT  
		Size: 7.5 MB (7519311 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:481faf19e1dfe33ce07f24bdb921225b35fdf5844a2981e2afb5858e73befeee`  
		Last Modified: Tue, 15 Dec 2026 22:22:55 GMT  
		Size: 561.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25778bc79a706104a329711ff769e6324f2af83c1c9dffa6ca5a3cbff8036a72`  
		Last Modified: Tue, 15 Dec 2026 22:22:55 GMT  
		Size: 410.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:12779847b37f41f976c8d892b3ae841eac36bc6b7f9941076f5d65722bec86ba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.2 KB (14209 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:28997d517dcad4b49e5230c4f6c3e6ca7dee3fef8aca4c3c35afb17834aa80b5`

```dockerfile
```

-	Layers:
	-	`sha256:4d893afdeb42a117b315fbf3d327a393443edf04eb420de0c9f6621928239cd3`  
		Last Modified: Tue, 15 Dec 2026 22:22:55 GMT  
		Size: 14.2 KB (14209 bytes)  
		MIME: application/vnd.in-toto+json

## `nats:2.14.11-alpine3.25`

```console
$ docker pull nats@sha256:bbfc32a05f344e69c7c59b1ddd97e32aecef98a5830f7150391c7fc24e0d9b95
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 12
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

### `nats:2.14.11-alpine3.25` - linux; amd64

```console
$ docker pull nats@sha256:8c0c263f9d37edb2afc799f4079a1db1bce5083e316aa01a761a75fe6d14a02b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.6 MB (11591641 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ddb4425ac92cf2718c06b6d058afd8e7f0a43bd27dba76bd279a400828da6480`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:33:34 GMT
ENV NATS_SERVER=2.14.11
# Tue, 15 Dec 2026 20:33:34 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Tue, 15 Dec 2026 20:33:34 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:33:34 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:33:34 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:33:34 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:33:34 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:33:34 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6681315da86a00ac1360d3d0333635e050e38ccbcca066a017bbf9c52925c84d`  
		Last Modified: Tue, 15 Dec 2026 20:33:39 GMT  
		Size: 7.7 MB (7720588 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01d3366f4c76567c2b04b3b97b4a7467fbe7fcf9d2e060df941c98b895384915`  
		Last Modified: Tue, 15 Dec 2026 20:33:39 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7bf12b798a4292160d19a7afa6da8bc7edc85de5a528d74a81b36986e8e32290`  
		Last Modified: Tue, 15 Dec 2026 20:33:39 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:7cbdef47f50cd1c992abe78676aa0b4a2cb07dac249c85861a6f5fdbee5de5b4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.2 KB (14209 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fd74e3e9a6719867cf04d5ce2f32e349eb38e72cd423e50db4353e3aef1f5dc6`

```dockerfile
```

-	Layers:
	-	`sha256:13d4cd0ca34026470a0904f48c0de3b7b39ecf4efb8a65b49445a547f726f00d`  
		Last Modified: Tue, 15 Dec 2026 20:33:39 GMT  
		Size: 14.2 KB (14209 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14.11-alpine3.25` - linux; arm variant v6

```console
$ docker pull nats@sha256:a8c238b66247f185fbe916eeae049556cf0c239a2ed4d5103573ce62e8422abf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.1 MB (11056611 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a5a34945fe33bf3fbb4b146af819b2ccb1cf055577b43e06fcac68e63898a262`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:26:46 GMT
ENV NATS_SERVER=2.14.11
# Tue, 15 Dec 2026 20:26:46 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Tue, 15 Dec 2026 20:26:46 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:26:46 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:26:47 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:26:47 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:26:47 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:26:47 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:802186eca735b433ece857cdf3657ac7cd0efabae2735939e4d422592434dbac`  
		Last Modified: Tue, 15 Dec 2026 20:26:51 GMT  
		Size: 7.5 MB (7477437 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:368615992539f1eec9e062ab9a8d0bb8f2494efb181ecf0b7221df050a4136b2`  
		Last Modified: Tue, 15 Dec 2026 20:26:51 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3ff9b056851a1053a901c68a35e47a7d80a7a3a8c852a2a54c5feaeec8a7285`  
		Last Modified: Tue, 15 Dec 2026 20:26:51 GMT  
		Size: 410.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:ac6ed3e37865b7d10a2bb606745783212737ee13d0d4cd8363ded2b5e5358b5f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.3 KB (14289 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:325fc038d8d694ab52adbc7d404b48573f678d894283ed8744c83e7ddd11704d`

```dockerfile
```

-	Layers:
	-	`sha256:64cf07eff2dd0b6e6a800e6a8298c83779ec974d7ef39e0e4fc9dd6ef8411128`  
		Last Modified: Tue, 15 Dec 2026 20:26:51 GMT  
		Size: 14.3 KB (14289 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14.11-alpine3.25` - linux; arm variant v7

```console
$ docker pull nats@sha256:3db025e1a30d19c3a3551e75c1110b0fc88f18c666cb853a14feb11015b8405c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.8 MB (10752909 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4eb397a78a05897ee247a2c791a3529ebdbc54bc25f280a9af6cba37a1b4fd0f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:25:39 GMT
ENV NATS_SERVER=2.14.11
# Tue, 15 Dec 2026 20:25:39 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Tue, 15 Dec 2026 20:25:39 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:25:39 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:25:39 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:25:39 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:25:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:25:39 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:625d94594761154890e58ef138754b6d04c92441864f1368bdb81c41c7618b1a`  
		Last Modified: Tue, 15 Dec 2026 20:25:43 GMT  
		Size: 7.5 MB (7466423 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e5d71d54fc26d140f22731077ff485baa9b2eca30630485a92cc21218254245`  
		Last Modified: Tue, 15 Dec 2026 20:25:43 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b5bfa03d2fc2f200e3b621208ef76238827d6a1f5fcfd489fd9a4f4f5c4b47b`  
		Last Modified: Tue, 15 Dec 2026 20:25:43 GMT  
		Size: 410.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:5daf8547cb97ee623bd5649cb2de19ced98e5c690ad72b280f92ea409fa01eb5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.3 KB (14289 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c2deba24ad9a4d35418d2aad76cb0339aca063155d8b4dcb0e4ac53b8714a5b6`

```dockerfile
```

-	Layers:
	-	`sha256:58b7f1cfec702a56453eba6e39acbe073f34490ee0eaadaf33b09f58f9c18891`  
		Last Modified: Tue, 15 Dec 2026 20:25:43 GMT  
		Size: 14.3 KB (14289 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14.11-alpine3.25` - linux; arm64 variant v8

```console
$ docker pull nats@sha256:d73deb13726bce51d8835194a9dc19c22a559a9c7c0195e97bfafdb53e8233d4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.2 MB (11239325 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6419c60e07833066d67fefc787497fc4cd2174c67dfca56cb4302729bb74046b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:34:07 GMT
ENV NATS_SERVER=2.14.11
# Tue, 15 Dec 2026 20:34:07 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Tue, 15 Dec 2026 20:34:07 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:34:07 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:34:07 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:34:07 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:34:07 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:34:07 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a64f16d3b50d67d0341cd66762967f6a566506796255a4553fab605ec3154832`  
		Last Modified: Tue, 15 Dec 2026 20:34:12 GMT  
		Size: 7.0 MB (7033036 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:136334a46d4be2bce01e484bc655bce478588d9c3f766b889fe89456261b89f2`  
		Last Modified: Tue, 15 Dec 2026 20:34:11 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3004d54948502cb46bd9c37326921df8e55a6af97a34b39c35a97d78b6e8279f`  
		Last Modified: Tue, 15 Dec 2026 20:34:11 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:4e99c9fcf5d376f0d71782223c0357802ff9701a38524b69413341d9206de4db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.3 KB (14313 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8527eee8207abde0c5235ce5061f3d7a4566efa848e027b5d8ebf37ce2cd1850`

```dockerfile
```

-	Layers:
	-	`sha256:31c7cce074492590144e6080560779bdd77778755a734278ae9cd346790cb0ec`  
		Last Modified: Tue, 15 Dec 2026 20:34:11 GMT  
		Size: 14.3 KB (14313 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14.11-alpine3.25` - linux; ppc64le

```console
$ docker pull nats@sha256:bafae11bc5f455a375d8a0f14983250bae5106b0b5b427d6767a45fc1dfc2fad
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.9 MB (10941598 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5826a7de1f9fc97a19438225c16a85e99865d7ab465e512f837dc5a4a0bc9df`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:46:28 GMT
ADD alpine-minirootfs-3.25.0-ppc64le.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:46:28 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:24:10 GMT
ENV NATS_SERVER=2.14.11
# Tue, 15 Dec 2026 20:24:10 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Tue, 15 Dec 2026 20:24:10 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:24:11 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:24:12 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:24:12 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:24:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:24:12 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:27566861a3922d00c54c643ab0ecde690b5e51cfc5481300eed1d56fdbc4a6d9`  
		Last Modified: Fri, 04 Dec 2026 01:46:40 GMT  
		Size: 3.8 MB (3837217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05b356b1fc18f1eb9d3d837ee4afbb35011acefa64f65d0db86357cdeeb6ca3c`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 7.1 MB (7103410 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99d407bd5916e7f9304e2b279f12e5dc757103e5420c5021e745dcbd941865ec`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 561.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ee8dbf6f13b953dece7ff49b84c1b5742acdd39379cc605db7e0cb5b14f1569`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 410.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:ab7ae8df771c579dbe1b777f40aca9c127e332e0322d30180a3b801a8cc507e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.3 KB (14253 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3edccd38b641a44689319e00414aa63c937903789793763d9459b41ec2ce353f`

```dockerfile
```

-	Layers:
	-	`sha256:c4a2e2cc7a6b7aee6fd6f58e4e2ca9380868604c9608311757807de70966f8e6`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 14.3 KB (14253 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14.11-alpine3.25` - linux; s390x

```console
$ docker pull nats@sha256:ee31ff1edaeb9cc933bceaca39d2ebda48002025c4e648291a9fa085417df681
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.2 MB (11249691 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:42b80d62636b5411fdd64f82ccf93c7d2ec4c00d7e4ba9caa27efe2d500512ac`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 02:02:01 GMT
ADD alpine-minirootfs-3.25.0-s390x.tar.gz / # buildkit
# Fri, 04 Dec 2026 02:02:01 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 22:22:20 GMT
ENV NATS_SERVER=2.14.11
# Tue, 15 Dec 2026 22:22:20 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Tue, 15 Dec 2026 22:22:20 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 22:22:23 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 22:22:26 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 22:22:26 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 22:22:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 22:22:26 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:678dd8ae712dc370f8fc08deb563042dd55cacf36703086c9c76cd928e23b4f2`  
		Last Modified: Fri, 04 Dec 2026 02:02:55 GMT  
		Size: 3.7 MB (3729409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:495f45dd7bb0a1962d4794270aaba51f9bb162e80278fa671d2da00b55656ac9`  
		Last Modified: Tue, 15 Dec 2026 22:22:56 GMT  
		Size: 7.5 MB (7519311 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:481faf19e1dfe33ce07f24bdb921225b35fdf5844a2981e2afb5858e73befeee`  
		Last Modified: Tue, 15 Dec 2026 22:22:55 GMT  
		Size: 561.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25778bc79a706104a329711ff769e6324f2af83c1c9dffa6ca5a3cbff8036a72`  
		Last Modified: Tue, 15 Dec 2026 22:22:55 GMT  
		Size: 410.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:12779847b37f41f976c8d892b3ae841eac36bc6b7f9941076f5d65722bec86ba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.2 KB (14209 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:28997d517dcad4b49e5230c4f6c3e6ca7dee3fef8aca4c3c35afb17834aa80b5`

```dockerfile
```

-	Layers:
	-	`sha256:4d893afdeb42a117b315fbf3d327a393443edf04eb420de0c9f6621928239cd3`  
		Last Modified: Tue, 15 Dec 2026 22:22:55 GMT  
		Size: 14.2 KB (14209 bytes)  
		MIME: application/vnd.in-toto+json

## `nats:2.14.11-linux`

```console
$ docker pull nats@sha256:e94f0178df64ac58e66dca36adcd28f4c457b2a50ae011721f6af6bfc6ad850d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 12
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

### `nats:2.14.11-linux` - linux; amd64

```console
$ docker pull nats@sha256:e21e1256fc18674c56f8f8fbfc608a44a4f84a9bb4eee1d5d29294d13b9effa7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7307773 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b85fabc3ae9d609ef06a97c79c3bcea8dc617ec7acc9bd03401227c44dae2cd4`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 20:44:42 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 20:44:42 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 20:44:43 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:44:43 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:44:43 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 20:44:43 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:49acbc59f4d5cd47bcb5ee4adde7751b180c4997ff20dfbcc156a5b91ef0f7e5`  
		Last Modified: Tue, 15 Dec 2026 14:49:27 GMT  
		Size: 7.3 MB (7307263 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8badb9d1c4c5d484dd18263f437bf5a92c0dffae2c98189de44c90d166935777`  
		Last Modified: Tue, 15 Dec 2026 20:44:47 GMT  
		Size: 510.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11-linux` - unknown; unknown

```console
$ docker pull nats@sha256:9566eaaf795f5e19f0786d4882d3f74ffdde2d2ae1908dca7d608fc8ed19fdf3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 KB (8668 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:824505a26f8205b480bee8419b48198244be450507d0552c6e93658076003b77`

```dockerfile
```

-	Layers:
	-	`sha256:d280be184589c49ba8de6724d26b0eddbd29c1bc7ebd0c7b7025b1b365603bed`  
		Last Modified: Tue, 15 Dec 2026 20:44:47 GMT  
		Size: 8.7 KB (8668 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14.11-linux` - linux; arm variant v6

```console
$ docker pull nats@sha256:356f18d9eb966d499a56e25ada5673c067f0c73849d1cdcc5a47449b57571ac1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7061996 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:634638fe7a7ca22c117cd677f1ccd79490358df1a0decfdabc8f7c574faf8221`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 20:44:38 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 20:44:38 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 20:44:38 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:44:38 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:44:38 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 20:44:38 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:ca628b1d4099762952f53ea6ec93538982af72d24a5979f577354fd7de7ed096`  
		Last Modified: Tue, 15 Dec 2026 14:49:24 GMT  
		Size: 7.1 MB (7061487 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf7749fd8d8f5f7efa32bab3f088bcaca20b9c5be1da4cb3344c0b1ad2962680`  
		Last Modified: Tue, 15 Dec 2026 20:44:42 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11-linux` - unknown; unknown

```console
$ docker pull nats@sha256:e28551552726602dc504a63d050123f15e4621cb9d791fca818c238d0840a4de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.8 KB (8751 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd255c5839971f9ffdae83274c6ed6e0b7426848be5a4c7e55733e52047a9120`

```dockerfile
```

-	Layers:
	-	`sha256:31064877aed423347a914bc68fb8344dd3323d8fceda543070151ba3dd2433e1`  
		Last Modified: Tue, 15 Dec 2026 20:44:42 GMT  
		Size: 8.8 KB (8751 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14.11-linux` - linux; arm variant v7

```console
$ docker pull nats@sha256:86b6cf38dbaf4d6b6e335853350e427fdcfe72015a59d2d5b1cd1015fb7a5ab5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7051734 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:75fe77ded22144fdb105931cabe092d3e2dd5e38e7b2110abb1f15c1926a8144`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 20:44:48 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 20:44:48 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 20:44:48 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:44:48 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:44:48 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 20:44:48 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:dec00b7cc327d09125527553e10b84b79134881dcfda204d3929500a8f1fc183`  
		Last Modified: Tue, 15 Dec 2026 14:49:27 GMT  
		Size: 7.1 MB (7051226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f0aac89be3a1ed9cde8d0dce7a16b3c394b3a783c64ac49d8be058695656e04b`  
		Last Modified: Tue, 15 Dec 2026 20:44:53 GMT  
		Size: 508.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11-linux` - unknown; unknown

```console
$ docker pull nats@sha256:ce64f77e6aad392e6e7d50a3128161d00c0f6a4cba4eeb504378483c71624bfc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.8 KB (8751 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6f18f8b1c4bb152f3f9024772f900fc340be6b594deb5c4bc631bce30a5f49a8`

```dockerfile
```

-	Layers:
	-	`sha256:5a418e159c8854c930f2d2947f8abb184bf61919a2ef3b0d129417b5d759ec3c`  
		Last Modified: Tue, 15 Dec 2026 20:44:52 GMT  
		Size: 8.8 KB (8751 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14.11-linux` - linux; arm64 variant v8

```console
$ docker pull nats@sha256:ad76748e3a7449041e7bc6695cca45a8228a8cbc210307e8a2159871c0e36421
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6617440 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ffa5c10a29435207397d64a8d6d58bb829bb3185de38d7284ffb00ba4e48193`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 20:44:43 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 20:44:43 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 20:44:43 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:44:43 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:44:43 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 20:44:43 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:5a422b12fb56a76e61e5cd927b4b8ff3d587f8538b71c3469153f1e37433d0cc`  
		Last Modified: Tue, 15 Dec 2026 14:49:24 GMT  
		Size: 6.6 MB (6616930 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8badb9d1c4c5d484dd18263f437bf5a92c0dffae2c98189de44c90d166935777`  
		Last Modified: Tue, 15 Dec 2026 20:44:47 GMT  
		Size: 510.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11-linux` - unknown; unknown

```console
$ docker pull nats@sha256:cd1130105115759d0f07f80b22497bf56b941dc8136ca39c71d04319a75bd7bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.8 KB (8781 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8d9a205987b9098d0f2f5325e6e33ad40bf8f1446c5ab3f26072dce6ff229c22`

```dockerfile
```

-	Layers:
	-	`sha256:bde7d39a65dfcc85fcc439392519fe1b8a49105235119d8170e1fd09f1833d6c`  
		Last Modified: Tue, 15 Dec 2026 20:44:47 GMT  
		Size: 8.8 KB (8781 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14.11-linux` - linux; ppc64le

```console
$ docker pull nats@sha256:356caf97d8e3a6be048040a8b414c1a4660161200f2ad76022a05c9d559d9d71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.7 MB (6687784 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3415b82f8dcf892118052e7a6d673aab91e53165cd1caa844920e0c92c880aff`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 20:43:05 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 20:43:05 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 20:43:06 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:43:06 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:43:06 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 20:43:06 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:c1c891fa44fc2e80ce888f9170c210680f68d0b4b428e4964c8ea9c544029e62`  
		Last Modified: Tue, 15 Dec 2026 14:49:25 GMT  
		Size: 6.7 MB (6687275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de480d8d9fc43320a39d24d7a61b342396b87b98e0100fe314b6c5af058cda8f`  
		Last Modified: Tue, 15 Dec 2026 20:43:13 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11-linux` - unknown; unknown

```console
$ docker pull nats@sha256:c0d17db62ef3952a900443acd32861499ddaa80e6f93fbdae159bf83ce8186e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 KB (8722 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e3378daae915273faa3583be9d9a2f66dfdd5854fd532f6e5d6319937dcf79e4`

```dockerfile
```

-	Layers:
	-	`sha256:b792adab17d89d7500f69a6ff019d0f849df7beac5c27fbadd3165140a71405c`  
		Last Modified: Tue, 15 Dec 2026 20:43:13 GMT  
		Size: 8.7 KB (8722 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14.11-linux` - linux; s390x

```console
$ docker pull nats@sha256:d647acec25f7c4e13c4258ec3c396b19681d90ce976e67df10567ef34ecc6bdc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7105059 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d0d05c2695126eabe080c299a819ff438f64d42035aa9a24195b30d6c09447e8`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 22:57:26 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 22:57:26 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 22:57:29 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 22:57:29 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 22:57:29 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 22:57:29 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:e7987bee09f6db5bc97c91d1bce6d7e2567463abdea2c0cc1db1acddfae79f64`  
		Last Modified: Tue, 15 Dec 2026 14:49:27 GMT  
		Size: 7.1 MB (7104551 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4338af27521361311803031ad095afaf96fa66ba019f176dbc3da2b660f9c8f3`  
		Last Modified: Tue, 15 Dec 2026 22:57:53 GMT  
		Size: 508.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11-linux` - unknown; unknown

```console
$ docker pull nats@sha256:4b269559365df0c84caaca7dfaeb76bc90976b504ee608e702606dd8667e1c45
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 KB (8668 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cc2f9c9ca8098fb9d80c90dfe11c87a34fa35a7261a0e1440685a1bad2cc890f`

```dockerfile
```

-	Layers:
	-	`sha256:1a93014d37994bb04f209e273cca98a1da575f0f9805a908a584b296cee51fd3`  
		Last Modified: Tue, 15 Dec 2026 22:57:52 GMT  
		Size: 8.7 KB (8668 bytes)  
		MIME: application/vnd.in-toto+json

## `nats:2.14.11-nanoserver`

```console
$ docker pull nats@sha256:72bd9e8bf7c8f2b5f294f9fbf7581a19f999a7b9cd1f851c91455c80430ce81f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `nats:2.14.11-nanoserver` - windows version 10.0.20348.6019; amd64

```console
$ docker pull nats@sha256:72eb1260fa90240026e4081078caff18dfabf79a114022b658cfa00b0643c0a3
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **134.2 MB (134163267 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5a6460d29639bc182d1b6f90bb40b64a4644afdc632526401987c8a039f0e1ba`
-	Entrypoint: `["C:\\nats-server.exe"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 09 Dec 2026 16:15:48 GMT
RUN Apply image 10.0.20348.6019
# Tue, 15 Dec 2026 22:10:06 GMT
RUN cmd /S /C #(nop)  ENV NATS_DOCKERIZED=1
# Tue, 15 Dec 2026 22:12:15 GMT
RUN cmd /S /C #(nop) COPY file:6b14c2e34b1c60d782c57297449bb427efe53c957f64d51e0c6f60c94b608fa2 in C:\nats-server.exe 
# Tue, 15 Dec 2026 22:12:15 GMT
RUN cmd /S /C #(nop) COPY file:955816fff9b6400a43d9954c1d8f3dc8ab654bfbdf5936157955e3e678752b7b in C:\nats-server.conf 
# Tue, 15 Dec 2026 22:12:16 GMT
RUN cmd /S /C #(nop)  EXPOSE 4222 6222 8222
# Tue, 15 Dec 2026 22:12:16 GMT
RUN cmd /S /C #(nop)  ENTRYPOINT ["C:\\nats-server.exe"]
# Tue, 15 Dec 2026 22:12:17 GMT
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
	-	`sha256:388114050c548780d4d84626d8af8a79ad7c040d5c04002fce53e4b7eaae49a5`  
		Last Modified: Tue, 15 Dec 2026 22:12:24 GMT  
		Size: 7.5 MB (7502273 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8049186fccbff9bf6d787038e5fa0ed82c4149a8c1d52c0963ea1ab924fba876`  
		Last Modified: Tue, 15 Dec 2026 22:12:21 GMT  
		Size: 1.7 KB (1705 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2b0e8dbbfd5cee729b9f6ab1dc52961632ce16967d7fd1cade36e9d06c961d0c`  
		Last Modified: Tue, 15 Dec 2026 22:12:21 GMT  
		Size: 1.1 KB (1077 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:29c487b60363d44111413a5990c1bc07532482bfccb799398eb1244748802740`  
		Last Modified: Tue, 15 Dec 2026 22:12:21 GMT  
		Size: 1.1 KB (1076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4623428a75934dbf043988615df5bf06fabe74b42fa01f40abfaf0e8962c2781`  
		Last Modified: Tue, 15 Dec 2026 22:12:21 GMT  
		Size: 1.0 KB (1039 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

## `nats:2.14.11-nanoserver-ltsc2022`

```console
$ docker pull nats@sha256:72bd9e8bf7c8f2b5f294f9fbf7581a19f999a7b9cd1f851c91455c80430ce81f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `nats:2.14.11-nanoserver-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull nats@sha256:72eb1260fa90240026e4081078caff18dfabf79a114022b658cfa00b0643c0a3
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **134.2 MB (134163267 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5a6460d29639bc182d1b6f90bb40b64a4644afdc632526401987c8a039f0e1ba`
-	Entrypoint: `["C:\\nats-server.exe"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 09 Dec 2026 16:15:48 GMT
RUN Apply image 10.0.20348.6019
# Tue, 15 Dec 2026 22:10:06 GMT
RUN cmd /S /C #(nop)  ENV NATS_DOCKERIZED=1
# Tue, 15 Dec 2026 22:12:15 GMT
RUN cmd /S /C #(nop) COPY file:6b14c2e34b1c60d782c57297449bb427efe53c957f64d51e0c6f60c94b608fa2 in C:\nats-server.exe 
# Tue, 15 Dec 2026 22:12:15 GMT
RUN cmd /S /C #(nop) COPY file:955816fff9b6400a43d9954c1d8f3dc8ab654bfbdf5936157955e3e678752b7b in C:\nats-server.conf 
# Tue, 15 Dec 2026 22:12:16 GMT
RUN cmd /S /C #(nop)  EXPOSE 4222 6222 8222
# Tue, 15 Dec 2026 22:12:16 GMT
RUN cmd /S /C #(nop)  ENTRYPOINT ["C:\\nats-server.exe"]
# Tue, 15 Dec 2026 22:12:17 GMT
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
	-	`sha256:388114050c548780d4d84626d8af8a79ad7c040d5c04002fce53e4b7eaae49a5`  
		Last Modified: Tue, 15 Dec 2026 22:12:24 GMT  
		Size: 7.5 MB (7502273 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8049186fccbff9bf6d787038e5fa0ed82c4149a8c1d52c0963ea1ab924fba876`  
		Last Modified: Tue, 15 Dec 2026 22:12:21 GMT  
		Size: 1.7 KB (1705 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2b0e8dbbfd5cee729b9f6ab1dc52961632ce16967d7fd1cade36e9d06c961d0c`  
		Last Modified: Tue, 15 Dec 2026 22:12:21 GMT  
		Size: 1.1 KB (1077 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:29c487b60363d44111413a5990c1bc07532482bfccb799398eb1244748802740`  
		Last Modified: Tue, 15 Dec 2026 22:12:21 GMT  
		Size: 1.1 KB (1076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4623428a75934dbf043988615df5bf06fabe74b42fa01f40abfaf0e8962c2781`  
		Last Modified: Tue, 15 Dec 2026 22:12:21 GMT  
		Size: 1.0 KB (1039 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

## `nats:2.14.11-scratch`

```console
$ docker pull nats@sha256:e94f0178df64ac58e66dca36adcd28f4c457b2a50ae011721f6af6bfc6ad850d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 12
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

### `nats:2.14.11-scratch` - linux; amd64

```console
$ docker pull nats@sha256:e21e1256fc18674c56f8f8fbfc608a44a4f84a9bb4eee1d5d29294d13b9effa7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7307773 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b85fabc3ae9d609ef06a97c79c3bcea8dc617ec7acc9bd03401227c44dae2cd4`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 20:44:42 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 20:44:42 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 20:44:43 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:44:43 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:44:43 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 20:44:43 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:49acbc59f4d5cd47bcb5ee4adde7751b180c4997ff20dfbcc156a5b91ef0f7e5`  
		Last Modified: Tue, 15 Dec 2026 14:49:27 GMT  
		Size: 7.3 MB (7307263 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8badb9d1c4c5d484dd18263f437bf5a92c0dffae2c98189de44c90d166935777`  
		Last Modified: Tue, 15 Dec 2026 20:44:47 GMT  
		Size: 510.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11-scratch` - unknown; unknown

```console
$ docker pull nats@sha256:9566eaaf795f5e19f0786d4882d3f74ffdde2d2ae1908dca7d608fc8ed19fdf3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 KB (8668 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:824505a26f8205b480bee8419b48198244be450507d0552c6e93658076003b77`

```dockerfile
```

-	Layers:
	-	`sha256:d280be184589c49ba8de6724d26b0eddbd29c1bc7ebd0c7b7025b1b365603bed`  
		Last Modified: Tue, 15 Dec 2026 20:44:47 GMT  
		Size: 8.7 KB (8668 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14.11-scratch` - linux; arm variant v6

```console
$ docker pull nats@sha256:356f18d9eb966d499a56e25ada5673c067f0c73849d1cdcc5a47449b57571ac1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7061996 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:634638fe7a7ca22c117cd677f1ccd79490358df1a0decfdabc8f7c574faf8221`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 20:44:38 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 20:44:38 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 20:44:38 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:44:38 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:44:38 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 20:44:38 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:ca628b1d4099762952f53ea6ec93538982af72d24a5979f577354fd7de7ed096`  
		Last Modified: Tue, 15 Dec 2026 14:49:24 GMT  
		Size: 7.1 MB (7061487 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf7749fd8d8f5f7efa32bab3f088bcaca20b9c5be1da4cb3344c0b1ad2962680`  
		Last Modified: Tue, 15 Dec 2026 20:44:42 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11-scratch` - unknown; unknown

```console
$ docker pull nats@sha256:e28551552726602dc504a63d050123f15e4621cb9d791fca818c238d0840a4de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.8 KB (8751 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd255c5839971f9ffdae83274c6ed6e0b7426848be5a4c7e55733e52047a9120`

```dockerfile
```

-	Layers:
	-	`sha256:31064877aed423347a914bc68fb8344dd3323d8fceda543070151ba3dd2433e1`  
		Last Modified: Tue, 15 Dec 2026 20:44:42 GMT  
		Size: 8.8 KB (8751 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14.11-scratch` - linux; arm variant v7

```console
$ docker pull nats@sha256:86b6cf38dbaf4d6b6e335853350e427fdcfe72015a59d2d5b1cd1015fb7a5ab5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7051734 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:75fe77ded22144fdb105931cabe092d3e2dd5e38e7b2110abb1f15c1926a8144`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 20:44:48 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 20:44:48 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 20:44:48 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:44:48 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:44:48 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 20:44:48 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:dec00b7cc327d09125527553e10b84b79134881dcfda204d3929500a8f1fc183`  
		Last Modified: Tue, 15 Dec 2026 14:49:27 GMT  
		Size: 7.1 MB (7051226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f0aac89be3a1ed9cde8d0dce7a16b3c394b3a783c64ac49d8be058695656e04b`  
		Last Modified: Tue, 15 Dec 2026 20:44:53 GMT  
		Size: 508.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11-scratch` - unknown; unknown

```console
$ docker pull nats@sha256:ce64f77e6aad392e6e7d50a3128161d00c0f6a4cba4eeb504378483c71624bfc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.8 KB (8751 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6f18f8b1c4bb152f3f9024772f900fc340be6b594deb5c4bc631bce30a5f49a8`

```dockerfile
```

-	Layers:
	-	`sha256:5a418e159c8854c930f2d2947f8abb184bf61919a2ef3b0d129417b5d759ec3c`  
		Last Modified: Tue, 15 Dec 2026 20:44:52 GMT  
		Size: 8.8 KB (8751 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14.11-scratch` - linux; arm64 variant v8

```console
$ docker pull nats@sha256:ad76748e3a7449041e7bc6695cca45a8228a8cbc210307e8a2159871c0e36421
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6617440 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ffa5c10a29435207397d64a8d6d58bb829bb3185de38d7284ffb00ba4e48193`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 20:44:43 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 20:44:43 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 20:44:43 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:44:43 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:44:43 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 20:44:43 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:5a422b12fb56a76e61e5cd927b4b8ff3d587f8538b71c3469153f1e37433d0cc`  
		Last Modified: Tue, 15 Dec 2026 14:49:24 GMT  
		Size: 6.6 MB (6616930 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8badb9d1c4c5d484dd18263f437bf5a92c0dffae2c98189de44c90d166935777`  
		Last Modified: Tue, 15 Dec 2026 20:44:47 GMT  
		Size: 510.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11-scratch` - unknown; unknown

```console
$ docker pull nats@sha256:cd1130105115759d0f07f80b22497bf56b941dc8136ca39c71d04319a75bd7bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.8 KB (8781 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8d9a205987b9098d0f2f5325e6e33ad40bf8f1446c5ab3f26072dce6ff229c22`

```dockerfile
```

-	Layers:
	-	`sha256:bde7d39a65dfcc85fcc439392519fe1b8a49105235119d8170e1fd09f1833d6c`  
		Last Modified: Tue, 15 Dec 2026 20:44:47 GMT  
		Size: 8.8 KB (8781 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14.11-scratch` - linux; ppc64le

```console
$ docker pull nats@sha256:356caf97d8e3a6be048040a8b414c1a4660161200f2ad76022a05c9d559d9d71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.7 MB (6687784 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3415b82f8dcf892118052e7a6d673aab91e53165cd1caa844920e0c92c880aff`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 20:43:05 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 20:43:05 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 20:43:06 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:43:06 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:43:06 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 20:43:06 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:c1c891fa44fc2e80ce888f9170c210680f68d0b4b428e4964c8ea9c544029e62`  
		Last Modified: Tue, 15 Dec 2026 14:49:25 GMT  
		Size: 6.7 MB (6687275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de480d8d9fc43320a39d24d7a61b342396b87b98e0100fe314b6c5af058cda8f`  
		Last Modified: Tue, 15 Dec 2026 20:43:13 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11-scratch` - unknown; unknown

```console
$ docker pull nats@sha256:c0d17db62ef3952a900443acd32861499ddaa80e6f93fbdae159bf83ce8186e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 KB (8722 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e3378daae915273faa3583be9d9a2f66dfdd5854fd532f6e5d6319937dcf79e4`

```dockerfile
```

-	Layers:
	-	`sha256:b792adab17d89d7500f69a6ff019d0f849df7beac5c27fbadd3165140a71405c`  
		Last Modified: Tue, 15 Dec 2026 20:43:13 GMT  
		Size: 8.7 KB (8722 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14.11-scratch` - linux; s390x

```console
$ docker pull nats@sha256:d647acec25f7c4e13c4258ec3c396b19681d90ce976e67df10567ef34ecc6bdc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7105059 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d0d05c2695126eabe080c299a819ff438f64d42035aa9a24195b30d6c09447e8`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Tue, 15 Dec 2026 22:57:26 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Tue, 15 Dec 2026 22:57:26 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Tue, 15 Dec 2026 22:57:29 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Tue, 15 Dec 2026 22:57:29 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 22:57:29 GMT
ENTRYPOINT ["/nats-server"]
# Tue, 15 Dec 2026 22:57:29 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:e7987bee09f6db5bc97c91d1bce6d7e2567463abdea2c0cc1db1acddfae79f64`  
		Last Modified: Tue, 15 Dec 2026 14:49:27 GMT  
		Size: 7.1 MB (7104551 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4338af27521361311803031ad095afaf96fa66ba019f176dbc3da2b660f9c8f3`  
		Last Modified: Tue, 15 Dec 2026 22:57:53 GMT  
		Size: 508.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11-scratch` - unknown; unknown

```console
$ docker pull nats@sha256:4b269559365df0c84caaca7dfaeb76bc90976b504ee608e702606dd8667e1c45
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 KB (8668 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cc2f9c9ca8098fb9d80c90dfe11c87a34fa35a7261a0e1440685a1bad2cc890f`

```dockerfile
```

-	Layers:
	-	`sha256:1a93014d37994bb04f209e273cca98a1da575f0f9805a908a584b296cee51fd3`  
		Last Modified: Tue, 15 Dec 2026 22:57:52 GMT  
		Size: 8.7 KB (8668 bytes)  
		MIME: application/vnd.in-toto+json

## `nats:2.14.11-windowsservercore`

```console
$ docker pull nats@sha256:6ac9a3fe41c5ce6c55c0d135a6c77b7a3d380b939d17d018f16cb955a37e7334
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `nats:2.14.11-windowsservercore` - windows version 10.0.20348.6019; amd64

```console
$ docker pull nats@sha256:27d61e0edfaddbf38fe1c1e9645df4bd12bf83c0fae9b8b08b170339c0e57e5c
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2269548743 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c36489ebfd57c553bcac1cfd1e980afb42f39648d1228b8c8af2514c7b9e43ae`
-	Entrypoint: `["C:\\nats-server.exe"]`
-	Default Command: `["--config","nats-server.conf"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Tue, 15 Dec 2026 21:14:22 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop';]
# Tue, 15 Dec 2026 21:14:24 GMT
ENV NATS_DOCKERIZED=1
# Tue, 15 Dec 2026 21:23:04 GMT
ENV NATS_SERVER=2.14.11
# Tue, 15 Dec 2026 21:23:05 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Tue, 15 Dec 2026 21:23:05 GMT
ENV NATS_SERVER_DOWNLOAD=https://github.com/nats-io/nats-server/releases/download/v2.14.11/nats-server-v2.14.11-windows-amd64.zip
# Tue, 15 Dec 2026 21:23:06 GMT
ENV NATS_SERVER_SHASUM=9e95b15abe3cb667900a497a29daffd27b455cfd49c1e2382600743f1c1bc4ec
# Tue, 15 Dec 2026 21:23:11 GMT
RUN Set-PSDebug -Trace 2
# Tue, 15 Dec 2026 21:23:23 GMT
RUN Write-Host ('downloading from {0} ...' -f $env:NATS_SERVER_DOWNLOAD); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:NATS_SERVER_DOWNLOAD -OutFile nats.zip; 		Write-Host ('verifying sha256 ({0}) ...' -f $env:NATS_SERVER_SHASUM); 	if ((Get-FileHash nats.zip -Algorithm sha256).Hash -ne $env:NATS_SERVER_SHASUM) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 	Write-Host 'extracting nats.zip'; 	Expand-Archive -Path 'nats.zip' -DestinationPath .; 		Write-Host 'copying binary'; 	Copy-Item nats-server-v*/nats-server.exe -Destination C:\\nats-server.exe; 		Write-Host 'cleaning up'; 	Remove-Item -Force nats.zip; 	Remove-Item -Recurse -Force nats-server-v*; 		Write-Host 'complete.';
# Tue, 15 Dec 2026 21:23:24 GMT
COPY file:955816fff9b6400a43d9954c1d8f3dc8ab654bfbdf5936157955e3e678752b7b in C:\nats-server.conf 
# Tue, 15 Dec 2026 21:23:25 GMT
EXPOSE 4222 6222 8222
# Tue, 15 Dec 2026 21:23:25 GMT
ENTRYPOINT ["C:\\nats-server.exe"]
# Tue, 15 Dec 2026 21:23:26 GMT
CMD ["--config" "nats-server.conf"]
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
	-	`sha256:2143a7ca7c5b100e5db8a34e22fd4866f12493dd9073a432adaf241162572dfb`  
		Last Modified: Tue, 15 Dec 2026 21:15:40 GMT  
		Size: 1.3 KB (1315 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1d10ce1bca8257a6960303e4319287f9668413a5cdce335b6b18fee51be0f988`  
		Last Modified: Tue, 15 Dec 2026 21:15:40 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:aedf59f6e17d3c108de1132f823b54d4b32f1f599f91cd1ab9e7050f6338a6b9`  
		Last Modified: Tue, 15 Dec 2026 21:23:33 GMT  
		Size: 1.3 KB (1322 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f228f8e2f5242e823634b939b9f45617a51a45eb5ae20719fba5aeb525ccdedc`  
		Last Modified: Tue, 15 Dec 2026 21:23:32 GMT  
		Size: 1.3 KB (1297 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cfdbf781d4ee86ab731664fc2a06d03b4a402733523be078802449762cb4698b`  
		Last Modified: Tue, 15 Dec 2026 21:23:32 GMT  
		Size: 1.3 KB (1295 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:93c43962f646ae7cf461bb7ee806940d5f80ef4c7f98dda433668bcea058ee9d`  
		Last Modified: Tue, 15 Dec 2026 21:23:32 GMT  
		Size: 1.3 KB (1291 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:332fef25cd4ba015d89689c127fafafc34fe7ce034790eb49de1132869d93997`  
		Last Modified: Tue, 15 Dec 2026 21:23:32 GMT  
		Size: 338.4 KB (338440 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:741b1b21563c217e621201fb600d03f2cc3b40fb6c92f2663f41514051d236fa`  
		Last Modified: Tue, 15 Dec 2026 21:23:34 GMT  
		Size: 7.8 MB (7833781 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7b1cc3e48e7c1fb0c69d2f1dca19bdd0599319189ac1b891fa932f3b8e55d054`  
		Last Modified: Tue, 15 Dec 2026 21:23:30 GMT  
		Size: 1.9 KB (1857 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:58d4503c16b8fbde8d92fe39843a25abfb723cbf6e8bb5b9461150378e5f1b43`  
		Last Modified: Tue, 15 Dec 2026 21:23:30 GMT  
		Size: 1.3 KB (1330 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:df8f1b6bef9adf11b6be03b9d82992a423097f44bd988417a90cbc2c49cca44d`  
		Last Modified: Tue, 15 Dec 2026 21:23:30 GMT  
		Size: 1.3 KB (1338 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c5212fcb5999ea30a1ab304355a234111467f4c2836f87bd4f717808c3aae275`  
		Last Modified: Tue, 15 Dec 2026 21:23:30 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

## `nats:2.14.11-windowsservercore-ltsc2022`

```console
$ docker pull nats@sha256:6ac9a3fe41c5ce6c55c0d135a6c77b7a3d380b939d17d018f16cb955a37e7334
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `nats:2.14.11-windowsservercore-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull nats@sha256:27d61e0edfaddbf38fe1c1e9645df4bd12bf83c0fae9b8b08b170339c0e57e5c
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2269548743 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c36489ebfd57c553bcac1cfd1e980afb42f39648d1228b8c8af2514c7b9e43ae`
-	Entrypoint: `["C:\\nats-server.exe"]`
-	Default Command: `["--config","nats-server.conf"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Tue, 15 Dec 2026 21:14:22 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop';]
# Tue, 15 Dec 2026 21:14:24 GMT
ENV NATS_DOCKERIZED=1
# Tue, 15 Dec 2026 21:23:04 GMT
ENV NATS_SERVER=2.14.11
# Tue, 15 Dec 2026 21:23:05 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Tue, 15 Dec 2026 21:23:05 GMT
ENV NATS_SERVER_DOWNLOAD=https://github.com/nats-io/nats-server/releases/download/v2.14.11/nats-server-v2.14.11-windows-amd64.zip
# Tue, 15 Dec 2026 21:23:06 GMT
ENV NATS_SERVER_SHASUM=9e95b15abe3cb667900a497a29daffd27b455cfd49c1e2382600743f1c1bc4ec
# Tue, 15 Dec 2026 21:23:11 GMT
RUN Set-PSDebug -Trace 2
# Tue, 15 Dec 2026 21:23:23 GMT
RUN Write-Host ('downloading from {0} ...' -f $env:NATS_SERVER_DOWNLOAD); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:NATS_SERVER_DOWNLOAD -OutFile nats.zip; 		Write-Host ('verifying sha256 ({0}) ...' -f $env:NATS_SERVER_SHASUM); 	if ((Get-FileHash nats.zip -Algorithm sha256).Hash -ne $env:NATS_SERVER_SHASUM) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 	Write-Host 'extracting nats.zip'; 	Expand-Archive -Path 'nats.zip' -DestinationPath .; 		Write-Host 'copying binary'; 	Copy-Item nats-server-v*/nats-server.exe -Destination C:\\nats-server.exe; 		Write-Host 'cleaning up'; 	Remove-Item -Force nats.zip; 	Remove-Item -Recurse -Force nats-server-v*; 		Write-Host 'complete.';
# Tue, 15 Dec 2026 21:23:24 GMT
COPY file:955816fff9b6400a43d9954c1d8f3dc8ab654bfbdf5936157955e3e678752b7b in C:\nats-server.conf 
# Tue, 15 Dec 2026 21:23:25 GMT
EXPOSE 4222 6222 8222
# Tue, 15 Dec 2026 21:23:25 GMT
ENTRYPOINT ["C:\\nats-server.exe"]
# Tue, 15 Dec 2026 21:23:26 GMT
CMD ["--config" "nats-server.conf"]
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
	-	`sha256:2143a7ca7c5b100e5db8a34e22fd4866f12493dd9073a432adaf241162572dfb`  
		Last Modified: Tue, 15 Dec 2026 21:15:40 GMT  
		Size: 1.3 KB (1315 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1d10ce1bca8257a6960303e4319287f9668413a5cdce335b6b18fee51be0f988`  
		Last Modified: Tue, 15 Dec 2026 21:15:40 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:aedf59f6e17d3c108de1132f823b54d4b32f1f599f91cd1ab9e7050f6338a6b9`  
		Last Modified: Tue, 15 Dec 2026 21:23:33 GMT  
		Size: 1.3 KB (1322 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f228f8e2f5242e823634b939b9f45617a51a45eb5ae20719fba5aeb525ccdedc`  
		Last Modified: Tue, 15 Dec 2026 21:23:32 GMT  
		Size: 1.3 KB (1297 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cfdbf781d4ee86ab731664fc2a06d03b4a402733523be078802449762cb4698b`  
		Last Modified: Tue, 15 Dec 2026 21:23:32 GMT  
		Size: 1.3 KB (1295 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:93c43962f646ae7cf461bb7ee806940d5f80ef4c7f98dda433668bcea058ee9d`  
		Last Modified: Tue, 15 Dec 2026 21:23:32 GMT  
		Size: 1.3 KB (1291 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:332fef25cd4ba015d89689c127fafafc34fe7ce034790eb49de1132869d93997`  
		Last Modified: Tue, 15 Dec 2026 21:23:32 GMT  
		Size: 338.4 KB (338440 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:741b1b21563c217e621201fb600d03f2cc3b40fb6c92f2663f41514051d236fa`  
		Last Modified: Tue, 15 Dec 2026 21:23:34 GMT  
		Size: 7.8 MB (7833781 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7b1cc3e48e7c1fb0c69d2f1dca19bdd0599319189ac1b891fa932f3b8e55d054`  
		Last Modified: Tue, 15 Dec 2026 21:23:30 GMT  
		Size: 1.9 KB (1857 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:58d4503c16b8fbde8d92fe39843a25abfb723cbf6e8bb5b9461150378e5f1b43`  
		Last Modified: Tue, 15 Dec 2026 21:23:30 GMT  
		Size: 1.3 KB (1330 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:df8f1b6bef9adf11b6be03b9d82992a423097f44bd988417a90cbc2c49cca44d`  
		Last Modified: Tue, 15 Dec 2026 21:23:30 GMT  
		Size: 1.3 KB (1338 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c5212fcb5999ea30a1ab304355a234111467f4c2836f87bd4f717808c3aae275`  
		Last Modified: Tue, 15 Dec 2026 21:23:30 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

## `nats:2.15`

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

### `nats:2.15` - linux; amd64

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

### `nats:2.15` - unknown; unknown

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

### `nats:2.15` - linux; arm variant v6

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

### `nats:2.15` - unknown; unknown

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

### `nats:2.15` - linux; arm variant v7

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

### `nats:2.15` - unknown; unknown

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

### `nats:2.15` - linux; arm64 variant v8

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

### `nats:2.15` - unknown; unknown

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

### `nats:2.15` - linux; ppc64le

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

### `nats:2.15` - unknown; unknown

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

### `nats:2.15` - linux; s390x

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

### `nats:2.15` - unknown; unknown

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

### `nats:2.15` - windows version 10.0.20348.6019; amd64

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

## `nats:2.15-alpine`

```console
$ docker pull nats@sha256:0050e7ff21d17eb1930e244db2c8aa5e1e420920926ee66afbcd8b267add1243
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 12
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

### `nats:2.15-alpine` - linux; amd64

```console
$ docker pull nats@sha256:332a0a5c14e866c1797474b6d8ca611ea06f92e02604bb981c4ee5f6e346af58
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.9 MB (11875383 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1868826a595ed86267ef92902c2bd2a07e7a24126d780a896c3616fce1a9f4c6`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:33:30 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:33:30 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:33:30 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:33:30 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:33:30 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:33:30 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:33:30 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:33:30 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b4c1030679b35a744306eb67df93c67e91cc1a2acbe54b3e4593caa9c254134`  
		Last Modified: Tue, 15 Dec 2026 20:33:35 GMT  
		Size: 8.0 MB (8004331 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc63e31d0938b3b05336236a1fefce76d2eced2e3ca2c18eae14764a1995ce26`  
		Last Modified: Tue, 15 Dec 2026 20:33:35 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:886bb7f14f326a5d547363443df40bfb3cc1ebe41e93070fe8a92a3db6cac5a6`  
		Last Modified: Tue, 15 Dec 2026 20:33:35 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:a4ae96bd764b62760201ca553c60ae86a38cd96f02c6fa57e472065154283b25
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.4 KB (15404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a76199f57bf6e6211a237bf9f33a602fc6edffd53d85084ee28cc9ee229dea13`

```dockerfile
```

-	Layers:
	-	`sha256:ea16aa93ff5049183725ff08aa8bbec1eb60b70812a0fa8944600e1e45c94c58`  
		Last Modified: Tue, 15 Dec 2026 20:33:35 GMT  
		Size: 15.4 KB (15404 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.15-alpine` - linux; arm variant v6

```console
$ docker pull nats@sha256:46645f016a9f063e1318c9e451bebace79ab93993b67d1bd7660f356a098c96c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.3 MB (11321705 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f360b78b223928d712c179a676119505b2182492da153dee496804146447d94d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:26:10 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:26:10 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:26:10 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:26:10 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:26:10 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:26:10 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:26:10 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:26:10 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff890f05fd864e6ac0fc0ce12964f41b6ea0a32d7f2fa25256de607bc5d9b3dd`  
		Last Modified: Tue, 15 Dec 2026 20:26:15 GMT  
		Size: 7.7 MB (7742533 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f479ba60e5f0b9301d9fdc27560d71d57b80c8f497096ba7d016b0076b8aa8ea`  
		Last Modified: Tue, 15 Dec 2026 20:26:15 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f9977b7624c5c3550a289dc5da1472dbf561d01f30b8616d3765a57fb1dcf57`  
		Last Modified: Tue, 15 Dec 2026 20:26:15 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:e5cfa02f75993a903cc6a779d45db9365dbc40467b1298c10c8134bd70ec9a97
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15515 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9d07d4f614205cc66bdec741088092c1afb5dd39c050a5dafad4c417b292b1f2`

```dockerfile
```

-	Layers:
	-	`sha256:d678aaf0bdf7a1fea0371c192a6e97ad4a2d18337da3e207fa5333153b05c1f4`  
		Last Modified: Tue, 15 Dec 2026 20:26:15 GMT  
		Size: 15.5 KB (15515 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.15-alpine` - linux; arm variant v7

```console
$ docker pull nats@sha256:ae4d4291849ece291f3d8a3a84dd84acb88b3e849b4c6290cb10bb2096ba7014
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.0 MB (11020587 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2db7f0ed4779674b6ef399e6f2017010f68986a50d8e28186eb4e983f219e29c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:25:27 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:25:27 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:25:27 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:25:27 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:25:27 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:25:27 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:25:27 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:25:27 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bac65bc4241d3923db3f66875ab11443bd160bb6bd5933daebe0aa0f1eaad9f`  
		Last Modified: Tue, 15 Dec 2026 20:25:32 GMT  
		Size: 7.7 MB (7734102 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:595d7669fd109235e6e405f681dcd67b353385ea40a256fb2fb9e2071786bbd8`  
		Last Modified: Tue, 15 Dec 2026 20:25:31 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61c6d32baea6d61f61cc7e87cedbc78e8fda25a79557c6d3cc61c2d1a1d70174`  
		Last Modified: Tue, 15 Dec 2026 20:25:31 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:51e6386f30cb4f9cce1cad8ebf3aa7d8cdb4d9765eec49402f63927df43eba84
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15515 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:88feedf762f5ef4c7fb76f7cfddf0b2ebe4c9cebab9dea6a3870a870d257a549`

```dockerfile
```

-	Layers:
	-	`sha256:0ae1892bb9ef321ff39c9ac469efb6a62856c2bade121e599e1976651d2920c4`  
		Last Modified: Tue, 15 Dec 2026 20:25:31 GMT  
		Size: 15.5 KB (15515 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.15-alpine` - linux; arm64 variant v8

```console
$ docker pull nats@sha256:ce9c1f497da3d6c239f06c2c38879c678fe9b8c6ba65354094ca245f914e0dfd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.5 MB (11495913 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:88c4774116dbddc878b3c2bbc04a7db82d1c4fe46044c01a8cae340a327cad1d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:34:26 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:34:26 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:34:26 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:34:26 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:34:26 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:34:26 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:34:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:34:26 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51424311f061d3bc5ccf00dc2ed801b2ba3e9da6d2491f608919ab70a1bd7c01`  
		Last Modified: Tue, 15 Dec 2026 20:34:31 GMT  
		Size: 7.3 MB (7289626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7fa6a8285f552213abbd9c0bd4fa4bd4f82765af1e902f52e2c7bac1ab4a0caa`  
		Last Modified: Tue, 15 Dec 2026 20:34:30 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6c3e988ae0a07fa97425e161497eb676e353ca1ff2a84644b964531690b7fde`  
		Last Modified: Tue, 15 Dec 2026 20:34:31 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:341abfe7a6fc1831bc71931ca161a80838d85f0db68ec3c74057d884251900d5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.6 KB (15556 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:45fd9be1036e2c7afc3ec7b98aa04c74f05c21ab71ec8f6b98c9282f8ff948b1`

```dockerfile
```

-	Layers:
	-	`sha256:41aced6500877d232fb27b1ba95b3aa99701db0a80df0180c30d90f23bf73543`  
		Last Modified: Tue, 15 Dec 2026 20:34:31 GMT  
		Size: 15.6 KB (15556 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.15-alpine` - linux; ppc64le

```console
$ docker pull nats@sha256:900a9feaddea26e5e863d3c53cdfaebf7d93ba79b06e5b7941e1c1155ca7807f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.2 MB (11201836 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b015b78059ba5a0b62044f57ebbc18572f2db0e5f4fca28418d4976e0429d360`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:46:28 GMT
ADD alpine-minirootfs-3.25.0-ppc64le.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:46:28 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:24:10 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:24:10 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:24:10 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:24:11 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:24:12 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:24:12 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:24:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:24:12 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:27566861a3922d00c54c643ab0ecde690b5e51cfc5481300eed1d56fdbc4a6d9`  
		Last Modified: Fri, 04 Dec 2026 01:46:40 GMT  
		Size: 3.8 MB (3837217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98e47a75351accb21626a391a06e9497621d6a38216d6ec9473307e5e3c354ed`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 7.4 MB (7363650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6103c87f16e6ec73c5bf798047f8106b3f7fc5bbe2d5d15949271724d329822`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cc1a03de35ed5a5e40854dcfeb2e86c651dd9c123d7e97e86e69df058e7e978`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:0f5e7cf7c88d6f435d8a3ffc07e7bd999060d8a3001057aff83193d3f986353e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c2d7c9b6c9e9c3cf9ad392359dfee88f2a9e21756e5cc53e4721028830334103`

```dockerfile
```

-	Layers:
	-	`sha256:abba02da3f1fede2d2549f4ba380ec991cdd404fd5ff190ad24d3a132cb14b90`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 15.5 KB (15472 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.15-alpine` - linux; s390x

```console
$ docker pull nats@sha256:f0552a78665b937a703611ee91f800c02a2e0e66086f1541c0c78b03a1fdb90a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.5 MB (11526336 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cbd3f7da2b362e0d0f448c53c3b63a8d4ec77e6cc2e9191831832323aa43c140`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 02:02:01 GMT
ADD alpine-minirootfs-3.25.0-s390x.tar.gz / # buildkit
# Fri, 04 Dec 2026 02:02:01 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 22:22:21 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 22:22:21 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 22:22:21 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 22:22:23 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 22:22:26 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 22:22:26 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 22:22:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 22:22:26 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:678dd8ae712dc370f8fc08deb563042dd55cacf36703086c9c76cd928e23b4f2`  
		Last Modified: Fri, 04 Dec 2026 02:02:55 GMT  
		Size: 3.7 MB (3729409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afc0654cb8d242c09144f48bfa0a1059792b4c63e81df9e59f832f9ac76693d5`  
		Last Modified: Tue, 15 Dec 2026 22:22:56 GMT  
		Size: 7.8 MB (7795956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a001d46249f3a9bcd079054b0e3a1fc4612f5bad788a47b210b5b10141b65e7f`  
		Last Modified: Tue, 15 Dec 2026 22:22:55 GMT  
		Size: 561.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91ff8d6d7651068edb1793d328d5ceef6e2e1f7b3adb68ff3df3dc0aaf80bd63`  
		Last Modified: Tue, 15 Dec 2026 22:22:55 GMT  
		Size: 410.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:0fb25789ed07ea9d795527d97d04d260a5e0d0a2b9c3b30bfd26972415cec41e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.4 KB (15404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0759e73d47082de7dddd5acc0281dc155c9960e6bd3c978127e8a02acc4f325b`

```dockerfile
```

-	Layers:
	-	`sha256:d667622251112e3aefb1f18e6a4742e044c62e576e8e3142df06490be6c33cf2`  
		Last Modified: Tue, 15 Dec 2026 22:22:55 GMT  
		Size: 15.4 KB (15404 bytes)  
		MIME: application/vnd.in-toto+json

## `nats:2.15-alpine3.25`

```console
$ docker pull nats@sha256:0050e7ff21d17eb1930e244db2c8aa5e1e420920926ee66afbcd8b267add1243
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 12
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

### `nats:2.15-alpine3.25` - linux; amd64

```console
$ docker pull nats@sha256:332a0a5c14e866c1797474b6d8ca611ea06f92e02604bb981c4ee5f6e346af58
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.9 MB (11875383 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1868826a595ed86267ef92902c2bd2a07e7a24126d780a896c3616fce1a9f4c6`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:33:30 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:33:30 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:33:30 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:33:30 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:33:30 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:33:30 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:33:30 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:33:30 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b4c1030679b35a744306eb67df93c67e91cc1a2acbe54b3e4593caa9c254134`  
		Last Modified: Tue, 15 Dec 2026 20:33:35 GMT  
		Size: 8.0 MB (8004331 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc63e31d0938b3b05336236a1fefce76d2eced2e3ca2c18eae14764a1995ce26`  
		Last Modified: Tue, 15 Dec 2026 20:33:35 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:886bb7f14f326a5d547363443df40bfb3cc1ebe41e93070fe8a92a3db6cac5a6`  
		Last Modified: Tue, 15 Dec 2026 20:33:35 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:a4ae96bd764b62760201ca553c60ae86a38cd96f02c6fa57e472065154283b25
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.4 KB (15404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a76199f57bf6e6211a237bf9f33a602fc6edffd53d85084ee28cc9ee229dea13`

```dockerfile
```

-	Layers:
	-	`sha256:ea16aa93ff5049183725ff08aa8bbec1eb60b70812a0fa8944600e1e45c94c58`  
		Last Modified: Tue, 15 Dec 2026 20:33:35 GMT  
		Size: 15.4 KB (15404 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.15-alpine3.25` - linux; arm variant v6

```console
$ docker pull nats@sha256:46645f016a9f063e1318c9e451bebace79ab93993b67d1bd7660f356a098c96c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.3 MB (11321705 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f360b78b223928d712c179a676119505b2182492da153dee496804146447d94d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:26:10 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:26:10 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:26:10 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:26:10 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:26:10 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:26:10 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:26:10 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:26:10 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff890f05fd864e6ac0fc0ce12964f41b6ea0a32d7f2fa25256de607bc5d9b3dd`  
		Last Modified: Tue, 15 Dec 2026 20:26:15 GMT  
		Size: 7.7 MB (7742533 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f479ba60e5f0b9301d9fdc27560d71d57b80c8f497096ba7d016b0076b8aa8ea`  
		Last Modified: Tue, 15 Dec 2026 20:26:15 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f9977b7624c5c3550a289dc5da1472dbf561d01f30b8616d3765a57fb1dcf57`  
		Last Modified: Tue, 15 Dec 2026 20:26:15 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:e5cfa02f75993a903cc6a779d45db9365dbc40467b1298c10c8134bd70ec9a97
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15515 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9d07d4f614205cc66bdec741088092c1afb5dd39c050a5dafad4c417b292b1f2`

```dockerfile
```

-	Layers:
	-	`sha256:d678aaf0bdf7a1fea0371c192a6e97ad4a2d18337da3e207fa5333153b05c1f4`  
		Last Modified: Tue, 15 Dec 2026 20:26:15 GMT  
		Size: 15.5 KB (15515 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.15-alpine3.25` - linux; arm variant v7

```console
$ docker pull nats@sha256:ae4d4291849ece291f3d8a3a84dd84acb88b3e849b4c6290cb10bb2096ba7014
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.0 MB (11020587 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2db7f0ed4779674b6ef399e6f2017010f68986a50d8e28186eb4e983f219e29c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:25:27 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:25:27 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:25:27 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:25:27 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:25:27 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:25:27 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:25:27 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:25:27 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bac65bc4241d3923db3f66875ab11443bd160bb6bd5933daebe0aa0f1eaad9f`  
		Last Modified: Tue, 15 Dec 2026 20:25:32 GMT  
		Size: 7.7 MB (7734102 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:595d7669fd109235e6e405f681dcd67b353385ea40a256fb2fb9e2071786bbd8`  
		Last Modified: Tue, 15 Dec 2026 20:25:31 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61c6d32baea6d61f61cc7e87cedbc78e8fda25a79557c6d3cc61c2d1a1d70174`  
		Last Modified: Tue, 15 Dec 2026 20:25:31 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:51e6386f30cb4f9cce1cad8ebf3aa7d8cdb4d9765eec49402f63927df43eba84
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15515 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:88feedf762f5ef4c7fb76f7cfddf0b2ebe4c9cebab9dea6a3870a870d257a549`

```dockerfile
```

-	Layers:
	-	`sha256:0ae1892bb9ef321ff39c9ac469efb6a62856c2bade121e599e1976651d2920c4`  
		Last Modified: Tue, 15 Dec 2026 20:25:31 GMT  
		Size: 15.5 KB (15515 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.15-alpine3.25` - linux; arm64 variant v8

```console
$ docker pull nats@sha256:ce9c1f497da3d6c239f06c2c38879c678fe9b8c6ba65354094ca245f914e0dfd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.5 MB (11495913 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:88c4774116dbddc878b3c2bbc04a7db82d1c4fe46044c01a8cae340a327cad1d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:34:26 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:34:26 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:34:26 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:34:26 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:34:26 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:34:26 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:34:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:34:26 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51424311f061d3bc5ccf00dc2ed801b2ba3e9da6d2491f608919ab70a1bd7c01`  
		Last Modified: Tue, 15 Dec 2026 20:34:31 GMT  
		Size: 7.3 MB (7289626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7fa6a8285f552213abbd9c0bd4fa4bd4f82765af1e902f52e2c7bac1ab4a0caa`  
		Last Modified: Tue, 15 Dec 2026 20:34:30 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6c3e988ae0a07fa97425e161497eb676e353ca1ff2a84644b964531690b7fde`  
		Last Modified: Tue, 15 Dec 2026 20:34:31 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:341abfe7a6fc1831bc71931ca161a80838d85f0db68ec3c74057d884251900d5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.6 KB (15556 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:45fd9be1036e2c7afc3ec7b98aa04c74f05c21ab71ec8f6b98c9282f8ff948b1`

```dockerfile
```

-	Layers:
	-	`sha256:41aced6500877d232fb27b1ba95b3aa99701db0a80df0180c30d90f23bf73543`  
		Last Modified: Tue, 15 Dec 2026 20:34:31 GMT  
		Size: 15.6 KB (15556 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.15-alpine3.25` - linux; ppc64le

```console
$ docker pull nats@sha256:900a9feaddea26e5e863d3c53cdfaebf7d93ba79b06e5b7941e1c1155ca7807f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.2 MB (11201836 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b015b78059ba5a0b62044f57ebbc18572f2db0e5f4fca28418d4976e0429d360`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:46:28 GMT
ADD alpine-minirootfs-3.25.0-ppc64le.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:46:28 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:24:10 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:24:10 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:24:10 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:24:11 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:24:12 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:24:12 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:24:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:24:12 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:27566861a3922d00c54c643ab0ecde690b5e51cfc5481300eed1d56fdbc4a6d9`  
		Last Modified: Fri, 04 Dec 2026 01:46:40 GMT  
		Size: 3.8 MB (3837217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98e47a75351accb21626a391a06e9497621d6a38216d6ec9473307e5e3c354ed`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 7.4 MB (7363650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6103c87f16e6ec73c5bf798047f8106b3f7fc5bbe2d5d15949271724d329822`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cc1a03de35ed5a5e40854dcfeb2e86c651dd9c123d7e97e86e69df058e7e978`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:0f5e7cf7c88d6f435d8a3ffc07e7bd999060d8a3001057aff83193d3f986353e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c2d7c9b6c9e9c3cf9ad392359dfee88f2a9e21756e5cc53e4721028830334103`

```dockerfile
```

-	Layers:
	-	`sha256:abba02da3f1fede2d2549f4ba380ec991cdd404fd5ff190ad24d3a132cb14b90`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 15.5 KB (15472 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.15-alpine3.25` - linux; s390x

```console
$ docker pull nats@sha256:f0552a78665b937a703611ee91f800c02a2e0e66086f1541c0c78b03a1fdb90a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.5 MB (11526336 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cbd3f7da2b362e0d0f448c53c3b63a8d4ec77e6cc2e9191831832323aa43c140`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 02:02:01 GMT
ADD alpine-minirootfs-3.25.0-s390x.tar.gz / # buildkit
# Fri, 04 Dec 2026 02:02:01 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 22:22:21 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 22:22:21 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 22:22:21 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 22:22:23 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 22:22:26 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 22:22:26 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 22:22:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 22:22:26 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:678dd8ae712dc370f8fc08deb563042dd55cacf36703086c9c76cd928e23b4f2`  
		Last Modified: Fri, 04 Dec 2026 02:02:55 GMT  
		Size: 3.7 MB (3729409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afc0654cb8d242c09144f48bfa0a1059792b4c63e81df9e59f832f9ac76693d5`  
		Last Modified: Tue, 15 Dec 2026 22:22:56 GMT  
		Size: 7.8 MB (7795956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a001d46249f3a9bcd079054b0e3a1fc4612f5bad788a47b210b5b10141b65e7f`  
		Last Modified: Tue, 15 Dec 2026 22:22:55 GMT  
		Size: 561.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91ff8d6d7651068edb1793d328d5ceef6e2e1f7b3adb68ff3df3dc0aaf80bd63`  
		Last Modified: Tue, 15 Dec 2026 22:22:55 GMT  
		Size: 410.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:0fb25789ed07ea9d795527d97d04d260a5e0d0a2b9c3b30bfd26972415cec41e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.4 KB (15404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0759e73d47082de7dddd5acc0281dc155c9960e6bd3c978127e8a02acc4f325b`

```dockerfile
```

-	Layers:
	-	`sha256:d667622251112e3aefb1f18e6a4742e044c62e576e8e3142df06490be6c33cf2`  
		Last Modified: Tue, 15 Dec 2026 22:22:55 GMT  
		Size: 15.4 KB (15404 bytes)  
		MIME: application/vnd.in-toto+json

## `nats:2.15-linux`

```console
$ docker pull nats@sha256:accc0ea90adb9bdfda75d3ccd9b42f2f3780547a7a5bad7d2df805115f2a5409
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 12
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

### `nats:2.15-linux` - linux; amd64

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

### `nats:2.15-linux` - unknown; unknown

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

### `nats:2.15-linux` - linux; arm variant v6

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

### `nats:2.15-linux` - unknown; unknown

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

### `nats:2.15-linux` - linux; arm variant v7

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

### `nats:2.15-linux` - unknown; unknown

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

### `nats:2.15-linux` - linux; arm64 variant v8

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

### `nats:2.15-linux` - unknown; unknown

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

### `nats:2.15-linux` - linux; ppc64le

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

### `nats:2.15-linux` - unknown; unknown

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

### `nats:2.15-linux` - linux; s390x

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

### `nats:2.15-linux` - unknown; unknown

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

## `nats:2.15-nanoserver`

```console
$ docker pull nats@sha256:803f7415850c2ef081a99e0008ae6fcbfda2294697bc7c72bd173ea2351fcfa8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `nats:2.15-nanoserver` - windows version 10.0.20348.6019; amd64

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

## `nats:2.15-nanoserver-ltsc2022`

```console
$ docker pull nats@sha256:803f7415850c2ef081a99e0008ae6fcbfda2294697bc7c72bd173ea2351fcfa8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `nats:2.15-nanoserver-ltsc2022` - windows version 10.0.20348.6019; amd64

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

## `nats:2.15-scratch`

```console
$ docker pull nats@sha256:accc0ea90adb9bdfda75d3ccd9b42f2f3780547a7a5bad7d2df805115f2a5409
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 12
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

### `nats:2.15-scratch` - linux; amd64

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

### `nats:2.15-scratch` - unknown; unknown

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

### `nats:2.15-scratch` - linux; arm variant v6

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

### `nats:2.15-scratch` - unknown; unknown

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

### `nats:2.15-scratch` - linux; arm variant v7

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

### `nats:2.15-scratch` - unknown; unknown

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

### `nats:2.15-scratch` - linux; arm64 variant v8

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

### `nats:2.15-scratch` - unknown; unknown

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

### `nats:2.15-scratch` - linux; ppc64le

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

### `nats:2.15-scratch` - unknown; unknown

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

### `nats:2.15-scratch` - linux; s390x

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

### `nats:2.15-scratch` - unknown; unknown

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

## `nats:2.15-windowsservercore`

```console
$ docker pull nats@sha256:7afc62671c91f3023b806a33a52051b8c96977ab0d6b3934d2c614962710e7bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `nats:2.15-windowsservercore` - windows version 10.0.20348.6019; amd64

```console
$ docker pull nats@sha256:478110eba99f2a1515c34f107b3ccceb948d588fd67d82f44f2ae094f217cd88
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2269858163 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5b549492b1f63c840d9dfabcec9e6186a4ceb0768f17334eea66a10e800da042`
-	Entrypoint: `["C:\\nats-server.exe"]`
-	Default Command: `["--config","nats-server.conf"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Tue, 15 Dec 2026 21:14:22 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop';]
# Tue, 15 Dec 2026 21:14:24 GMT
ENV NATS_DOCKERIZED=1
# Tue, 15 Dec 2026 21:14:25 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 21:14:26 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 21:14:27 GMT
ENV NATS_SERVER_DOWNLOAD=https://github.com/nats-io/nats-server/releases/download/v2.15.4/nats-server-v2.15.4-windows-amd64.zip
# Tue, 15 Dec 2026 21:14:28 GMT
ENV NATS_SERVER_SHASUM=77775b4a249eaceb3c582c3332cd8861ad0588fbdfaef07107cacb8ab601530e
# Tue, 15 Dec 2026 21:15:10 GMT
RUN Set-PSDebug -Trace 2
# Tue, 15 Dec 2026 21:15:29 GMT
RUN Write-Host ('downloading from {0} ...' -f $env:NATS_SERVER_DOWNLOAD); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:NATS_SERVER_DOWNLOAD -OutFile nats.zip; 		Write-Host ('verifying sha256 ({0}) ...' -f $env:NATS_SERVER_SHASUM); 	if ((Get-FileHash nats.zip -Algorithm sha256).Hash -ne $env:NATS_SERVER_SHASUM) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 	Write-Host 'extracting nats.zip'; 	Expand-Archive -Path 'nats.zip' -DestinationPath .; 		Write-Host 'copying binary'; 	Copy-Item nats-server-v*/nats-server.exe -Destination C:\\nats-server.exe; 		Write-Host 'cleaning up'; 	Remove-Item -Force nats.zip; 	Remove-Item -Recurse -Force nats-server-v*; 		Write-Host 'complete.';
# Tue, 15 Dec 2026 21:15:30 GMT
COPY file:955816fff9b6400a43d9954c1d8f3dc8ab654bfbdf5936157955e3e678752b7b in C:\nats-server.conf 
# Tue, 15 Dec 2026 21:15:31 GMT
EXPOSE 4222 6222 8222
# Tue, 15 Dec 2026 21:15:31 GMT
ENTRYPOINT ["C:\\nats-server.exe"]
# Tue, 15 Dec 2026 21:15:32 GMT
CMD ["--config" "nats-server.conf"]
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
	-	`sha256:2143a7ca7c5b100e5db8a34e22fd4866f12493dd9073a432adaf241162572dfb`  
		Last Modified: Tue, 15 Dec 2026 21:15:40 GMT  
		Size: 1.3 KB (1315 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1d10ce1bca8257a6960303e4319287f9668413a5cdce335b6b18fee51be0f988`  
		Last Modified: Tue, 15 Dec 2026 21:15:40 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b4ce7181532bff5a82da67da40cbf2dacb3711f90f216798a7801ece0a54599e`  
		Last Modified: Tue, 15 Dec 2026 21:15:40 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:14b02ce431b580bd74e18618e4580a560ffed2ce617b2c35cae62e9c4155201c`  
		Last Modified: Tue, 15 Dec 2026 21:15:38 GMT  
		Size: 1.3 KB (1337 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2df9e1d37ceb84928b05dd9f20ffe471583551399fcf8f1ef621a5bada6601db`  
		Last Modified: Tue, 15 Dec 2026 21:15:38 GMT  
		Size: 1.3 KB (1312 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5793fbd9e24804e90ff8a84d027d938d871750c183aeea7b5ec10c6299a803c8`  
		Last Modified: Tue, 15 Dec 2026 21:15:38 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b3ffea8ec270dfe5fa8188d3dad8fb6c39eee7e7fb7fc130bcdf30104bcf3984`  
		Last Modified: Tue, 15 Dec 2026 21:15:38 GMT  
		Size: 344.6 KB (344581 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b5164f1fc760a68d3af2bf5ac26642ec0357263ebb45920821fa55a1406a4098`  
		Last Modified: Tue, 15 Dec 2026 21:15:41 GMT  
		Size: 8.1 MB (8137077 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1a205f486aae953c175f2925896f947bcc84e410c3dfa99c0819f62a8a58cd3e`  
		Last Modified: Tue, 15 Dec 2026 21:15:36 GMT  
		Size: 1.9 KB (1889 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3d862124e23410b6fdc40576b47a7ef1cfb66e805483eade53125e03409aebc4`  
		Last Modified: Tue, 15 Dec 2026 21:15:36 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ee24ae0dea031899830d35b38b5788a4e5e1dabdb39a5906fdd1821b5e7b2af1`  
		Last Modified: Tue, 15 Dec 2026 21:15:36 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:66f56da358441ddac2dfb41ad60e7ffc56fb889cab00e1cd9b4c64e8464afa20`  
		Last Modified: Tue, 15 Dec 2026 21:15:36 GMT  
		Size: 1.3 KB (1296 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

## `nats:2.15-windowsservercore-ltsc2022`

```console
$ docker pull nats@sha256:7afc62671c91f3023b806a33a52051b8c96977ab0d6b3934d2c614962710e7bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `nats:2.15-windowsservercore-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull nats@sha256:478110eba99f2a1515c34f107b3ccceb948d588fd67d82f44f2ae094f217cd88
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2269858163 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5b549492b1f63c840d9dfabcec9e6186a4ceb0768f17334eea66a10e800da042`
-	Entrypoint: `["C:\\nats-server.exe"]`
-	Default Command: `["--config","nats-server.conf"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Tue, 15 Dec 2026 21:14:22 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop';]
# Tue, 15 Dec 2026 21:14:24 GMT
ENV NATS_DOCKERIZED=1
# Tue, 15 Dec 2026 21:14:25 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 21:14:26 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 21:14:27 GMT
ENV NATS_SERVER_DOWNLOAD=https://github.com/nats-io/nats-server/releases/download/v2.15.4/nats-server-v2.15.4-windows-amd64.zip
# Tue, 15 Dec 2026 21:14:28 GMT
ENV NATS_SERVER_SHASUM=77775b4a249eaceb3c582c3332cd8861ad0588fbdfaef07107cacb8ab601530e
# Tue, 15 Dec 2026 21:15:10 GMT
RUN Set-PSDebug -Trace 2
# Tue, 15 Dec 2026 21:15:29 GMT
RUN Write-Host ('downloading from {0} ...' -f $env:NATS_SERVER_DOWNLOAD); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:NATS_SERVER_DOWNLOAD -OutFile nats.zip; 		Write-Host ('verifying sha256 ({0}) ...' -f $env:NATS_SERVER_SHASUM); 	if ((Get-FileHash nats.zip -Algorithm sha256).Hash -ne $env:NATS_SERVER_SHASUM) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 	Write-Host 'extracting nats.zip'; 	Expand-Archive -Path 'nats.zip' -DestinationPath .; 		Write-Host 'copying binary'; 	Copy-Item nats-server-v*/nats-server.exe -Destination C:\\nats-server.exe; 		Write-Host 'cleaning up'; 	Remove-Item -Force nats.zip; 	Remove-Item -Recurse -Force nats-server-v*; 		Write-Host 'complete.';
# Tue, 15 Dec 2026 21:15:30 GMT
COPY file:955816fff9b6400a43d9954c1d8f3dc8ab654bfbdf5936157955e3e678752b7b in C:\nats-server.conf 
# Tue, 15 Dec 2026 21:15:31 GMT
EXPOSE 4222 6222 8222
# Tue, 15 Dec 2026 21:15:31 GMT
ENTRYPOINT ["C:\\nats-server.exe"]
# Tue, 15 Dec 2026 21:15:32 GMT
CMD ["--config" "nats-server.conf"]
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
	-	`sha256:2143a7ca7c5b100e5db8a34e22fd4866f12493dd9073a432adaf241162572dfb`  
		Last Modified: Tue, 15 Dec 2026 21:15:40 GMT  
		Size: 1.3 KB (1315 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1d10ce1bca8257a6960303e4319287f9668413a5cdce335b6b18fee51be0f988`  
		Last Modified: Tue, 15 Dec 2026 21:15:40 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b4ce7181532bff5a82da67da40cbf2dacb3711f90f216798a7801ece0a54599e`  
		Last Modified: Tue, 15 Dec 2026 21:15:40 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:14b02ce431b580bd74e18618e4580a560ffed2ce617b2c35cae62e9c4155201c`  
		Last Modified: Tue, 15 Dec 2026 21:15:38 GMT  
		Size: 1.3 KB (1337 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2df9e1d37ceb84928b05dd9f20ffe471583551399fcf8f1ef621a5bada6601db`  
		Last Modified: Tue, 15 Dec 2026 21:15:38 GMT  
		Size: 1.3 KB (1312 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5793fbd9e24804e90ff8a84d027d938d871750c183aeea7b5ec10c6299a803c8`  
		Last Modified: Tue, 15 Dec 2026 21:15:38 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b3ffea8ec270dfe5fa8188d3dad8fb6c39eee7e7fb7fc130bcdf30104bcf3984`  
		Last Modified: Tue, 15 Dec 2026 21:15:38 GMT  
		Size: 344.6 KB (344581 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b5164f1fc760a68d3af2bf5ac26642ec0357263ebb45920821fa55a1406a4098`  
		Last Modified: Tue, 15 Dec 2026 21:15:41 GMT  
		Size: 8.1 MB (8137077 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1a205f486aae953c175f2925896f947bcc84e410c3dfa99c0819f62a8a58cd3e`  
		Last Modified: Tue, 15 Dec 2026 21:15:36 GMT  
		Size: 1.9 KB (1889 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3d862124e23410b6fdc40576b47a7ef1cfb66e805483eade53125e03409aebc4`  
		Last Modified: Tue, 15 Dec 2026 21:15:36 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ee24ae0dea031899830d35b38b5788a4e5e1dabdb39a5906fdd1821b5e7b2af1`  
		Last Modified: Tue, 15 Dec 2026 21:15:36 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:66f56da358441ddac2dfb41ad60e7ffc56fb889cab00e1cd9b4c64e8464afa20`  
		Last Modified: Tue, 15 Dec 2026 21:15:36 GMT  
		Size: 1.3 KB (1296 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

## `nats:2.15.4`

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

### `nats:2.15.4` - linux; amd64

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

### `nats:2.15.4` - unknown; unknown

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

### `nats:2.15.4` - linux; arm variant v6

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

### `nats:2.15.4` - unknown; unknown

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

### `nats:2.15.4` - linux; arm variant v7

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

### `nats:2.15.4` - unknown; unknown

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

### `nats:2.15.4` - linux; arm64 variant v8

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

### `nats:2.15.4` - unknown; unknown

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

### `nats:2.15.4` - linux; ppc64le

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

### `nats:2.15.4` - unknown; unknown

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

### `nats:2.15.4` - linux; s390x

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

### `nats:2.15.4` - unknown; unknown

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

### `nats:2.15.4` - windows version 10.0.20348.6019; amd64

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

## `nats:2.15.4-alpine`

```console
$ docker pull nats@sha256:0050e7ff21d17eb1930e244db2c8aa5e1e420920926ee66afbcd8b267add1243
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 12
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

### `nats:2.15.4-alpine` - linux; amd64

```console
$ docker pull nats@sha256:332a0a5c14e866c1797474b6d8ca611ea06f92e02604bb981c4ee5f6e346af58
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.9 MB (11875383 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1868826a595ed86267ef92902c2bd2a07e7a24126d780a896c3616fce1a9f4c6`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:33:30 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:33:30 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:33:30 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:33:30 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:33:30 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:33:30 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:33:30 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:33:30 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b4c1030679b35a744306eb67df93c67e91cc1a2acbe54b3e4593caa9c254134`  
		Last Modified: Tue, 15 Dec 2026 20:33:35 GMT  
		Size: 8.0 MB (8004331 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc63e31d0938b3b05336236a1fefce76d2eced2e3ca2c18eae14764a1995ce26`  
		Last Modified: Tue, 15 Dec 2026 20:33:35 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:886bb7f14f326a5d547363443df40bfb3cc1ebe41e93070fe8a92a3db6cac5a6`  
		Last Modified: Tue, 15 Dec 2026 20:33:35 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15.4-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:a4ae96bd764b62760201ca553c60ae86a38cd96f02c6fa57e472065154283b25
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.4 KB (15404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a76199f57bf6e6211a237bf9f33a602fc6edffd53d85084ee28cc9ee229dea13`

```dockerfile
```

-	Layers:
	-	`sha256:ea16aa93ff5049183725ff08aa8bbec1eb60b70812a0fa8944600e1e45c94c58`  
		Last Modified: Tue, 15 Dec 2026 20:33:35 GMT  
		Size: 15.4 KB (15404 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.15.4-alpine` - linux; arm variant v6

```console
$ docker pull nats@sha256:46645f016a9f063e1318c9e451bebace79ab93993b67d1bd7660f356a098c96c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.3 MB (11321705 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f360b78b223928d712c179a676119505b2182492da153dee496804146447d94d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:26:10 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:26:10 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:26:10 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:26:10 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:26:10 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:26:10 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:26:10 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:26:10 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff890f05fd864e6ac0fc0ce12964f41b6ea0a32d7f2fa25256de607bc5d9b3dd`  
		Last Modified: Tue, 15 Dec 2026 20:26:15 GMT  
		Size: 7.7 MB (7742533 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f479ba60e5f0b9301d9fdc27560d71d57b80c8f497096ba7d016b0076b8aa8ea`  
		Last Modified: Tue, 15 Dec 2026 20:26:15 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f9977b7624c5c3550a289dc5da1472dbf561d01f30b8616d3765a57fb1dcf57`  
		Last Modified: Tue, 15 Dec 2026 20:26:15 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15.4-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:e5cfa02f75993a903cc6a779d45db9365dbc40467b1298c10c8134bd70ec9a97
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15515 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9d07d4f614205cc66bdec741088092c1afb5dd39c050a5dafad4c417b292b1f2`

```dockerfile
```

-	Layers:
	-	`sha256:d678aaf0bdf7a1fea0371c192a6e97ad4a2d18337da3e207fa5333153b05c1f4`  
		Last Modified: Tue, 15 Dec 2026 20:26:15 GMT  
		Size: 15.5 KB (15515 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.15.4-alpine` - linux; arm variant v7

```console
$ docker pull nats@sha256:ae4d4291849ece291f3d8a3a84dd84acb88b3e849b4c6290cb10bb2096ba7014
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.0 MB (11020587 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2db7f0ed4779674b6ef399e6f2017010f68986a50d8e28186eb4e983f219e29c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:25:27 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:25:27 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:25:27 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:25:27 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:25:27 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:25:27 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:25:27 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:25:27 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bac65bc4241d3923db3f66875ab11443bd160bb6bd5933daebe0aa0f1eaad9f`  
		Last Modified: Tue, 15 Dec 2026 20:25:32 GMT  
		Size: 7.7 MB (7734102 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:595d7669fd109235e6e405f681dcd67b353385ea40a256fb2fb9e2071786bbd8`  
		Last Modified: Tue, 15 Dec 2026 20:25:31 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61c6d32baea6d61f61cc7e87cedbc78e8fda25a79557c6d3cc61c2d1a1d70174`  
		Last Modified: Tue, 15 Dec 2026 20:25:31 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15.4-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:51e6386f30cb4f9cce1cad8ebf3aa7d8cdb4d9765eec49402f63927df43eba84
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15515 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:88feedf762f5ef4c7fb76f7cfddf0b2ebe4c9cebab9dea6a3870a870d257a549`

```dockerfile
```

-	Layers:
	-	`sha256:0ae1892bb9ef321ff39c9ac469efb6a62856c2bade121e599e1976651d2920c4`  
		Last Modified: Tue, 15 Dec 2026 20:25:31 GMT  
		Size: 15.5 KB (15515 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.15.4-alpine` - linux; arm64 variant v8

```console
$ docker pull nats@sha256:ce9c1f497da3d6c239f06c2c38879c678fe9b8c6ba65354094ca245f914e0dfd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.5 MB (11495913 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:88c4774116dbddc878b3c2bbc04a7db82d1c4fe46044c01a8cae340a327cad1d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:34:26 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:34:26 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:34:26 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:34:26 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:34:26 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:34:26 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:34:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:34:26 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51424311f061d3bc5ccf00dc2ed801b2ba3e9da6d2491f608919ab70a1bd7c01`  
		Last Modified: Tue, 15 Dec 2026 20:34:31 GMT  
		Size: 7.3 MB (7289626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7fa6a8285f552213abbd9c0bd4fa4bd4f82765af1e902f52e2c7bac1ab4a0caa`  
		Last Modified: Tue, 15 Dec 2026 20:34:30 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6c3e988ae0a07fa97425e161497eb676e353ca1ff2a84644b964531690b7fde`  
		Last Modified: Tue, 15 Dec 2026 20:34:31 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15.4-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:341abfe7a6fc1831bc71931ca161a80838d85f0db68ec3c74057d884251900d5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.6 KB (15556 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:45fd9be1036e2c7afc3ec7b98aa04c74f05c21ab71ec8f6b98c9282f8ff948b1`

```dockerfile
```

-	Layers:
	-	`sha256:41aced6500877d232fb27b1ba95b3aa99701db0a80df0180c30d90f23bf73543`  
		Last Modified: Tue, 15 Dec 2026 20:34:31 GMT  
		Size: 15.6 KB (15556 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.15.4-alpine` - linux; ppc64le

```console
$ docker pull nats@sha256:900a9feaddea26e5e863d3c53cdfaebf7d93ba79b06e5b7941e1c1155ca7807f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.2 MB (11201836 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b015b78059ba5a0b62044f57ebbc18572f2db0e5f4fca28418d4976e0429d360`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:46:28 GMT
ADD alpine-minirootfs-3.25.0-ppc64le.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:46:28 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:24:10 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:24:10 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:24:10 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:24:11 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:24:12 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:24:12 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:24:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:24:12 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:27566861a3922d00c54c643ab0ecde690b5e51cfc5481300eed1d56fdbc4a6d9`  
		Last Modified: Fri, 04 Dec 2026 01:46:40 GMT  
		Size: 3.8 MB (3837217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98e47a75351accb21626a391a06e9497621d6a38216d6ec9473307e5e3c354ed`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 7.4 MB (7363650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6103c87f16e6ec73c5bf798047f8106b3f7fc5bbe2d5d15949271724d329822`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cc1a03de35ed5a5e40854dcfeb2e86c651dd9c123d7e97e86e69df058e7e978`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15.4-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:0f5e7cf7c88d6f435d8a3ffc07e7bd999060d8a3001057aff83193d3f986353e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c2d7c9b6c9e9c3cf9ad392359dfee88f2a9e21756e5cc53e4721028830334103`

```dockerfile
```

-	Layers:
	-	`sha256:abba02da3f1fede2d2549f4ba380ec991cdd404fd5ff190ad24d3a132cb14b90`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 15.5 KB (15472 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.15.4-alpine` - linux; s390x

```console
$ docker pull nats@sha256:f0552a78665b937a703611ee91f800c02a2e0e66086f1541c0c78b03a1fdb90a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.5 MB (11526336 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cbd3f7da2b362e0d0f448c53c3b63a8d4ec77e6cc2e9191831832323aa43c140`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 02:02:01 GMT
ADD alpine-minirootfs-3.25.0-s390x.tar.gz / # buildkit
# Fri, 04 Dec 2026 02:02:01 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 22:22:21 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 22:22:21 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 22:22:21 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 22:22:23 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 22:22:26 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 22:22:26 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 22:22:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 22:22:26 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:678dd8ae712dc370f8fc08deb563042dd55cacf36703086c9c76cd928e23b4f2`  
		Last Modified: Fri, 04 Dec 2026 02:02:55 GMT  
		Size: 3.7 MB (3729409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afc0654cb8d242c09144f48bfa0a1059792b4c63e81df9e59f832f9ac76693d5`  
		Last Modified: Tue, 15 Dec 2026 22:22:56 GMT  
		Size: 7.8 MB (7795956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a001d46249f3a9bcd079054b0e3a1fc4612f5bad788a47b210b5b10141b65e7f`  
		Last Modified: Tue, 15 Dec 2026 22:22:55 GMT  
		Size: 561.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91ff8d6d7651068edb1793d328d5ceef6e2e1f7b3adb68ff3df3dc0aaf80bd63`  
		Last Modified: Tue, 15 Dec 2026 22:22:55 GMT  
		Size: 410.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15.4-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:0fb25789ed07ea9d795527d97d04d260a5e0d0a2b9c3b30bfd26972415cec41e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.4 KB (15404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0759e73d47082de7dddd5acc0281dc155c9960e6bd3c978127e8a02acc4f325b`

```dockerfile
```

-	Layers:
	-	`sha256:d667622251112e3aefb1f18e6a4742e044c62e576e8e3142df06490be6c33cf2`  
		Last Modified: Tue, 15 Dec 2026 22:22:55 GMT  
		Size: 15.4 KB (15404 bytes)  
		MIME: application/vnd.in-toto+json

## `nats:2.15.4-alpine3.25`

```console
$ docker pull nats@sha256:0050e7ff21d17eb1930e244db2c8aa5e1e420920926ee66afbcd8b267add1243
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 12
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

### `nats:2.15.4-alpine3.25` - linux; amd64

```console
$ docker pull nats@sha256:332a0a5c14e866c1797474b6d8ca611ea06f92e02604bb981c4ee5f6e346af58
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.9 MB (11875383 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1868826a595ed86267ef92902c2bd2a07e7a24126d780a896c3616fce1a9f4c6`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:33:30 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:33:30 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:33:30 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:33:30 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:33:30 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:33:30 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:33:30 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:33:30 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b4c1030679b35a744306eb67df93c67e91cc1a2acbe54b3e4593caa9c254134`  
		Last Modified: Tue, 15 Dec 2026 20:33:35 GMT  
		Size: 8.0 MB (8004331 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc63e31d0938b3b05336236a1fefce76d2eced2e3ca2c18eae14764a1995ce26`  
		Last Modified: Tue, 15 Dec 2026 20:33:35 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:886bb7f14f326a5d547363443df40bfb3cc1ebe41e93070fe8a92a3db6cac5a6`  
		Last Modified: Tue, 15 Dec 2026 20:33:35 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15.4-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:a4ae96bd764b62760201ca553c60ae86a38cd96f02c6fa57e472065154283b25
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.4 KB (15404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a76199f57bf6e6211a237bf9f33a602fc6edffd53d85084ee28cc9ee229dea13`

```dockerfile
```

-	Layers:
	-	`sha256:ea16aa93ff5049183725ff08aa8bbec1eb60b70812a0fa8944600e1e45c94c58`  
		Last Modified: Tue, 15 Dec 2026 20:33:35 GMT  
		Size: 15.4 KB (15404 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.15.4-alpine3.25` - linux; arm variant v6

```console
$ docker pull nats@sha256:46645f016a9f063e1318c9e451bebace79ab93993b67d1bd7660f356a098c96c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.3 MB (11321705 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f360b78b223928d712c179a676119505b2182492da153dee496804146447d94d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:26:10 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:26:10 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:26:10 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:26:10 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:26:10 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:26:10 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:26:10 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:26:10 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff890f05fd864e6ac0fc0ce12964f41b6ea0a32d7f2fa25256de607bc5d9b3dd`  
		Last Modified: Tue, 15 Dec 2026 20:26:15 GMT  
		Size: 7.7 MB (7742533 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f479ba60e5f0b9301d9fdc27560d71d57b80c8f497096ba7d016b0076b8aa8ea`  
		Last Modified: Tue, 15 Dec 2026 20:26:15 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f9977b7624c5c3550a289dc5da1472dbf561d01f30b8616d3765a57fb1dcf57`  
		Last Modified: Tue, 15 Dec 2026 20:26:15 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15.4-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:e5cfa02f75993a903cc6a779d45db9365dbc40467b1298c10c8134bd70ec9a97
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15515 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9d07d4f614205cc66bdec741088092c1afb5dd39c050a5dafad4c417b292b1f2`

```dockerfile
```

-	Layers:
	-	`sha256:d678aaf0bdf7a1fea0371c192a6e97ad4a2d18337da3e207fa5333153b05c1f4`  
		Last Modified: Tue, 15 Dec 2026 20:26:15 GMT  
		Size: 15.5 KB (15515 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.15.4-alpine3.25` - linux; arm variant v7

```console
$ docker pull nats@sha256:ae4d4291849ece291f3d8a3a84dd84acb88b3e849b4c6290cb10bb2096ba7014
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.0 MB (11020587 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2db7f0ed4779674b6ef399e6f2017010f68986a50d8e28186eb4e983f219e29c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:25:27 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:25:27 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:25:27 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:25:27 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:25:27 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:25:27 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:25:27 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:25:27 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bac65bc4241d3923db3f66875ab11443bd160bb6bd5933daebe0aa0f1eaad9f`  
		Last Modified: Tue, 15 Dec 2026 20:25:32 GMT  
		Size: 7.7 MB (7734102 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:595d7669fd109235e6e405f681dcd67b353385ea40a256fb2fb9e2071786bbd8`  
		Last Modified: Tue, 15 Dec 2026 20:25:31 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61c6d32baea6d61f61cc7e87cedbc78e8fda25a79557c6d3cc61c2d1a1d70174`  
		Last Modified: Tue, 15 Dec 2026 20:25:31 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15.4-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:51e6386f30cb4f9cce1cad8ebf3aa7d8cdb4d9765eec49402f63927df43eba84
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15515 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:88feedf762f5ef4c7fb76f7cfddf0b2ebe4c9cebab9dea6a3870a870d257a549`

```dockerfile
```

-	Layers:
	-	`sha256:0ae1892bb9ef321ff39c9ac469efb6a62856c2bade121e599e1976651d2920c4`  
		Last Modified: Tue, 15 Dec 2026 20:25:31 GMT  
		Size: 15.5 KB (15515 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.15.4-alpine3.25` - linux; arm64 variant v8

```console
$ docker pull nats@sha256:ce9c1f497da3d6c239f06c2c38879c678fe9b8c6ba65354094ca245f914e0dfd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.5 MB (11495913 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:88c4774116dbddc878b3c2bbc04a7db82d1c4fe46044c01a8cae340a327cad1d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:34:26 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:34:26 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:34:26 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:34:26 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:34:26 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:34:26 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:34:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:34:26 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51424311f061d3bc5ccf00dc2ed801b2ba3e9da6d2491f608919ab70a1bd7c01`  
		Last Modified: Tue, 15 Dec 2026 20:34:31 GMT  
		Size: 7.3 MB (7289626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7fa6a8285f552213abbd9c0bd4fa4bd4f82765af1e902f52e2c7bac1ab4a0caa`  
		Last Modified: Tue, 15 Dec 2026 20:34:30 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6c3e988ae0a07fa97425e161497eb676e353ca1ff2a84644b964531690b7fde`  
		Last Modified: Tue, 15 Dec 2026 20:34:31 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15.4-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:341abfe7a6fc1831bc71931ca161a80838d85f0db68ec3c74057d884251900d5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.6 KB (15556 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:45fd9be1036e2c7afc3ec7b98aa04c74f05c21ab71ec8f6b98c9282f8ff948b1`

```dockerfile
```

-	Layers:
	-	`sha256:41aced6500877d232fb27b1ba95b3aa99701db0a80df0180c30d90f23bf73543`  
		Last Modified: Tue, 15 Dec 2026 20:34:31 GMT  
		Size: 15.6 KB (15556 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.15.4-alpine3.25` - linux; ppc64le

```console
$ docker pull nats@sha256:900a9feaddea26e5e863d3c53cdfaebf7d93ba79b06e5b7941e1c1155ca7807f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.2 MB (11201836 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b015b78059ba5a0b62044f57ebbc18572f2db0e5f4fca28418d4976e0429d360`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:46:28 GMT
ADD alpine-minirootfs-3.25.0-ppc64le.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:46:28 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:24:10 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:24:10 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:24:10 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:24:11 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:24:12 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:24:12 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:24:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:24:12 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:27566861a3922d00c54c643ab0ecde690b5e51cfc5481300eed1d56fdbc4a6d9`  
		Last Modified: Fri, 04 Dec 2026 01:46:40 GMT  
		Size: 3.8 MB (3837217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98e47a75351accb21626a391a06e9497621d6a38216d6ec9473307e5e3c354ed`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 7.4 MB (7363650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6103c87f16e6ec73c5bf798047f8106b3f7fc5bbe2d5d15949271724d329822`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cc1a03de35ed5a5e40854dcfeb2e86c651dd9c123d7e97e86e69df058e7e978`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15.4-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:0f5e7cf7c88d6f435d8a3ffc07e7bd999060d8a3001057aff83193d3f986353e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c2d7c9b6c9e9c3cf9ad392359dfee88f2a9e21756e5cc53e4721028830334103`

```dockerfile
```

-	Layers:
	-	`sha256:abba02da3f1fede2d2549f4ba380ec991cdd404fd5ff190ad24d3a132cb14b90`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 15.5 KB (15472 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.15.4-alpine3.25` - linux; s390x

```console
$ docker pull nats@sha256:f0552a78665b937a703611ee91f800c02a2e0e66086f1541c0c78b03a1fdb90a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.5 MB (11526336 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cbd3f7da2b362e0d0f448c53c3b63a8d4ec77e6cc2e9191831832323aa43c140`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 02:02:01 GMT
ADD alpine-minirootfs-3.25.0-s390x.tar.gz / # buildkit
# Fri, 04 Dec 2026 02:02:01 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 22:22:21 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 22:22:21 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 22:22:21 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 22:22:23 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 22:22:26 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 22:22:26 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 22:22:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 22:22:26 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:678dd8ae712dc370f8fc08deb563042dd55cacf36703086c9c76cd928e23b4f2`  
		Last Modified: Fri, 04 Dec 2026 02:02:55 GMT  
		Size: 3.7 MB (3729409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afc0654cb8d242c09144f48bfa0a1059792b4c63e81df9e59f832f9ac76693d5`  
		Last Modified: Tue, 15 Dec 2026 22:22:56 GMT  
		Size: 7.8 MB (7795956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a001d46249f3a9bcd079054b0e3a1fc4612f5bad788a47b210b5b10141b65e7f`  
		Last Modified: Tue, 15 Dec 2026 22:22:55 GMT  
		Size: 561.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91ff8d6d7651068edb1793d328d5ceef6e2e1f7b3adb68ff3df3dc0aaf80bd63`  
		Last Modified: Tue, 15 Dec 2026 22:22:55 GMT  
		Size: 410.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15.4-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:0fb25789ed07ea9d795527d97d04d260a5e0d0a2b9c3b30bfd26972415cec41e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.4 KB (15404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0759e73d47082de7dddd5acc0281dc155c9960e6bd3c978127e8a02acc4f325b`

```dockerfile
```

-	Layers:
	-	`sha256:d667622251112e3aefb1f18e6a4742e044c62e576e8e3142df06490be6c33cf2`  
		Last Modified: Tue, 15 Dec 2026 22:22:55 GMT  
		Size: 15.4 KB (15404 bytes)  
		MIME: application/vnd.in-toto+json

## `nats:2.15.4-linux`

```console
$ docker pull nats@sha256:accc0ea90adb9bdfda75d3ccd9b42f2f3780547a7a5bad7d2df805115f2a5409
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 12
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

### `nats:2.15.4-linux` - linux; amd64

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

### `nats:2.15.4-linux` - unknown; unknown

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

### `nats:2.15.4-linux` - linux; arm variant v6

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

### `nats:2.15.4-linux` - unknown; unknown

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

### `nats:2.15.4-linux` - linux; arm variant v7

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

### `nats:2.15.4-linux` - unknown; unknown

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

### `nats:2.15.4-linux` - linux; arm64 variant v8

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

### `nats:2.15.4-linux` - unknown; unknown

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

### `nats:2.15.4-linux` - linux; ppc64le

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

### `nats:2.15.4-linux` - unknown; unknown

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

### `nats:2.15.4-linux` - linux; s390x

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

### `nats:2.15.4-linux` - unknown; unknown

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

## `nats:2.15.4-nanoserver`

```console
$ docker pull nats@sha256:803f7415850c2ef081a99e0008ae6fcbfda2294697bc7c72bd173ea2351fcfa8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `nats:2.15.4-nanoserver` - windows version 10.0.20348.6019; amd64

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

## `nats:2.15.4-nanoserver-ltsc2022`

```console
$ docker pull nats@sha256:803f7415850c2ef081a99e0008ae6fcbfda2294697bc7c72bd173ea2351fcfa8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `nats:2.15.4-nanoserver-ltsc2022` - windows version 10.0.20348.6019; amd64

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

## `nats:2.15.4-scratch`

```console
$ docker pull nats@sha256:accc0ea90adb9bdfda75d3ccd9b42f2f3780547a7a5bad7d2df805115f2a5409
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 12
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

### `nats:2.15.4-scratch` - linux; amd64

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

### `nats:2.15.4-scratch` - unknown; unknown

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

### `nats:2.15.4-scratch` - linux; arm variant v6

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

### `nats:2.15.4-scratch` - unknown; unknown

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

### `nats:2.15.4-scratch` - linux; arm variant v7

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

### `nats:2.15.4-scratch` - unknown; unknown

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

### `nats:2.15.4-scratch` - linux; arm64 variant v8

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

### `nats:2.15.4-scratch` - unknown; unknown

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

### `nats:2.15.4-scratch` - linux; ppc64le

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

### `nats:2.15.4-scratch` - unknown; unknown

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

### `nats:2.15.4-scratch` - linux; s390x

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

### `nats:2.15.4-scratch` - unknown; unknown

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

## `nats:2.15.4-windowsservercore`

```console
$ docker pull nats@sha256:7afc62671c91f3023b806a33a52051b8c96977ab0d6b3934d2c614962710e7bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `nats:2.15.4-windowsservercore` - windows version 10.0.20348.6019; amd64

```console
$ docker pull nats@sha256:478110eba99f2a1515c34f107b3ccceb948d588fd67d82f44f2ae094f217cd88
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2269858163 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5b549492b1f63c840d9dfabcec9e6186a4ceb0768f17334eea66a10e800da042`
-	Entrypoint: `["C:\\nats-server.exe"]`
-	Default Command: `["--config","nats-server.conf"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Tue, 15 Dec 2026 21:14:22 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop';]
# Tue, 15 Dec 2026 21:14:24 GMT
ENV NATS_DOCKERIZED=1
# Tue, 15 Dec 2026 21:14:25 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 21:14:26 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 21:14:27 GMT
ENV NATS_SERVER_DOWNLOAD=https://github.com/nats-io/nats-server/releases/download/v2.15.4/nats-server-v2.15.4-windows-amd64.zip
# Tue, 15 Dec 2026 21:14:28 GMT
ENV NATS_SERVER_SHASUM=77775b4a249eaceb3c582c3332cd8861ad0588fbdfaef07107cacb8ab601530e
# Tue, 15 Dec 2026 21:15:10 GMT
RUN Set-PSDebug -Trace 2
# Tue, 15 Dec 2026 21:15:29 GMT
RUN Write-Host ('downloading from {0} ...' -f $env:NATS_SERVER_DOWNLOAD); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:NATS_SERVER_DOWNLOAD -OutFile nats.zip; 		Write-Host ('verifying sha256 ({0}) ...' -f $env:NATS_SERVER_SHASUM); 	if ((Get-FileHash nats.zip -Algorithm sha256).Hash -ne $env:NATS_SERVER_SHASUM) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 	Write-Host 'extracting nats.zip'; 	Expand-Archive -Path 'nats.zip' -DestinationPath .; 		Write-Host 'copying binary'; 	Copy-Item nats-server-v*/nats-server.exe -Destination C:\\nats-server.exe; 		Write-Host 'cleaning up'; 	Remove-Item -Force nats.zip; 	Remove-Item -Recurse -Force nats-server-v*; 		Write-Host 'complete.';
# Tue, 15 Dec 2026 21:15:30 GMT
COPY file:955816fff9b6400a43d9954c1d8f3dc8ab654bfbdf5936157955e3e678752b7b in C:\nats-server.conf 
# Tue, 15 Dec 2026 21:15:31 GMT
EXPOSE 4222 6222 8222
# Tue, 15 Dec 2026 21:15:31 GMT
ENTRYPOINT ["C:\\nats-server.exe"]
# Tue, 15 Dec 2026 21:15:32 GMT
CMD ["--config" "nats-server.conf"]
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
	-	`sha256:2143a7ca7c5b100e5db8a34e22fd4866f12493dd9073a432adaf241162572dfb`  
		Last Modified: Tue, 15 Dec 2026 21:15:40 GMT  
		Size: 1.3 KB (1315 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1d10ce1bca8257a6960303e4319287f9668413a5cdce335b6b18fee51be0f988`  
		Last Modified: Tue, 15 Dec 2026 21:15:40 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b4ce7181532bff5a82da67da40cbf2dacb3711f90f216798a7801ece0a54599e`  
		Last Modified: Tue, 15 Dec 2026 21:15:40 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:14b02ce431b580bd74e18618e4580a560ffed2ce617b2c35cae62e9c4155201c`  
		Last Modified: Tue, 15 Dec 2026 21:15:38 GMT  
		Size: 1.3 KB (1337 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2df9e1d37ceb84928b05dd9f20ffe471583551399fcf8f1ef621a5bada6601db`  
		Last Modified: Tue, 15 Dec 2026 21:15:38 GMT  
		Size: 1.3 KB (1312 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5793fbd9e24804e90ff8a84d027d938d871750c183aeea7b5ec10c6299a803c8`  
		Last Modified: Tue, 15 Dec 2026 21:15:38 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b3ffea8ec270dfe5fa8188d3dad8fb6c39eee7e7fb7fc130bcdf30104bcf3984`  
		Last Modified: Tue, 15 Dec 2026 21:15:38 GMT  
		Size: 344.6 KB (344581 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b5164f1fc760a68d3af2bf5ac26642ec0357263ebb45920821fa55a1406a4098`  
		Last Modified: Tue, 15 Dec 2026 21:15:41 GMT  
		Size: 8.1 MB (8137077 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1a205f486aae953c175f2925896f947bcc84e410c3dfa99c0819f62a8a58cd3e`  
		Last Modified: Tue, 15 Dec 2026 21:15:36 GMT  
		Size: 1.9 KB (1889 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3d862124e23410b6fdc40576b47a7ef1cfb66e805483eade53125e03409aebc4`  
		Last Modified: Tue, 15 Dec 2026 21:15:36 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ee24ae0dea031899830d35b38b5788a4e5e1dabdb39a5906fdd1821b5e7b2af1`  
		Last Modified: Tue, 15 Dec 2026 21:15:36 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:66f56da358441ddac2dfb41ad60e7ffc56fb889cab00e1cd9b4c64e8464afa20`  
		Last Modified: Tue, 15 Dec 2026 21:15:36 GMT  
		Size: 1.3 KB (1296 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

## `nats:2.15.4-windowsservercore-ltsc2022`

```console
$ docker pull nats@sha256:7afc62671c91f3023b806a33a52051b8c96977ab0d6b3934d2c614962710e7bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `nats:2.15.4-windowsservercore-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull nats@sha256:478110eba99f2a1515c34f107b3ccceb948d588fd67d82f44f2ae094f217cd88
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2269858163 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5b549492b1f63c840d9dfabcec9e6186a4ceb0768f17334eea66a10e800da042`
-	Entrypoint: `["C:\\nats-server.exe"]`
-	Default Command: `["--config","nats-server.conf"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Tue, 15 Dec 2026 21:14:22 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop';]
# Tue, 15 Dec 2026 21:14:24 GMT
ENV NATS_DOCKERIZED=1
# Tue, 15 Dec 2026 21:14:25 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 21:14:26 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 21:14:27 GMT
ENV NATS_SERVER_DOWNLOAD=https://github.com/nats-io/nats-server/releases/download/v2.15.4/nats-server-v2.15.4-windows-amd64.zip
# Tue, 15 Dec 2026 21:14:28 GMT
ENV NATS_SERVER_SHASUM=77775b4a249eaceb3c582c3332cd8861ad0588fbdfaef07107cacb8ab601530e
# Tue, 15 Dec 2026 21:15:10 GMT
RUN Set-PSDebug -Trace 2
# Tue, 15 Dec 2026 21:15:29 GMT
RUN Write-Host ('downloading from {0} ...' -f $env:NATS_SERVER_DOWNLOAD); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:NATS_SERVER_DOWNLOAD -OutFile nats.zip; 		Write-Host ('verifying sha256 ({0}) ...' -f $env:NATS_SERVER_SHASUM); 	if ((Get-FileHash nats.zip -Algorithm sha256).Hash -ne $env:NATS_SERVER_SHASUM) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 	Write-Host 'extracting nats.zip'; 	Expand-Archive -Path 'nats.zip' -DestinationPath .; 		Write-Host 'copying binary'; 	Copy-Item nats-server-v*/nats-server.exe -Destination C:\\nats-server.exe; 		Write-Host 'cleaning up'; 	Remove-Item -Force nats.zip; 	Remove-Item -Recurse -Force nats-server-v*; 		Write-Host 'complete.';
# Tue, 15 Dec 2026 21:15:30 GMT
COPY file:955816fff9b6400a43d9954c1d8f3dc8ab654bfbdf5936157955e3e678752b7b in C:\nats-server.conf 
# Tue, 15 Dec 2026 21:15:31 GMT
EXPOSE 4222 6222 8222
# Tue, 15 Dec 2026 21:15:31 GMT
ENTRYPOINT ["C:\\nats-server.exe"]
# Tue, 15 Dec 2026 21:15:32 GMT
CMD ["--config" "nats-server.conf"]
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
	-	`sha256:2143a7ca7c5b100e5db8a34e22fd4866f12493dd9073a432adaf241162572dfb`  
		Last Modified: Tue, 15 Dec 2026 21:15:40 GMT  
		Size: 1.3 KB (1315 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1d10ce1bca8257a6960303e4319287f9668413a5cdce335b6b18fee51be0f988`  
		Last Modified: Tue, 15 Dec 2026 21:15:40 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b4ce7181532bff5a82da67da40cbf2dacb3711f90f216798a7801ece0a54599e`  
		Last Modified: Tue, 15 Dec 2026 21:15:40 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:14b02ce431b580bd74e18618e4580a560ffed2ce617b2c35cae62e9c4155201c`  
		Last Modified: Tue, 15 Dec 2026 21:15:38 GMT  
		Size: 1.3 KB (1337 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2df9e1d37ceb84928b05dd9f20ffe471583551399fcf8f1ef621a5bada6601db`  
		Last Modified: Tue, 15 Dec 2026 21:15:38 GMT  
		Size: 1.3 KB (1312 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5793fbd9e24804e90ff8a84d027d938d871750c183aeea7b5ec10c6299a803c8`  
		Last Modified: Tue, 15 Dec 2026 21:15:38 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b3ffea8ec270dfe5fa8188d3dad8fb6c39eee7e7fb7fc130bcdf30104bcf3984`  
		Last Modified: Tue, 15 Dec 2026 21:15:38 GMT  
		Size: 344.6 KB (344581 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b5164f1fc760a68d3af2bf5ac26642ec0357263ebb45920821fa55a1406a4098`  
		Last Modified: Tue, 15 Dec 2026 21:15:41 GMT  
		Size: 8.1 MB (8137077 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1a205f486aae953c175f2925896f947bcc84e410c3dfa99c0819f62a8a58cd3e`  
		Last Modified: Tue, 15 Dec 2026 21:15:36 GMT  
		Size: 1.9 KB (1889 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3d862124e23410b6fdc40576b47a7ef1cfb66e805483eade53125e03409aebc4`  
		Last Modified: Tue, 15 Dec 2026 21:15:36 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ee24ae0dea031899830d35b38b5788a4e5e1dabdb39a5906fdd1821b5e7b2af1`  
		Last Modified: Tue, 15 Dec 2026 21:15:36 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:66f56da358441ddac2dfb41ad60e7ffc56fb889cab00e1cd9b4c64e8464afa20`  
		Last Modified: Tue, 15 Dec 2026 21:15:36 GMT  
		Size: 1.3 KB (1296 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

## `nats:alpine`

```console
$ docker pull nats@sha256:0050e7ff21d17eb1930e244db2c8aa5e1e420920926ee66afbcd8b267add1243
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 12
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

### `nats:alpine` - linux; amd64

```console
$ docker pull nats@sha256:332a0a5c14e866c1797474b6d8ca611ea06f92e02604bb981c4ee5f6e346af58
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.9 MB (11875383 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1868826a595ed86267ef92902c2bd2a07e7a24126d780a896c3616fce1a9f4c6`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:33:30 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:33:30 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:33:30 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:33:30 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:33:30 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:33:30 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:33:30 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:33:30 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b4c1030679b35a744306eb67df93c67e91cc1a2acbe54b3e4593caa9c254134`  
		Last Modified: Tue, 15 Dec 2026 20:33:35 GMT  
		Size: 8.0 MB (8004331 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc63e31d0938b3b05336236a1fefce76d2eced2e3ca2c18eae14764a1995ce26`  
		Last Modified: Tue, 15 Dec 2026 20:33:35 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:886bb7f14f326a5d547363443df40bfb3cc1ebe41e93070fe8a92a3db6cac5a6`  
		Last Modified: Tue, 15 Dec 2026 20:33:35 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:alpine` - unknown; unknown

```console
$ docker pull nats@sha256:a4ae96bd764b62760201ca553c60ae86a38cd96f02c6fa57e472065154283b25
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.4 KB (15404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a76199f57bf6e6211a237bf9f33a602fc6edffd53d85084ee28cc9ee229dea13`

```dockerfile
```

-	Layers:
	-	`sha256:ea16aa93ff5049183725ff08aa8bbec1eb60b70812a0fa8944600e1e45c94c58`  
		Last Modified: Tue, 15 Dec 2026 20:33:35 GMT  
		Size: 15.4 KB (15404 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:alpine` - linux; arm variant v6

```console
$ docker pull nats@sha256:46645f016a9f063e1318c9e451bebace79ab93993b67d1bd7660f356a098c96c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.3 MB (11321705 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f360b78b223928d712c179a676119505b2182492da153dee496804146447d94d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:26:10 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:26:10 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:26:10 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:26:10 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:26:10 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:26:10 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:26:10 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:26:10 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff890f05fd864e6ac0fc0ce12964f41b6ea0a32d7f2fa25256de607bc5d9b3dd`  
		Last Modified: Tue, 15 Dec 2026 20:26:15 GMT  
		Size: 7.7 MB (7742533 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f479ba60e5f0b9301d9fdc27560d71d57b80c8f497096ba7d016b0076b8aa8ea`  
		Last Modified: Tue, 15 Dec 2026 20:26:15 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f9977b7624c5c3550a289dc5da1472dbf561d01f30b8616d3765a57fb1dcf57`  
		Last Modified: Tue, 15 Dec 2026 20:26:15 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:alpine` - unknown; unknown

```console
$ docker pull nats@sha256:e5cfa02f75993a903cc6a779d45db9365dbc40467b1298c10c8134bd70ec9a97
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15515 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9d07d4f614205cc66bdec741088092c1afb5dd39c050a5dafad4c417b292b1f2`

```dockerfile
```

-	Layers:
	-	`sha256:d678aaf0bdf7a1fea0371c192a6e97ad4a2d18337da3e207fa5333153b05c1f4`  
		Last Modified: Tue, 15 Dec 2026 20:26:15 GMT  
		Size: 15.5 KB (15515 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:alpine` - linux; arm variant v7

```console
$ docker pull nats@sha256:ae4d4291849ece291f3d8a3a84dd84acb88b3e849b4c6290cb10bb2096ba7014
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.0 MB (11020587 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2db7f0ed4779674b6ef399e6f2017010f68986a50d8e28186eb4e983f219e29c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:25:27 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:25:27 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:25:27 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:25:27 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:25:27 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:25:27 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:25:27 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:25:27 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bac65bc4241d3923db3f66875ab11443bd160bb6bd5933daebe0aa0f1eaad9f`  
		Last Modified: Tue, 15 Dec 2026 20:25:32 GMT  
		Size: 7.7 MB (7734102 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:595d7669fd109235e6e405f681dcd67b353385ea40a256fb2fb9e2071786bbd8`  
		Last Modified: Tue, 15 Dec 2026 20:25:31 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61c6d32baea6d61f61cc7e87cedbc78e8fda25a79557c6d3cc61c2d1a1d70174`  
		Last Modified: Tue, 15 Dec 2026 20:25:31 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:alpine` - unknown; unknown

```console
$ docker pull nats@sha256:51e6386f30cb4f9cce1cad8ebf3aa7d8cdb4d9765eec49402f63927df43eba84
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15515 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:88feedf762f5ef4c7fb76f7cfddf0b2ebe4c9cebab9dea6a3870a870d257a549`

```dockerfile
```

-	Layers:
	-	`sha256:0ae1892bb9ef321ff39c9ac469efb6a62856c2bade121e599e1976651d2920c4`  
		Last Modified: Tue, 15 Dec 2026 20:25:31 GMT  
		Size: 15.5 KB (15515 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:alpine` - linux; arm64 variant v8

```console
$ docker pull nats@sha256:ce9c1f497da3d6c239f06c2c38879c678fe9b8c6ba65354094ca245f914e0dfd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.5 MB (11495913 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:88c4774116dbddc878b3c2bbc04a7db82d1c4fe46044c01a8cae340a327cad1d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:34:26 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:34:26 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:34:26 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:34:26 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:34:26 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:34:26 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:34:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:34:26 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51424311f061d3bc5ccf00dc2ed801b2ba3e9da6d2491f608919ab70a1bd7c01`  
		Last Modified: Tue, 15 Dec 2026 20:34:31 GMT  
		Size: 7.3 MB (7289626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7fa6a8285f552213abbd9c0bd4fa4bd4f82765af1e902f52e2c7bac1ab4a0caa`  
		Last Modified: Tue, 15 Dec 2026 20:34:30 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6c3e988ae0a07fa97425e161497eb676e353ca1ff2a84644b964531690b7fde`  
		Last Modified: Tue, 15 Dec 2026 20:34:31 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:alpine` - unknown; unknown

```console
$ docker pull nats@sha256:341abfe7a6fc1831bc71931ca161a80838d85f0db68ec3c74057d884251900d5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.6 KB (15556 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:45fd9be1036e2c7afc3ec7b98aa04c74f05c21ab71ec8f6b98c9282f8ff948b1`

```dockerfile
```

-	Layers:
	-	`sha256:41aced6500877d232fb27b1ba95b3aa99701db0a80df0180c30d90f23bf73543`  
		Last Modified: Tue, 15 Dec 2026 20:34:31 GMT  
		Size: 15.6 KB (15556 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:alpine` - linux; ppc64le

```console
$ docker pull nats@sha256:900a9feaddea26e5e863d3c53cdfaebf7d93ba79b06e5b7941e1c1155ca7807f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.2 MB (11201836 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b015b78059ba5a0b62044f57ebbc18572f2db0e5f4fca28418d4976e0429d360`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:46:28 GMT
ADD alpine-minirootfs-3.25.0-ppc64le.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:46:28 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:24:10 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:24:10 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:24:10 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:24:11 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:24:12 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:24:12 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:24:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:24:12 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:27566861a3922d00c54c643ab0ecde690b5e51cfc5481300eed1d56fdbc4a6d9`  
		Last Modified: Fri, 04 Dec 2026 01:46:40 GMT  
		Size: 3.8 MB (3837217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98e47a75351accb21626a391a06e9497621d6a38216d6ec9473307e5e3c354ed`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 7.4 MB (7363650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6103c87f16e6ec73c5bf798047f8106b3f7fc5bbe2d5d15949271724d329822`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cc1a03de35ed5a5e40854dcfeb2e86c651dd9c123d7e97e86e69df058e7e978`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:alpine` - unknown; unknown

```console
$ docker pull nats@sha256:0f5e7cf7c88d6f435d8a3ffc07e7bd999060d8a3001057aff83193d3f986353e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c2d7c9b6c9e9c3cf9ad392359dfee88f2a9e21756e5cc53e4721028830334103`

```dockerfile
```

-	Layers:
	-	`sha256:abba02da3f1fede2d2549f4ba380ec991cdd404fd5ff190ad24d3a132cb14b90`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 15.5 KB (15472 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:alpine` - linux; s390x

```console
$ docker pull nats@sha256:f0552a78665b937a703611ee91f800c02a2e0e66086f1541c0c78b03a1fdb90a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.5 MB (11526336 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cbd3f7da2b362e0d0f448c53c3b63a8d4ec77e6cc2e9191831832323aa43c140`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 02:02:01 GMT
ADD alpine-minirootfs-3.25.0-s390x.tar.gz / # buildkit
# Fri, 04 Dec 2026 02:02:01 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 22:22:21 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 22:22:21 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 22:22:21 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 22:22:23 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 22:22:26 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 22:22:26 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 22:22:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 22:22:26 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:678dd8ae712dc370f8fc08deb563042dd55cacf36703086c9c76cd928e23b4f2`  
		Last Modified: Fri, 04 Dec 2026 02:02:55 GMT  
		Size: 3.7 MB (3729409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afc0654cb8d242c09144f48bfa0a1059792b4c63e81df9e59f832f9ac76693d5`  
		Last Modified: Tue, 15 Dec 2026 22:22:56 GMT  
		Size: 7.8 MB (7795956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a001d46249f3a9bcd079054b0e3a1fc4612f5bad788a47b210b5b10141b65e7f`  
		Last Modified: Tue, 15 Dec 2026 22:22:55 GMT  
		Size: 561.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91ff8d6d7651068edb1793d328d5ceef6e2e1f7b3adb68ff3df3dc0aaf80bd63`  
		Last Modified: Tue, 15 Dec 2026 22:22:55 GMT  
		Size: 410.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:alpine` - unknown; unknown

```console
$ docker pull nats@sha256:0fb25789ed07ea9d795527d97d04d260a5e0d0a2b9c3b30bfd26972415cec41e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.4 KB (15404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0759e73d47082de7dddd5acc0281dc155c9960e6bd3c978127e8a02acc4f325b`

```dockerfile
```

-	Layers:
	-	`sha256:d667622251112e3aefb1f18e6a4742e044c62e576e8e3142df06490be6c33cf2`  
		Last Modified: Tue, 15 Dec 2026 22:22:55 GMT  
		Size: 15.4 KB (15404 bytes)  
		MIME: application/vnd.in-toto+json

## `nats:alpine3.25`

```console
$ docker pull nats@sha256:0050e7ff21d17eb1930e244db2c8aa5e1e420920926ee66afbcd8b267add1243
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 12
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

### `nats:alpine3.25` - linux; amd64

```console
$ docker pull nats@sha256:332a0a5c14e866c1797474b6d8ca611ea06f92e02604bb981c4ee5f6e346af58
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.9 MB (11875383 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1868826a595ed86267ef92902c2bd2a07e7a24126d780a896c3616fce1a9f4c6`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:33:30 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:33:30 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:33:30 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:33:30 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:33:30 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:33:30 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:33:30 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:33:30 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b4c1030679b35a744306eb67df93c67e91cc1a2acbe54b3e4593caa9c254134`  
		Last Modified: Tue, 15 Dec 2026 20:33:35 GMT  
		Size: 8.0 MB (8004331 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc63e31d0938b3b05336236a1fefce76d2eced2e3ca2c18eae14764a1995ce26`  
		Last Modified: Tue, 15 Dec 2026 20:33:35 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:886bb7f14f326a5d547363443df40bfb3cc1ebe41e93070fe8a92a3db6cac5a6`  
		Last Modified: Tue, 15 Dec 2026 20:33:35 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:a4ae96bd764b62760201ca553c60ae86a38cd96f02c6fa57e472065154283b25
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.4 KB (15404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a76199f57bf6e6211a237bf9f33a602fc6edffd53d85084ee28cc9ee229dea13`

```dockerfile
```

-	Layers:
	-	`sha256:ea16aa93ff5049183725ff08aa8bbec1eb60b70812a0fa8944600e1e45c94c58`  
		Last Modified: Tue, 15 Dec 2026 20:33:35 GMT  
		Size: 15.4 KB (15404 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:alpine3.25` - linux; arm variant v6

```console
$ docker pull nats@sha256:46645f016a9f063e1318c9e451bebace79ab93993b67d1bd7660f356a098c96c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.3 MB (11321705 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f360b78b223928d712c179a676119505b2182492da153dee496804146447d94d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:26:10 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:26:10 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:26:10 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:26:10 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:26:10 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:26:10 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:26:10 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:26:10 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff890f05fd864e6ac0fc0ce12964f41b6ea0a32d7f2fa25256de607bc5d9b3dd`  
		Last Modified: Tue, 15 Dec 2026 20:26:15 GMT  
		Size: 7.7 MB (7742533 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f479ba60e5f0b9301d9fdc27560d71d57b80c8f497096ba7d016b0076b8aa8ea`  
		Last Modified: Tue, 15 Dec 2026 20:26:15 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f9977b7624c5c3550a289dc5da1472dbf561d01f30b8616d3765a57fb1dcf57`  
		Last Modified: Tue, 15 Dec 2026 20:26:15 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:e5cfa02f75993a903cc6a779d45db9365dbc40467b1298c10c8134bd70ec9a97
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15515 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9d07d4f614205cc66bdec741088092c1afb5dd39c050a5dafad4c417b292b1f2`

```dockerfile
```

-	Layers:
	-	`sha256:d678aaf0bdf7a1fea0371c192a6e97ad4a2d18337da3e207fa5333153b05c1f4`  
		Last Modified: Tue, 15 Dec 2026 20:26:15 GMT  
		Size: 15.5 KB (15515 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:alpine3.25` - linux; arm variant v7

```console
$ docker pull nats@sha256:ae4d4291849ece291f3d8a3a84dd84acb88b3e849b4c6290cb10bb2096ba7014
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.0 MB (11020587 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2db7f0ed4779674b6ef399e6f2017010f68986a50d8e28186eb4e983f219e29c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:25:27 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:25:27 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:25:27 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:25:27 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:25:27 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:25:27 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:25:27 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:25:27 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bac65bc4241d3923db3f66875ab11443bd160bb6bd5933daebe0aa0f1eaad9f`  
		Last Modified: Tue, 15 Dec 2026 20:25:32 GMT  
		Size: 7.7 MB (7734102 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:595d7669fd109235e6e405f681dcd67b353385ea40a256fb2fb9e2071786bbd8`  
		Last Modified: Tue, 15 Dec 2026 20:25:31 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61c6d32baea6d61f61cc7e87cedbc78e8fda25a79557c6d3cc61c2d1a1d70174`  
		Last Modified: Tue, 15 Dec 2026 20:25:31 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:51e6386f30cb4f9cce1cad8ebf3aa7d8cdb4d9765eec49402f63927df43eba84
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15515 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:88feedf762f5ef4c7fb76f7cfddf0b2ebe4c9cebab9dea6a3870a870d257a549`

```dockerfile
```

-	Layers:
	-	`sha256:0ae1892bb9ef321ff39c9ac469efb6a62856c2bade121e599e1976651d2920c4`  
		Last Modified: Tue, 15 Dec 2026 20:25:31 GMT  
		Size: 15.5 KB (15515 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:alpine3.25` - linux; arm64 variant v8

```console
$ docker pull nats@sha256:ce9c1f497da3d6c239f06c2c38879c678fe9b8c6ba65354094ca245f914e0dfd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.5 MB (11495913 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:88c4774116dbddc878b3c2bbc04a7db82d1c4fe46044c01a8cae340a327cad1d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:34:26 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:34:26 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:34:26 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:34:26 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:34:26 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:34:26 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:34:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:34:26 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51424311f061d3bc5ccf00dc2ed801b2ba3e9da6d2491f608919ab70a1bd7c01`  
		Last Modified: Tue, 15 Dec 2026 20:34:31 GMT  
		Size: 7.3 MB (7289626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7fa6a8285f552213abbd9c0bd4fa4bd4f82765af1e902f52e2c7bac1ab4a0caa`  
		Last Modified: Tue, 15 Dec 2026 20:34:30 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6c3e988ae0a07fa97425e161497eb676e353ca1ff2a84644b964531690b7fde`  
		Last Modified: Tue, 15 Dec 2026 20:34:31 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:341abfe7a6fc1831bc71931ca161a80838d85f0db68ec3c74057d884251900d5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.6 KB (15556 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:45fd9be1036e2c7afc3ec7b98aa04c74f05c21ab71ec8f6b98c9282f8ff948b1`

```dockerfile
```

-	Layers:
	-	`sha256:41aced6500877d232fb27b1ba95b3aa99701db0a80df0180c30d90f23bf73543`  
		Last Modified: Tue, 15 Dec 2026 20:34:31 GMT  
		Size: 15.6 KB (15556 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:alpine3.25` - linux; ppc64le

```console
$ docker pull nats@sha256:900a9feaddea26e5e863d3c53cdfaebf7d93ba79b06e5b7941e1c1155ca7807f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.2 MB (11201836 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b015b78059ba5a0b62044f57ebbc18572f2db0e5f4fca28418d4976e0429d360`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:46:28 GMT
ADD alpine-minirootfs-3.25.0-ppc64le.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:46:28 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:24:10 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:24:10 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:24:10 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:24:11 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:24:12 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:24:12 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:24:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:24:12 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:27566861a3922d00c54c643ab0ecde690b5e51cfc5481300eed1d56fdbc4a6d9`  
		Last Modified: Fri, 04 Dec 2026 01:46:40 GMT  
		Size: 3.8 MB (3837217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98e47a75351accb21626a391a06e9497621d6a38216d6ec9473307e5e3c354ed`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 7.4 MB (7363650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6103c87f16e6ec73c5bf798047f8106b3f7fc5bbe2d5d15949271724d329822`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cc1a03de35ed5a5e40854dcfeb2e86c651dd9c123d7e97e86e69df058e7e978`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:0f5e7cf7c88d6f435d8a3ffc07e7bd999060d8a3001057aff83193d3f986353e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c2d7c9b6c9e9c3cf9ad392359dfee88f2a9e21756e5cc53e4721028830334103`

```dockerfile
```

-	Layers:
	-	`sha256:abba02da3f1fede2d2549f4ba380ec991cdd404fd5ff190ad24d3a132cb14b90`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 15.5 KB (15472 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:alpine3.25` - linux; s390x

```console
$ docker pull nats@sha256:f0552a78665b937a703611ee91f800c02a2e0e66086f1541c0c78b03a1fdb90a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.5 MB (11526336 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cbd3f7da2b362e0d0f448c53c3b63a8d4ec77e6cc2e9191831832323aa43c140`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 02:02:01 GMT
ADD alpine-minirootfs-3.25.0-s390x.tar.gz / # buildkit
# Fri, 04 Dec 2026 02:02:01 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 22:22:21 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 22:22:21 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 22:22:21 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 22:22:23 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 22:22:26 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 22:22:26 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 22:22:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 22:22:26 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:678dd8ae712dc370f8fc08deb563042dd55cacf36703086c9c76cd928e23b4f2`  
		Last Modified: Fri, 04 Dec 2026 02:02:55 GMT  
		Size: 3.7 MB (3729409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afc0654cb8d242c09144f48bfa0a1059792b4c63e81df9e59f832f9ac76693d5`  
		Last Modified: Tue, 15 Dec 2026 22:22:56 GMT  
		Size: 7.8 MB (7795956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a001d46249f3a9bcd079054b0e3a1fc4612f5bad788a47b210b5b10141b65e7f`  
		Last Modified: Tue, 15 Dec 2026 22:22:55 GMT  
		Size: 561.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91ff8d6d7651068edb1793d328d5ceef6e2e1f7b3adb68ff3df3dc0aaf80bd63`  
		Last Modified: Tue, 15 Dec 2026 22:22:55 GMT  
		Size: 410.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:0fb25789ed07ea9d795527d97d04d260a5e0d0a2b9c3b30bfd26972415cec41e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.4 KB (15404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0759e73d47082de7dddd5acc0281dc155c9960e6bd3c978127e8a02acc4f325b`

```dockerfile
```

-	Layers:
	-	`sha256:d667622251112e3aefb1f18e6a4742e044c62e576e8e3142df06490be6c33cf2`  
		Last Modified: Tue, 15 Dec 2026 22:22:55 GMT  
		Size: 15.4 KB (15404 bytes)  
		MIME: application/vnd.in-toto+json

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

## `nats:linux`

```console
$ docker pull nats@sha256:accc0ea90adb9bdfda75d3ccd9b42f2f3780547a7a5bad7d2df805115f2a5409
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 12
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

### `nats:linux` - linux; amd64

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

### `nats:linux` - unknown; unknown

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

### `nats:linux` - linux; arm variant v6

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

### `nats:linux` - unknown; unknown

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

### `nats:linux` - linux; arm variant v7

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

### `nats:linux` - unknown; unknown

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

### `nats:linux` - linux; arm64 variant v8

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

### `nats:linux` - unknown; unknown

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

### `nats:linux` - linux; ppc64le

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

### `nats:linux` - unknown; unknown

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

### `nats:linux` - linux; s390x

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

### `nats:linux` - unknown; unknown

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

## `nats:nanoserver`

```console
$ docker pull nats@sha256:803f7415850c2ef081a99e0008ae6fcbfda2294697bc7c72bd173ea2351fcfa8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `nats:nanoserver` - windows version 10.0.20348.6019; amd64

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

## `nats:nanoserver-ltsc2022`

```console
$ docker pull nats@sha256:803f7415850c2ef081a99e0008ae6fcbfda2294697bc7c72bd173ea2351fcfa8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `nats:nanoserver-ltsc2022` - windows version 10.0.20348.6019; amd64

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

## `nats:scratch`

```console
$ docker pull nats@sha256:accc0ea90adb9bdfda75d3ccd9b42f2f3780547a7a5bad7d2df805115f2a5409
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 12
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

### `nats:scratch` - linux; amd64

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

### `nats:scratch` - unknown; unknown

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

### `nats:scratch` - linux; arm variant v6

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

### `nats:scratch` - unknown; unknown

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

### `nats:scratch` - linux; arm variant v7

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

### `nats:scratch` - unknown; unknown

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

### `nats:scratch` - linux; arm64 variant v8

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

### `nats:scratch` - unknown; unknown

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

### `nats:scratch` - linux; ppc64le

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

### `nats:scratch` - unknown; unknown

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

### `nats:scratch` - linux; s390x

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

### `nats:scratch` - unknown; unknown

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

## `nats:windowsservercore`

```console
$ docker pull nats@sha256:7afc62671c91f3023b806a33a52051b8c96977ab0d6b3934d2c614962710e7bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `nats:windowsservercore` - windows version 10.0.20348.6019; amd64

```console
$ docker pull nats@sha256:478110eba99f2a1515c34f107b3ccceb948d588fd67d82f44f2ae094f217cd88
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2269858163 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5b549492b1f63c840d9dfabcec9e6186a4ceb0768f17334eea66a10e800da042`
-	Entrypoint: `["C:\\nats-server.exe"]`
-	Default Command: `["--config","nats-server.conf"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Tue, 15 Dec 2026 21:14:22 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop';]
# Tue, 15 Dec 2026 21:14:24 GMT
ENV NATS_DOCKERIZED=1
# Tue, 15 Dec 2026 21:14:25 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 21:14:26 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 21:14:27 GMT
ENV NATS_SERVER_DOWNLOAD=https://github.com/nats-io/nats-server/releases/download/v2.15.4/nats-server-v2.15.4-windows-amd64.zip
# Tue, 15 Dec 2026 21:14:28 GMT
ENV NATS_SERVER_SHASUM=77775b4a249eaceb3c582c3332cd8861ad0588fbdfaef07107cacb8ab601530e
# Tue, 15 Dec 2026 21:15:10 GMT
RUN Set-PSDebug -Trace 2
# Tue, 15 Dec 2026 21:15:29 GMT
RUN Write-Host ('downloading from {0} ...' -f $env:NATS_SERVER_DOWNLOAD); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:NATS_SERVER_DOWNLOAD -OutFile nats.zip; 		Write-Host ('verifying sha256 ({0}) ...' -f $env:NATS_SERVER_SHASUM); 	if ((Get-FileHash nats.zip -Algorithm sha256).Hash -ne $env:NATS_SERVER_SHASUM) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 	Write-Host 'extracting nats.zip'; 	Expand-Archive -Path 'nats.zip' -DestinationPath .; 		Write-Host 'copying binary'; 	Copy-Item nats-server-v*/nats-server.exe -Destination C:\\nats-server.exe; 		Write-Host 'cleaning up'; 	Remove-Item -Force nats.zip; 	Remove-Item -Recurse -Force nats-server-v*; 		Write-Host 'complete.';
# Tue, 15 Dec 2026 21:15:30 GMT
COPY file:955816fff9b6400a43d9954c1d8f3dc8ab654bfbdf5936157955e3e678752b7b in C:\nats-server.conf 
# Tue, 15 Dec 2026 21:15:31 GMT
EXPOSE 4222 6222 8222
# Tue, 15 Dec 2026 21:15:31 GMT
ENTRYPOINT ["C:\\nats-server.exe"]
# Tue, 15 Dec 2026 21:15:32 GMT
CMD ["--config" "nats-server.conf"]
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
	-	`sha256:2143a7ca7c5b100e5db8a34e22fd4866f12493dd9073a432adaf241162572dfb`  
		Last Modified: Tue, 15 Dec 2026 21:15:40 GMT  
		Size: 1.3 KB (1315 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1d10ce1bca8257a6960303e4319287f9668413a5cdce335b6b18fee51be0f988`  
		Last Modified: Tue, 15 Dec 2026 21:15:40 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b4ce7181532bff5a82da67da40cbf2dacb3711f90f216798a7801ece0a54599e`  
		Last Modified: Tue, 15 Dec 2026 21:15:40 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:14b02ce431b580bd74e18618e4580a560ffed2ce617b2c35cae62e9c4155201c`  
		Last Modified: Tue, 15 Dec 2026 21:15:38 GMT  
		Size: 1.3 KB (1337 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2df9e1d37ceb84928b05dd9f20ffe471583551399fcf8f1ef621a5bada6601db`  
		Last Modified: Tue, 15 Dec 2026 21:15:38 GMT  
		Size: 1.3 KB (1312 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5793fbd9e24804e90ff8a84d027d938d871750c183aeea7b5ec10c6299a803c8`  
		Last Modified: Tue, 15 Dec 2026 21:15:38 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b3ffea8ec270dfe5fa8188d3dad8fb6c39eee7e7fb7fc130bcdf30104bcf3984`  
		Last Modified: Tue, 15 Dec 2026 21:15:38 GMT  
		Size: 344.6 KB (344581 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b5164f1fc760a68d3af2bf5ac26642ec0357263ebb45920821fa55a1406a4098`  
		Last Modified: Tue, 15 Dec 2026 21:15:41 GMT  
		Size: 8.1 MB (8137077 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1a205f486aae953c175f2925896f947bcc84e410c3dfa99c0819f62a8a58cd3e`  
		Last Modified: Tue, 15 Dec 2026 21:15:36 GMT  
		Size: 1.9 KB (1889 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3d862124e23410b6fdc40576b47a7ef1cfb66e805483eade53125e03409aebc4`  
		Last Modified: Tue, 15 Dec 2026 21:15:36 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ee24ae0dea031899830d35b38b5788a4e5e1dabdb39a5906fdd1821b5e7b2af1`  
		Last Modified: Tue, 15 Dec 2026 21:15:36 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:66f56da358441ddac2dfb41ad60e7ffc56fb889cab00e1cd9b4c64e8464afa20`  
		Last Modified: Tue, 15 Dec 2026 21:15:36 GMT  
		Size: 1.3 KB (1296 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

## `nats:windowsservercore-ltsc2022`

```console
$ docker pull nats@sha256:7afc62671c91f3023b806a33a52051b8c96977ab0d6b3934d2c614962710e7bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `nats:windowsservercore-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull nats@sha256:478110eba99f2a1515c34f107b3ccceb948d588fd67d82f44f2ae094f217cd88
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2269858163 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5b549492b1f63c840d9dfabcec9e6186a4ceb0768f17334eea66a10e800da042`
-	Entrypoint: `["C:\\nats-server.exe"]`
-	Default Command: `["--config","nats-server.conf"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Tue, 15 Dec 2026 21:14:22 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop';]
# Tue, 15 Dec 2026 21:14:24 GMT
ENV NATS_DOCKERIZED=1
# Tue, 15 Dec 2026 21:14:25 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 21:14:26 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 21:14:27 GMT
ENV NATS_SERVER_DOWNLOAD=https://github.com/nats-io/nats-server/releases/download/v2.15.4/nats-server-v2.15.4-windows-amd64.zip
# Tue, 15 Dec 2026 21:14:28 GMT
ENV NATS_SERVER_SHASUM=77775b4a249eaceb3c582c3332cd8861ad0588fbdfaef07107cacb8ab601530e
# Tue, 15 Dec 2026 21:15:10 GMT
RUN Set-PSDebug -Trace 2
# Tue, 15 Dec 2026 21:15:29 GMT
RUN Write-Host ('downloading from {0} ...' -f $env:NATS_SERVER_DOWNLOAD); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:NATS_SERVER_DOWNLOAD -OutFile nats.zip; 		Write-Host ('verifying sha256 ({0}) ...' -f $env:NATS_SERVER_SHASUM); 	if ((Get-FileHash nats.zip -Algorithm sha256).Hash -ne $env:NATS_SERVER_SHASUM) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 	Write-Host 'extracting nats.zip'; 	Expand-Archive -Path 'nats.zip' -DestinationPath .; 		Write-Host 'copying binary'; 	Copy-Item nats-server-v*/nats-server.exe -Destination C:\\nats-server.exe; 		Write-Host 'cleaning up'; 	Remove-Item -Force nats.zip; 	Remove-Item -Recurse -Force nats-server-v*; 		Write-Host 'complete.';
# Tue, 15 Dec 2026 21:15:30 GMT
COPY file:955816fff9b6400a43d9954c1d8f3dc8ab654bfbdf5936157955e3e678752b7b in C:\nats-server.conf 
# Tue, 15 Dec 2026 21:15:31 GMT
EXPOSE 4222 6222 8222
# Tue, 15 Dec 2026 21:15:31 GMT
ENTRYPOINT ["C:\\nats-server.exe"]
# Tue, 15 Dec 2026 21:15:32 GMT
CMD ["--config" "nats-server.conf"]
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
	-	`sha256:2143a7ca7c5b100e5db8a34e22fd4866f12493dd9073a432adaf241162572dfb`  
		Last Modified: Tue, 15 Dec 2026 21:15:40 GMT  
		Size: 1.3 KB (1315 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1d10ce1bca8257a6960303e4319287f9668413a5cdce335b6b18fee51be0f988`  
		Last Modified: Tue, 15 Dec 2026 21:15:40 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b4ce7181532bff5a82da67da40cbf2dacb3711f90f216798a7801ece0a54599e`  
		Last Modified: Tue, 15 Dec 2026 21:15:40 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:14b02ce431b580bd74e18618e4580a560ffed2ce617b2c35cae62e9c4155201c`  
		Last Modified: Tue, 15 Dec 2026 21:15:38 GMT  
		Size: 1.3 KB (1337 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2df9e1d37ceb84928b05dd9f20ffe471583551399fcf8f1ef621a5bada6601db`  
		Last Modified: Tue, 15 Dec 2026 21:15:38 GMT  
		Size: 1.3 KB (1312 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5793fbd9e24804e90ff8a84d027d938d871750c183aeea7b5ec10c6299a803c8`  
		Last Modified: Tue, 15 Dec 2026 21:15:38 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b3ffea8ec270dfe5fa8188d3dad8fb6c39eee7e7fb7fc130bcdf30104bcf3984`  
		Last Modified: Tue, 15 Dec 2026 21:15:38 GMT  
		Size: 344.6 KB (344581 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b5164f1fc760a68d3af2bf5ac26642ec0357263ebb45920821fa55a1406a4098`  
		Last Modified: Tue, 15 Dec 2026 21:15:41 GMT  
		Size: 8.1 MB (8137077 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1a205f486aae953c175f2925896f947bcc84e410c3dfa99c0819f62a8a58cd3e`  
		Last Modified: Tue, 15 Dec 2026 21:15:36 GMT  
		Size: 1.9 KB (1889 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3d862124e23410b6fdc40576b47a7ef1cfb66e805483eade53125e03409aebc4`  
		Last Modified: Tue, 15 Dec 2026 21:15:36 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ee24ae0dea031899830d35b38b5788a4e5e1dabdb39a5906fdd1821b5e7b2af1`  
		Last Modified: Tue, 15 Dec 2026 21:15:36 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:66f56da358441ddac2dfb41ad60e7ffc56fb889cab00e1cd9b4c64e8464afa20`  
		Last Modified: Tue, 15 Dec 2026 21:15:36 GMT  
		Size: 1.3 KB (1296 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
