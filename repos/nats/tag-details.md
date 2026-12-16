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
$ docker pull nats@sha256:b0b920f86439536bfa92b67c2b89fa126ab4db2650a24ebd9e5316a04f601ac8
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
$ docker pull nats@sha256:74b80b793c2acfae6f1ed78f352cb3dc309317a2d38401e5ee2b5193f6c44a50
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.6 MB (7590472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:13bed402c78bfa2e9025990850a7716fe322844989acf26e16621d401f3e76a0`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:15:15 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:15:15 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:15:15 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:15:15 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:15:15 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:15:15 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:1952f4c60b67342921bff10e35e3690f310bde84a55f7ab2c67bfcdf2f9e6c66`  
		Last Modified: Tue, 15 Dec 2026 14:49:35 GMT  
		Size: 7.6 MB (7589964 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af0778fdd26b675c4685cd29f9e93224bd4a1d271b1e2bb62392e9bac8af6e80`  
		Last Modified: Wed, 16 Dec 2026 03:15:19 GMT  
		Size: 508.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2` - unknown; unknown

```console
$ docker pull nats@sha256:af5e5c1cb6ade696f6d0d58f070b41cecb7313a64cf5551d4bf68b14fc7170ab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.4 KB (10422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9187e20e03f603ddcf837b1548c0354b10b82ef0c5990a7bcd4c564cde9d90a`

```dockerfile
```

-	Layers:
	-	`sha256:9edcded411f94ad53851588c4116d0900c31542b07bde555fd9926a236bd153e`  
		Last Modified: Wed, 16 Dec 2026 03:15:19 GMT  
		Size: 10.4 KB (10422 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2` - linux; arm variant v6

```console
$ docker pull nats@sha256:f927117b4a1a26bc68444ddbae306ca83a4ee4809aa02240b068baebb8ab91ef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7328324 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9041884a689f23e72cfdb7e3d01c2ead8a99b1f2cdfeab6153edca29f8cf2d0e`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:19:22 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:19:22 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:19:22 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:19:22 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:19:22 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:19:22 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:233c0d3510231d7c1cb4badd6f895b116cae492ea3246869d1c891d0840a9010`  
		Last Modified: Tue, 15 Dec 2026 14:49:31 GMT  
		Size: 7.3 MB (7327815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5edc677b317191f3b60ab64fec17c14c2910673883b4949b73a4a8e0d832dabc`  
		Last Modified: Wed, 16 Dec 2026 03:19:26 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2` - unknown; unknown

```console
$ docker pull nats@sha256:522aadacbb68889b4b12b3e8b5299bbb4f6f854c56427ef5cea7e95cb26ab9fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 KB (10553 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:996fe2d566e38b559eb2ff4dbd508f55a02479718ab4d5351baeae82cee1ea8e`

```dockerfile
```

-	Layers:
	-	`sha256:705e34a7e68bd23598a4d7078a51fe687d22b51cd838923eb288be60f84fd368`  
		Last Modified: Wed, 16 Dec 2026 03:19:26 GMT  
		Size: 10.6 KB (10553 bytes)  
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
$ docker pull nats@sha256:9c78ea5975570023624596399c5e9ba31ac4eba131118cd0b003fcd08239ed71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.9 MB (6873818 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6845ab591e38122e9a5635b0957c75f372e4e9152490d234efb916ac2e34d6e4`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:43:06 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:43:06 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:43:06 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:43:06 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:43:06 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:43:06 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:cf9fc4116480c0d1410d54a5eaba94e44f0e819276310086b3904472d50c467a`  
		Last Modified: Tue, 15 Dec 2026 14:49:34 GMT  
		Size: 6.9 MB (6873309 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:946eca0b8bc48340295a44bc48bc04d5072a5ec1461099efce91b32470d415ef`  
		Last Modified: Wed, 16 Dec 2026 03:43:10 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2` - unknown; unknown

```console
$ docker pull nats@sha256:67ddd84bb6b14642c1a1f2a6220693f299e22df120ea1ed20383aaf671a89df0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 KB (10607 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2428ea0732ab61b76e433154b259cba40b4f42a7947098326fb9b3ffb22245b8`

```dockerfile
```

-	Layers:
	-	`sha256:3b28446c1802cc493b6085c048e57b58318f6880b4d8c537fd63676a61151089`  
		Last Modified: Wed, 16 Dec 2026 03:43:10 GMT  
		Size: 10.6 KB (10607 bytes)  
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
$ docker pull nats@sha256:9d87459b262d93aded7f4cd00b68e4c7d8e3c86a232d8bde61597affabe62a13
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
$ docker pull nats@sha256:b88c8eef9987be4f8a0f6e0e352959f17672557f6d7dd950f007a9533a75a389
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.9 MB (11879109 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6776d7aefff36cae0316597f7361dc1b16e1e06d8c398083eb7968d90e3fd7fd`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:14:17 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 02:14:17 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 02:14:17 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:14:17 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:14:17 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:14:17 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:14:17 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:14:17 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9e9464aaa2e1b49acb9162ff116199e4c51a74a97a5b1d4fead53442d329d5e`  
		Last Modified: Wed, 16 Dec 2026 02:14:22 GMT  
		Size: 8.0 MB (8004326 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92b03e14d94ff115f674ba7402e4c6b1bc41b426117ae57b788644b7efcc7c8f`  
		Last Modified: Wed, 16 Dec 2026 02:14:22 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85ec4a060faa4bdaf657e9549736964e1f97b047d0c10025a17adb9c4b32d694`  
		Last Modified: Wed, 16 Dec 2026 02:14:22 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:d750f6175713f73b2f0bc5204ed4b436384b31104e19876275a739d9d84486f4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.4 KB (15404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:66a3123d8a8c05bbbab69679977e908f20afc40667503c665f67c33983ced353`

```dockerfile
```

-	Layers:
	-	`sha256:4e6dcec5569da83715d0497e7e835682009b6ed27d5ac96ca934b77847d3c168`  
		Last Modified: Wed, 16 Dec 2026 02:14:22 GMT  
		Size: 15.4 KB (15404 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2-alpine` - linux; arm variant v6

```console
$ docker pull nats@sha256:7363241cab8dbce0379c5f77dd4aa31f2b1630034fa0c057dae867b656628e80
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.3 MB (11322939 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:70324a678e64e9386a7ae930ed94218a5baedd027cd81e10ffc39fabe46119dc`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:17:39 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 02:17:39 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 02:17:39 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:17:39 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:17:39 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:17:39 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:17:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:17:39 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4aa460bbc8eb6b5d65e266b616c974a9766edb90809e8313e7129db887acfbd3`  
		Last Modified: Wed, 16 Dec 2026 02:17:44 GMT  
		Size: 7.7 MB (7742537 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e67b79cc71e2cd20963d8350a2b64cf9b5a6093782a8576b76d1c156d24b7244`  
		Last Modified: Wed, 16 Dec 2026 02:17:43 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e402bc0c345e1ee4fd15ddb6069cc3805ca2dcb296d173aec387d079ae3c70e`  
		Last Modified: Wed, 16 Dec 2026 02:17:43 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:24db4fc68526b0141f8e87f38ab16900d322482d64386cbe44e7523155a104ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15516 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d66247ca16c8955a2ec74012c4ac10952293e6efcc223c1d1fe926b06483878c`

```dockerfile
```

-	Layers:
	-	`sha256:779849fda4fb6cf813abc5ee894c7805a3256d46bbcfac10c6c2d4155ad0b888`  
		Last Modified: Wed, 16 Dec 2026 02:17:43 GMT  
		Size: 15.5 KB (15516 bytes)  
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
$ docker pull nats@sha256:b2200b0545e271d3f297a3cfbf6b9de23cbe1feecb88fd2675aafad1b61f7ed3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.5 MB (11499803 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:37ab29753b52ea4e91283cd85e926bf44aa85d6d03bd67da750e7b77078aea9d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:14:03 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 02:14:03 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 02:14:03 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:14:03 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:14:03 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:14:03 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:14:03 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:14:03 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20cd207e585a3580fb3af42341e9d7abab95d58aaaf852151351a6380618206c`  
		Last Modified: Wed, 16 Dec 2026 02:14:08 GMT  
		Size: 7.3 MB (7289622 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:63e4a4ce9ae52b150deb913cc527411d1a997b44d690a56ada06a618b07048cc`  
		Last Modified: Wed, 16 Dec 2026 02:14:08 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffc932e0fa75c7bdb2cadf173484212e74f394e326c86d1ce6e278ded3951aa9`  
		Last Modified: Wed, 16 Dec 2026 02:14:08 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:2421236859d4164fe8be7db2ac5df323c6cf0948cee8b2996a69475100e8b9d8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.6 KB (15556 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:91e913f23f9146359e80fd8d3b9b580ea9557d2b413fbea79895a01247244301`

```dockerfile
```

-	Layers:
	-	`sha256:019fc593a1568291156b5785d5569b77e5890f9634810ab5ca357c5193178904`  
		Last Modified: Wed, 16 Dec 2026 02:14:08 GMT  
		Size: 15.6 KB (15556 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2-alpine` - linux; ppc64le

```console
$ docker pull nats@sha256:fe0abce73cfa53bcdeb792112c758e2a9be6425b6a3db2ccf58a4b202e5c35d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.2 MB (11203189 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac1a18f785cd5c159d4852fa82a47be01c4e077c7b333ac26b9210cbce48fafe`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:31:36 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 02:31:36 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 02:31:36 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:31:36 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:31:37 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:31:37 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:31:37 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:31:37 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:7d45215827e4f54f84a7b15819e1a0c24cf6f91b8a64460e75da22a804d96ed4`  
		Last Modified: Wed, 16 Dec 2026 01:26:47 GMT  
		Size: 3.8 MB (3838581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84087cf37433eaf93bf54bd60941ec5be269e0326a123cc2122b2cecf20bcc59`  
		Last Modified: Wed, 16 Dec 2026 02:31:44 GMT  
		Size: 7.4 MB (7363642 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46e9f07e178247d12339f3019f6b34d486e0f943701c5bcf85f6d98f7a272f09`  
		Last Modified: Wed, 16 Dec 2026 02:31:44 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b607c49c8c093f36831ddd2488b7c902d46e38831c455d3f2291443f62a0232`  
		Last Modified: Wed, 16 Dec 2026 02:31:44 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:ee9ce2825d2c131891f75e20405727bc37c59ec2136e3ba593f6f02f3c039bce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ea4b991b684205bb2dcea2dbd3db7150b256027fbdb7ac52b21fc96fa253c77`

```dockerfile
```

-	Layers:
	-	`sha256:4a9c35e8c2e874b11eaf023f0186eea0b5b41e06528224e16ebc94cba93a7f48`  
		Last Modified: Wed, 16 Dec 2026 02:31:44 GMT  
		Size: 15.5 KB (15472 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2-alpine` - linux; s390x

```console
$ docker pull nats@sha256:03ebd3a719315e5de3713f90dbfeee603ce40637bd2ca480580373d5adc148a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.5 MB (11529959 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e22bf812b70859b3db05062a3905de738cfcf1b8d90b707aa7f0f2709d8ec8b2`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:23:14 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 03:23:14 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 03:23:14 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 03:23:14 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:23:14 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 03:23:14 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:23:14 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 03:23:14 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bf8a44af7e78af355bcd4e7bf2ad19492d4e72dc31210b0061003565e3542f96`  
		Last Modified: Wed, 16 Dec 2026 03:23:22 GMT  
		Size: 7.8 MB (7795946 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6b8fd11d1e9bf278152f7b861c25126942c7dbff0c338db2b3bfaaa4a546430`  
		Last Modified: Wed, 16 Dec 2026 03:23:22 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72843d7b7087a45828cea9b87e1aded1932bc5000cd1795612df6353d4de8261`  
		Last Modified: Wed, 16 Dec 2026 03:23:22 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:5f87a883f5bb4f89efcc871aa883bff5e8916767ee4cc9647a56ca76a2dc4486
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.4 KB (15404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6eab71614e2bbd7aa0aa55ed91cdcb2361ce59055739a4ee1ed836c9ef0d8a76`

```dockerfile
```

-	Layers:
	-	`sha256:9ce791cccdc622de931a7c1efcbdfe651ad94e4f380ad0c7c796f109c8403d1c`  
		Last Modified: Wed, 16 Dec 2026 03:23:22 GMT  
		Size: 15.4 KB (15404 bytes)  
		MIME: application/vnd.in-toto+json

## `nats:2-alpine3.25`

```console
$ docker pull nats@sha256:9d87459b262d93aded7f4cd00b68e4c7d8e3c86a232d8bde61597affabe62a13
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
$ docker pull nats@sha256:b88c8eef9987be4f8a0f6e0e352959f17672557f6d7dd950f007a9533a75a389
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.9 MB (11879109 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6776d7aefff36cae0316597f7361dc1b16e1e06d8c398083eb7968d90e3fd7fd`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:14:17 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 02:14:17 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 02:14:17 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:14:17 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:14:17 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:14:17 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:14:17 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:14:17 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9e9464aaa2e1b49acb9162ff116199e4c51a74a97a5b1d4fead53442d329d5e`  
		Last Modified: Wed, 16 Dec 2026 02:14:22 GMT  
		Size: 8.0 MB (8004326 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92b03e14d94ff115f674ba7402e4c6b1bc41b426117ae57b788644b7efcc7c8f`  
		Last Modified: Wed, 16 Dec 2026 02:14:22 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85ec4a060faa4bdaf657e9549736964e1f97b047d0c10025a17adb9c4b32d694`  
		Last Modified: Wed, 16 Dec 2026 02:14:22 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:d750f6175713f73b2f0bc5204ed4b436384b31104e19876275a739d9d84486f4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.4 KB (15404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:66a3123d8a8c05bbbab69679977e908f20afc40667503c665f67c33983ced353`

```dockerfile
```

-	Layers:
	-	`sha256:4e6dcec5569da83715d0497e7e835682009b6ed27d5ac96ca934b77847d3c168`  
		Last Modified: Wed, 16 Dec 2026 02:14:22 GMT  
		Size: 15.4 KB (15404 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2-alpine3.25` - linux; arm variant v6

```console
$ docker pull nats@sha256:7363241cab8dbce0379c5f77dd4aa31f2b1630034fa0c057dae867b656628e80
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.3 MB (11322939 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:70324a678e64e9386a7ae930ed94218a5baedd027cd81e10ffc39fabe46119dc`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:17:39 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 02:17:39 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 02:17:39 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:17:39 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:17:39 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:17:39 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:17:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:17:39 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4aa460bbc8eb6b5d65e266b616c974a9766edb90809e8313e7129db887acfbd3`  
		Last Modified: Wed, 16 Dec 2026 02:17:44 GMT  
		Size: 7.7 MB (7742537 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e67b79cc71e2cd20963d8350a2b64cf9b5a6093782a8576b76d1c156d24b7244`  
		Last Modified: Wed, 16 Dec 2026 02:17:43 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e402bc0c345e1ee4fd15ddb6069cc3805ca2dcb296d173aec387d079ae3c70e`  
		Last Modified: Wed, 16 Dec 2026 02:17:43 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:24db4fc68526b0141f8e87f38ab16900d322482d64386cbe44e7523155a104ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15516 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d66247ca16c8955a2ec74012c4ac10952293e6efcc223c1d1fe926b06483878c`

```dockerfile
```

-	Layers:
	-	`sha256:779849fda4fb6cf813abc5ee894c7805a3256d46bbcfac10c6c2d4155ad0b888`  
		Last Modified: Wed, 16 Dec 2026 02:17:43 GMT  
		Size: 15.5 KB (15516 bytes)  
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
$ docker pull nats@sha256:b2200b0545e271d3f297a3cfbf6b9de23cbe1feecb88fd2675aafad1b61f7ed3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.5 MB (11499803 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:37ab29753b52ea4e91283cd85e926bf44aa85d6d03bd67da750e7b77078aea9d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:14:03 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 02:14:03 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 02:14:03 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:14:03 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:14:03 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:14:03 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:14:03 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:14:03 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20cd207e585a3580fb3af42341e9d7abab95d58aaaf852151351a6380618206c`  
		Last Modified: Wed, 16 Dec 2026 02:14:08 GMT  
		Size: 7.3 MB (7289622 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:63e4a4ce9ae52b150deb913cc527411d1a997b44d690a56ada06a618b07048cc`  
		Last Modified: Wed, 16 Dec 2026 02:14:08 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffc932e0fa75c7bdb2cadf173484212e74f394e326c86d1ce6e278ded3951aa9`  
		Last Modified: Wed, 16 Dec 2026 02:14:08 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:2421236859d4164fe8be7db2ac5df323c6cf0948cee8b2996a69475100e8b9d8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.6 KB (15556 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:91e913f23f9146359e80fd8d3b9b580ea9557d2b413fbea79895a01247244301`

```dockerfile
```

-	Layers:
	-	`sha256:019fc593a1568291156b5785d5569b77e5890f9634810ab5ca357c5193178904`  
		Last Modified: Wed, 16 Dec 2026 02:14:08 GMT  
		Size: 15.6 KB (15556 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2-alpine3.25` - linux; ppc64le

```console
$ docker pull nats@sha256:fe0abce73cfa53bcdeb792112c758e2a9be6425b6a3db2ccf58a4b202e5c35d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.2 MB (11203189 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac1a18f785cd5c159d4852fa82a47be01c4e077c7b333ac26b9210cbce48fafe`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:31:36 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 02:31:36 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 02:31:36 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:31:36 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:31:37 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:31:37 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:31:37 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:31:37 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:7d45215827e4f54f84a7b15819e1a0c24cf6f91b8a64460e75da22a804d96ed4`  
		Last Modified: Wed, 16 Dec 2026 01:26:47 GMT  
		Size: 3.8 MB (3838581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84087cf37433eaf93bf54bd60941ec5be269e0326a123cc2122b2cecf20bcc59`  
		Last Modified: Wed, 16 Dec 2026 02:31:44 GMT  
		Size: 7.4 MB (7363642 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46e9f07e178247d12339f3019f6b34d486e0f943701c5bcf85f6d98f7a272f09`  
		Last Modified: Wed, 16 Dec 2026 02:31:44 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b607c49c8c093f36831ddd2488b7c902d46e38831c455d3f2291443f62a0232`  
		Last Modified: Wed, 16 Dec 2026 02:31:44 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:ee9ce2825d2c131891f75e20405727bc37c59ec2136e3ba593f6f02f3c039bce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ea4b991b684205bb2dcea2dbd3db7150b256027fbdb7ac52b21fc96fa253c77`

```dockerfile
```

-	Layers:
	-	`sha256:4a9c35e8c2e874b11eaf023f0186eea0b5b41e06528224e16ebc94cba93a7f48`  
		Last Modified: Wed, 16 Dec 2026 02:31:44 GMT  
		Size: 15.5 KB (15472 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2-alpine3.25` - linux; s390x

```console
$ docker pull nats@sha256:03ebd3a719315e5de3713f90dbfeee603ce40637bd2ca480580373d5adc148a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.5 MB (11529959 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e22bf812b70859b3db05062a3905de738cfcf1b8d90b707aa7f0f2709d8ec8b2`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:23:14 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 03:23:14 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 03:23:14 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 03:23:14 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:23:14 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 03:23:14 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:23:14 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 03:23:14 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bf8a44af7e78af355bcd4e7bf2ad19492d4e72dc31210b0061003565e3542f96`  
		Last Modified: Wed, 16 Dec 2026 03:23:22 GMT  
		Size: 7.8 MB (7795946 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6b8fd11d1e9bf278152f7b861c25126942c7dbff0c338db2b3bfaaa4a546430`  
		Last Modified: Wed, 16 Dec 2026 03:23:22 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72843d7b7087a45828cea9b87e1aded1932bc5000cd1795612df6353d4de8261`  
		Last Modified: Wed, 16 Dec 2026 03:23:22 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:5f87a883f5bb4f89efcc871aa883bff5e8916767ee4cc9647a56ca76a2dc4486
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.4 KB (15404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6eab71614e2bbd7aa0aa55ed91cdcb2361ce59055739a4ee1ed836c9ef0d8a76`

```dockerfile
```

-	Layers:
	-	`sha256:9ce791cccdc622de931a7c1efcbdfe651ad94e4f380ad0c7c796f109c8403d1c`  
		Last Modified: Wed, 16 Dec 2026 03:23:22 GMT  
		Size: 15.4 KB (15404 bytes)  
		MIME: application/vnd.in-toto+json

## `nats:2-linux`

```console
$ docker pull nats@sha256:c715602927fdaa7a39512818f10463b4f1665f3c569a70390f3eb97fd3381b95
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
$ docker pull nats@sha256:74b80b793c2acfae6f1ed78f352cb3dc309317a2d38401e5ee2b5193f6c44a50
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.6 MB (7590472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:13bed402c78bfa2e9025990850a7716fe322844989acf26e16621d401f3e76a0`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:15:15 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:15:15 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:15:15 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:15:15 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:15:15 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:15:15 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:1952f4c60b67342921bff10e35e3690f310bde84a55f7ab2c67bfcdf2f9e6c66`  
		Last Modified: Tue, 15 Dec 2026 14:49:35 GMT  
		Size: 7.6 MB (7589964 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af0778fdd26b675c4685cd29f9e93224bd4a1d271b1e2bb62392e9bac8af6e80`  
		Last Modified: Wed, 16 Dec 2026 03:15:19 GMT  
		Size: 508.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2-linux` - unknown; unknown

```console
$ docker pull nats@sha256:af5e5c1cb6ade696f6d0d58f070b41cecb7313a64cf5551d4bf68b14fc7170ab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.4 KB (10422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9187e20e03f603ddcf837b1548c0354b10b82ef0c5990a7bcd4c564cde9d90a`

```dockerfile
```

-	Layers:
	-	`sha256:9edcded411f94ad53851588c4116d0900c31542b07bde555fd9926a236bd153e`  
		Last Modified: Wed, 16 Dec 2026 03:15:19 GMT  
		Size: 10.4 KB (10422 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2-linux` - linux; arm variant v6

```console
$ docker pull nats@sha256:f927117b4a1a26bc68444ddbae306ca83a4ee4809aa02240b068baebb8ab91ef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7328324 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9041884a689f23e72cfdb7e3d01c2ead8a99b1f2cdfeab6153edca29f8cf2d0e`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:19:22 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:19:22 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:19:22 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:19:22 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:19:22 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:19:22 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:233c0d3510231d7c1cb4badd6f895b116cae492ea3246869d1c891d0840a9010`  
		Last Modified: Tue, 15 Dec 2026 14:49:31 GMT  
		Size: 7.3 MB (7327815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5edc677b317191f3b60ab64fec17c14c2910673883b4949b73a4a8e0d832dabc`  
		Last Modified: Wed, 16 Dec 2026 03:19:26 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2-linux` - unknown; unknown

```console
$ docker pull nats@sha256:522aadacbb68889b4b12b3e8b5299bbb4f6f854c56427ef5cea7e95cb26ab9fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 KB (10553 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:996fe2d566e38b559eb2ff4dbd508f55a02479718ab4d5351baeae82cee1ea8e`

```dockerfile
```

-	Layers:
	-	`sha256:705e34a7e68bd23598a4d7078a51fe687d22b51cd838923eb288be60f84fd368`  
		Last Modified: Wed, 16 Dec 2026 03:19:26 GMT  
		Size: 10.6 KB (10553 bytes)  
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
$ docker pull nats@sha256:9c78ea5975570023624596399c5e9ba31ac4eba131118cd0b003fcd08239ed71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.9 MB (6873818 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6845ab591e38122e9a5635b0957c75f372e4e9152490d234efb916ac2e34d6e4`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:43:06 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:43:06 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:43:06 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:43:06 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:43:06 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:43:06 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:cf9fc4116480c0d1410d54a5eaba94e44f0e819276310086b3904472d50c467a`  
		Last Modified: Tue, 15 Dec 2026 14:49:34 GMT  
		Size: 6.9 MB (6873309 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:946eca0b8bc48340295a44bc48bc04d5072a5ec1461099efce91b32470d415ef`  
		Last Modified: Wed, 16 Dec 2026 03:43:10 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2-linux` - unknown; unknown

```console
$ docker pull nats@sha256:67ddd84bb6b14642c1a1f2a6220693f299e22df120ea1ed20383aaf671a89df0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 KB (10607 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2428ea0732ab61b76e433154b259cba40b4f42a7947098326fb9b3ffb22245b8`

```dockerfile
```

-	Layers:
	-	`sha256:3b28446c1802cc493b6085c048e57b58318f6880b4d8c537fd63676a61151089`  
		Last Modified: Wed, 16 Dec 2026 03:43:10 GMT  
		Size: 10.6 KB (10607 bytes)  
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
$ docker pull nats@sha256:c715602927fdaa7a39512818f10463b4f1665f3c569a70390f3eb97fd3381b95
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
$ docker pull nats@sha256:74b80b793c2acfae6f1ed78f352cb3dc309317a2d38401e5ee2b5193f6c44a50
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.6 MB (7590472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:13bed402c78bfa2e9025990850a7716fe322844989acf26e16621d401f3e76a0`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:15:15 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:15:15 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:15:15 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:15:15 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:15:15 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:15:15 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:1952f4c60b67342921bff10e35e3690f310bde84a55f7ab2c67bfcdf2f9e6c66`  
		Last Modified: Tue, 15 Dec 2026 14:49:35 GMT  
		Size: 7.6 MB (7589964 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af0778fdd26b675c4685cd29f9e93224bd4a1d271b1e2bb62392e9bac8af6e80`  
		Last Modified: Wed, 16 Dec 2026 03:15:19 GMT  
		Size: 508.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2-scratch` - unknown; unknown

```console
$ docker pull nats@sha256:af5e5c1cb6ade696f6d0d58f070b41cecb7313a64cf5551d4bf68b14fc7170ab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.4 KB (10422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9187e20e03f603ddcf837b1548c0354b10b82ef0c5990a7bcd4c564cde9d90a`

```dockerfile
```

-	Layers:
	-	`sha256:9edcded411f94ad53851588c4116d0900c31542b07bde555fd9926a236bd153e`  
		Last Modified: Wed, 16 Dec 2026 03:15:19 GMT  
		Size: 10.4 KB (10422 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2-scratch` - linux; arm variant v6

```console
$ docker pull nats@sha256:f927117b4a1a26bc68444ddbae306ca83a4ee4809aa02240b068baebb8ab91ef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7328324 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9041884a689f23e72cfdb7e3d01c2ead8a99b1f2cdfeab6153edca29f8cf2d0e`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:19:22 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:19:22 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:19:22 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:19:22 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:19:22 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:19:22 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:233c0d3510231d7c1cb4badd6f895b116cae492ea3246869d1c891d0840a9010`  
		Last Modified: Tue, 15 Dec 2026 14:49:31 GMT  
		Size: 7.3 MB (7327815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5edc677b317191f3b60ab64fec17c14c2910673883b4949b73a4a8e0d832dabc`  
		Last Modified: Wed, 16 Dec 2026 03:19:26 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2-scratch` - unknown; unknown

```console
$ docker pull nats@sha256:522aadacbb68889b4b12b3e8b5299bbb4f6f854c56427ef5cea7e95cb26ab9fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 KB (10553 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:996fe2d566e38b559eb2ff4dbd508f55a02479718ab4d5351baeae82cee1ea8e`

```dockerfile
```

-	Layers:
	-	`sha256:705e34a7e68bd23598a4d7078a51fe687d22b51cd838923eb288be60f84fd368`  
		Last Modified: Wed, 16 Dec 2026 03:19:26 GMT  
		Size: 10.6 KB (10553 bytes)  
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
$ docker pull nats@sha256:9c78ea5975570023624596399c5e9ba31ac4eba131118cd0b003fcd08239ed71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.9 MB (6873818 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6845ab591e38122e9a5635b0957c75f372e4e9152490d234efb916ac2e34d6e4`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:43:06 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:43:06 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:43:06 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:43:06 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:43:06 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:43:06 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:cf9fc4116480c0d1410d54a5eaba94e44f0e819276310086b3904472d50c467a`  
		Last Modified: Tue, 15 Dec 2026 14:49:34 GMT  
		Size: 6.9 MB (6873309 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:946eca0b8bc48340295a44bc48bc04d5072a5ec1461099efce91b32470d415ef`  
		Last Modified: Wed, 16 Dec 2026 03:43:10 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2-scratch` - unknown; unknown

```console
$ docker pull nats@sha256:67ddd84bb6b14642c1a1f2a6220693f299e22df120ea1ed20383aaf671a89df0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 KB (10607 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2428ea0732ab61b76e433154b259cba40b4f42a7947098326fb9b3ffb22245b8`

```dockerfile
```

-	Layers:
	-	`sha256:3b28446c1802cc493b6085c048e57b58318f6880b4d8c537fd63676a61151089`  
		Last Modified: Wed, 16 Dec 2026 03:43:10 GMT  
		Size: 10.6 KB (10607 bytes)  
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
$ docker pull nats@sha256:b27de931e87fa67fd344f981e050332bc636dab6a4245b3db204e586d79dd272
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
$ docker pull nats@sha256:c1c43d59eb0890eb982c72850745171055d09391e64318d57a69fc814e9d8230
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7307773 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:04e8f91bdb772495756152a80b6693820bd0a8006480f32c346175a644027f36`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:15:17 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:15:17 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:15:17 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:15:17 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:15:17 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:15:17 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:49acbc59f4d5cd47bcb5ee4adde7751b180c4997ff20dfbcc156a5b91ef0f7e5`  
		Last Modified: Tue, 15 Dec 2026 14:49:27 GMT  
		Size: 7.3 MB (7307263 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3fff42d265df266a85e9e5b4441d79d5a6709eee67293f52b2a17c213e437058`  
		Last Modified: Wed, 16 Dec 2026 03:15:21 GMT  
		Size: 510.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14` - unknown; unknown

```console
$ docker pull nats@sha256:e48d966eb067ad08ee3927a8cf8188ebf44dfae4759491feb037827fe2d7be03
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 KB (8668 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0bb5ecc471a9495b3453b18ef690c667752a6f25a1eb62b06f399dc6735fdf22`

```dockerfile
```

-	Layers:
	-	`sha256:f5fb544ad0045a2c2b2a1fd03515cc79a49af0a87969628c0e1618497357181f`  
		Last Modified: Wed, 16 Dec 2026 03:15:21 GMT  
		Size: 8.7 KB (8668 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14` - linux; arm variant v6

```console
$ docker pull nats@sha256:8dd83c4f8ebf72bf0ee8fc78555f59b44d60a44b128552a01d23474f8f88c919
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7061997 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0e0ba8cc6aa873cf0ce037f82d6ab24885151c2991a153c7f8664ba13b5ec9e2`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:19:25 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:19:25 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:19:25 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:19:25 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:19:25 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:19:25 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:ca628b1d4099762952f53ea6ec93538982af72d24a5979f577354fd7de7ed096`  
		Last Modified: Tue, 15 Dec 2026 14:49:24 GMT  
		Size: 7.1 MB (7061487 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78d7bb839db5285a13beedf9763494f6a862c1321b3f52a1cf91e79c51ae37fd`  
		Last Modified: Wed, 16 Dec 2026 03:19:29 GMT  
		Size: 510.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14` - unknown; unknown

```console
$ docker pull nats@sha256:3909f568139bb588bbf62186a6413ad93ef9fbead0afb48562810a975c244e3a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.8 KB (8750 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d4f0455daa414b2ad12d09a11fe763d2bdcc514dea94aae2147117ce876e8fa2`

```dockerfile
```

-	Layers:
	-	`sha256:229afe51ec6864d8ba687e24d3831c6309aeae0046be6b0d7619568f4a2d4184`  
		Last Modified: Wed, 16 Dec 2026 03:19:29 GMT  
		Size: 8.8 KB (8750 bytes)  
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
$ docker pull nats@sha256:0681df5181afdcbe6636b18da65790e46f948e49331a2d877729f3d779b2abe5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6617438 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:65774b76759133addfc665944d898fa98b754b12209e497f70caadc2fbe441e4`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:43:17 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:43:17 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:43:17 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:43:17 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:43:17 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:43:17 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:5a422b12fb56a76e61e5cd927b4b8ff3d587f8538b71c3469153f1e37433d0cc`  
		Last Modified: Tue, 15 Dec 2026 14:49:24 GMT  
		Size: 6.6 MB (6616930 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b7b5234faa6395377028e38241867d7d1bd24845d7ebc2148a53b5fa9d24b8e`  
		Last Modified: Wed, 16 Dec 2026 03:43:21 GMT  
		Size: 508.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14` - unknown; unknown

```console
$ docker pull nats@sha256:a74720d2d5f39f6566feeb0ed86de3a528891f8ca00bd5d747536151cbcd3cf8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.8 KB (8781 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cb05b1e4773ba7b3d3d4b0b72cca9f0db61192a2b1850fafd017d68b11534c7c`

```dockerfile
```

-	Layers:
	-	`sha256:531b65b2ae019990608cfdb2a1270f7f70e6a35d3916724281048d05331582d1`  
		Last Modified: Wed, 16 Dec 2026 03:43:21 GMT  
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
$ docker pull nats@sha256:a715e29426041666c7111931b67d9949323e2fbd1f940f0b8372561fc4976830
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
$ docker pull nats@sha256:d5498d881ee6b4c7d4189bbb7df19f0ad21ae4708b67f8be6601ceb5f8ca4001
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.6 MB (11595440 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5b5444d16be7d2f8648430db6e01e549f77222a291457059c1b2e8207ab29d2d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:14:24 GMT
ENV NATS_SERVER=2.14.11
# Wed, 16 Dec 2026 02:14:24 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Wed, 16 Dec 2026 02:14:24 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:14:24 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:14:24 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:14:24 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:14:24 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:14:24 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1ed0fc84bcfad41b4424ee8e40e831eb5649e2919b09790fe9bf62f009bdd1a`  
		Last Modified: Wed, 16 Dec 2026 02:14:29 GMT  
		Size: 7.7 MB (7720655 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48d6ddd846a4d208014eb6927b1171a05911fbfa519a1e13ecf0fd91490be1db`  
		Last Modified: Wed, 16 Dec 2026 02:14:29 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0542bd1da50c3898b8eb82a75dc2b681a611cf9a53d2b7897b68a08de6ef6c62`  
		Last Modified: Wed, 16 Dec 2026 02:14:29 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:116114d43ee1d9ef378f750122a408d77c9499c3aa408dbd26e9c0159014fb8f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.2 KB (14209 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a40e515091e06cda654852ff9ec6a64450131d5a8bfb51cac9ed44e7ea292839`

```dockerfile
```

-	Layers:
	-	`sha256:5a753ab05ce67873d91ceab0401f39474868487e5797c534a3e881580b68056a`  
		Last Modified: Wed, 16 Dec 2026 02:14:29 GMT  
		Size: 14.2 KB (14209 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14-alpine` - linux; arm variant v6

```console
$ docker pull nats@sha256:a6cc1a21ab7900186d778f93333a1410f7d202f0b2dfcc3d4125548f0ecc94b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.1 MB (11057862 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e13f489037d8ba3aea83ed97ab3e0cb7f24c498ba201aa4f7aea8c94ba77680f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:17:43 GMT
ENV NATS_SERVER=2.14.11
# Wed, 16 Dec 2026 02:17:43 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Wed, 16 Dec 2026 02:17:43 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:17:43 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:17:43 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:17:43 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:17:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:17:43 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d1f173ed53a7f30c180c48ff89534eb18a59cacbcbb883950de4775f2649dbe`  
		Last Modified: Wed, 16 Dec 2026 02:17:47 GMT  
		Size: 7.5 MB (7477458 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b68198f1bda1cba47454e7f312ca8439f598cf92b67439fe615d76d6a15324fb`  
		Last Modified: Wed, 16 Dec 2026 02:17:47 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60d769941b91155d8a3132ff912afe450e9b4fbaead144caec2f145161a1c6b4`  
		Last Modified: Wed, 16 Dec 2026 02:17:47 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:8b974aa123741c4c208a48927c69999bcb963c9e99b0a125884b3d6e8e3c880e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.3 KB (14289 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cd80e3a848f9a86bab8a61f47d19eecad591e59a731ab60a8b9c8f73ba2812aa`

```dockerfile
```

-	Layers:
	-	`sha256:e5020b296dd811dbc0a6e0d1c0561e27c1a395ef1fe678b24057cadf5581066c`  
		Last Modified: Wed, 16 Dec 2026 02:17:47 GMT  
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
$ docker pull nats@sha256:16a4d20910d35e919d3b6c523d9a3f763d403a4a07b561a524457f59a23e596a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.2 MB (11243183 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:554e72cb185bcf4367a1d45bd40096f41b263de242279052a30b3cb9258db2dd`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:11:35 GMT
ENV NATS_SERVER=2.14.11
# Wed, 16 Dec 2026 02:11:35 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Wed, 16 Dec 2026 02:11:35 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:11:35 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:11:35 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:11:35 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:11:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:11:35 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7dd777af2d1e72aff3f920ab9f372a766cfaa64644841d90c6c61d62fc10731a`  
		Last Modified: Wed, 16 Dec 2026 02:11:40 GMT  
		Size: 7.0 MB (7033003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:833989e3bd6c752749a9e70597e9cb4c75f55a53be5e6eb2c40b710d033d91a6`  
		Last Modified: Wed, 16 Dec 2026 02:11:40 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a80e19f0324ebebe0d2830f3268f4338e861e1f58a87d1614965ce6d963b9ec`  
		Last Modified: Wed, 16 Dec 2026 02:11:40 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:e67d9fd7d826040765348362d0a824376cdf823675ba61225b09c99dc6ea9740
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.3 KB (14313 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c7cdd58f9847bdf9237d4459739667048be445cedd4f09402644de200360d7e`

```dockerfile
```

-	Layers:
	-	`sha256:e63364f75e6dd00f8025c8a6ccc8608f3783b3c75d216e59b42fc9f7c3e2197a`  
		Last Modified: Wed, 16 Dec 2026 02:11:40 GMT  
		Size: 14.3 KB (14313 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14-alpine` - linux; ppc64le

```console
$ docker pull nats@sha256:37d0f87ecda9275a8e5c4f257766021160715c0e187d0e5cc0838da692a2d528
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.9 MB (10942945 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:74e1e7d51b84810703bc95600c15db7da1c6e41e21c2a86e9af35de6f7283576`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:32:00 GMT
ENV NATS_SERVER=2.14.11
# Wed, 16 Dec 2026 02:32:00 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Wed, 16 Dec 2026 02:32:00 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:32:02 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:32:03 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:32:03 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:32:03 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:32:03 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:7d45215827e4f54f84a7b15819e1a0c24cf6f91b8a64460e75da22a804d96ed4`  
		Last Modified: Wed, 16 Dec 2026 01:26:47 GMT  
		Size: 3.8 MB (3838581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:043475901a028d30050f832cfcdc9f1723de5014adc7880b8088da76479b5ebd`  
		Last Modified: Wed, 16 Dec 2026 02:32:09 GMT  
		Size: 7.1 MB (7103396 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c2e1b2d9d14513926471f37c094c510b7a94526f91d62e08cf0e1f131ab4cb4`  
		Last Modified: Wed, 16 Dec 2026 02:32:09 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f7bbf20e4d85d986ffb1afd77c0bb069c3934276094511d294f0fce6788d138`  
		Last Modified: Wed, 16 Dec 2026 02:32:09 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:d314efbbb3a6c4b049298ccfd7b3796e561c812a82e92b42139331997ce02cd8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.3 KB (14253 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9707f21c4cc55093ca5c3d461bae7ea0c7a08de18107d3b4a8ea9f77b60d4293`

```dockerfile
```

-	Layers:
	-	`sha256:77b5fe7a45451d2732f3a03f432922a48c848b677c2052557b4977aa671f5fb2`  
		Last Modified: Wed, 16 Dec 2026 02:32:09 GMT  
		Size: 14.3 KB (14253 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14-alpine` - linux; s390x

```console
$ docker pull nats@sha256:5f4554b07f76e5544371718e06a7854f1b060276d404dd548f24498707fd3905
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.3 MB (11253292 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:77de44268daea65590061491791c552fcf60027f41f234f922a150c8ef24a401`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:23:26 GMT
ENV NATS_SERVER=2.14.11
# Wed, 16 Dec 2026 03:23:26 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Wed, 16 Dec 2026 03:23:26 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 03:23:26 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:23:26 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 03:23:26 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:23:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 03:23:26 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61d62c0c15c395185daa1bd75b7fa388be0b973e7bdeb03a85a83fda715dabbe`  
		Last Modified: Wed, 16 Dec 2026 03:23:34 GMT  
		Size: 7.5 MB (7519278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df792e0fcc5345edb8c814ff430b1072b47da3930f3405ae6fb8da5a122f7cba`  
		Last Modified: Wed, 16 Dec 2026 03:23:34 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d1fcd4755b516a68f8076e0448c707a9dab1c464b0aa7146ca5c47f3095742d`  
		Last Modified: Wed, 16 Dec 2026 03:23:34 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:1bbae10de01b61af3b4f0a22430d95c2e5ec572f95cbbfdcfeef5c53d9f57966
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.2 KB (14209 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:730cafd55c0f3fc11a102c0cf383ec35b0f265db9916534714c967a4f71f9272`

```dockerfile
```

-	Layers:
	-	`sha256:a546a2487ed88c093d73f53d3df4b9b521ba88736828093b39bd8ee1afec361e`  
		Last Modified: Wed, 16 Dec 2026 03:23:33 GMT  
		Size: 14.2 KB (14209 bytes)  
		MIME: application/vnd.in-toto+json

## `nats:2.14-alpine3.25`

```console
$ docker pull nats@sha256:a715e29426041666c7111931b67d9949323e2fbd1f940f0b8372561fc4976830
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
$ docker pull nats@sha256:d5498d881ee6b4c7d4189bbb7df19f0ad21ae4708b67f8be6601ceb5f8ca4001
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.6 MB (11595440 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5b5444d16be7d2f8648430db6e01e549f77222a291457059c1b2e8207ab29d2d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:14:24 GMT
ENV NATS_SERVER=2.14.11
# Wed, 16 Dec 2026 02:14:24 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Wed, 16 Dec 2026 02:14:24 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:14:24 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:14:24 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:14:24 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:14:24 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:14:24 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1ed0fc84bcfad41b4424ee8e40e831eb5649e2919b09790fe9bf62f009bdd1a`  
		Last Modified: Wed, 16 Dec 2026 02:14:29 GMT  
		Size: 7.7 MB (7720655 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48d6ddd846a4d208014eb6927b1171a05911fbfa519a1e13ecf0fd91490be1db`  
		Last Modified: Wed, 16 Dec 2026 02:14:29 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0542bd1da50c3898b8eb82a75dc2b681a611cf9a53d2b7897b68a08de6ef6c62`  
		Last Modified: Wed, 16 Dec 2026 02:14:29 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:116114d43ee1d9ef378f750122a408d77c9499c3aa408dbd26e9c0159014fb8f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.2 KB (14209 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a40e515091e06cda654852ff9ec6a64450131d5a8bfb51cac9ed44e7ea292839`

```dockerfile
```

-	Layers:
	-	`sha256:5a753ab05ce67873d91ceab0401f39474868487e5797c534a3e881580b68056a`  
		Last Modified: Wed, 16 Dec 2026 02:14:29 GMT  
		Size: 14.2 KB (14209 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14-alpine3.25` - linux; arm variant v6

```console
$ docker pull nats@sha256:a6cc1a21ab7900186d778f93333a1410f7d202f0b2dfcc3d4125548f0ecc94b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.1 MB (11057862 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e13f489037d8ba3aea83ed97ab3e0cb7f24c498ba201aa4f7aea8c94ba77680f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:17:43 GMT
ENV NATS_SERVER=2.14.11
# Wed, 16 Dec 2026 02:17:43 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Wed, 16 Dec 2026 02:17:43 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:17:43 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:17:43 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:17:43 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:17:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:17:43 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d1f173ed53a7f30c180c48ff89534eb18a59cacbcbb883950de4775f2649dbe`  
		Last Modified: Wed, 16 Dec 2026 02:17:47 GMT  
		Size: 7.5 MB (7477458 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b68198f1bda1cba47454e7f312ca8439f598cf92b67439fe615d76d6a15324fb`  
		Last Modified: Wed, 16 Dec 2026 02:17:47 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60d769941b91155d8a3132ff912afe450e9b4fbaead144caec2f145161a1c6b4`  
		Last Modified: Wed, 16 Dec 2026 02:17:47 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:8b974aa123741c4c208a48927c69999bcb963c9e99b0a125884b3d6e8e3c880e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.3 KB (14289 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cd80e3a848f9a86bab8a61f47d19eecad591e59a731ab60a8b9c8f73ba2812aa`

```dockerfile
```

-	Layers:
	-	`sha256:e5020b296dd811dbc0a6e0d1c0561e27c1a395ef1fe678b24057cadf5581066c`  
		Last Modified: Wed, 16 Dec 2026 02:17:47 GMT  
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
$ docker pull nats@sha256:16a4d20910d35e919d3b6c523d9a3f763d403a4a07b561a524457f59a23e596a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.2 MB (11243183 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:554e72cb185bcf4367a1d45bd40096f41b263de242279052a30b3cb9258db2dd`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:11:35 GMT
ENV NATS_SERVER=2.14.11
# Wed, 16 Dec 2026 02:11:35 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Wed, 16 Dec 2026 02:11:35 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:11:35 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:11:35 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:11:35 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:11:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:11:35 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7dd777af2d1e72aff3f920ab9f372a766cfaa64644841d90c6c61d62fc10731a`  
		Last Modified: Wed, 16 Dec 2026 02:11:40 GMT  
		Size: 7.0 MB (7033003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:833989e3bd6c752749a9e70597e9cb4c75f55a53be5e6eb2c40b710d033d91a6`  
		Last Modified: Wed, 16 Dec 2026 02:11:40 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a80e19f0324ebebe0d2830f3268f4338e861e1f58a87d1614965ce6d963b9ec`  
		Last Modified: Wed, 16 Dec 2026 02:11:40 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:e67d9fd7d826040765348362d0a824376cdf823675ba61225b09c99dc6ea9740
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.3 KB (14313 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c7cdd58f9847bdf9237d4459739667048be445cedd4f09402644de200360d7e`

```dockerfile
```

-	Layers:
	-	`sha256:e63364f75e6dd00f8025c8a6ccc8608f3783b3c75d216e59b42fc9f7c3e2197a`  
		Last Modified: Wed, 16 Dec 2026 02:11:40 GMT  
		Size: 14.3 KB (14313 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14-alpine3.25` - linux; ppc64le

```console
$ docker pull nats@sha256:37d0f87ecda9275a8e5c4f257766021160715c0e187d0e5cc0838da692a2d528
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.9 MB (10942945 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:74e1e7d51b84810703bc95600c15db7da1c6e41e21c2a86e9af35de6f7283576`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:32:00 GMT
ENV NATS_SERVER=2.14.11
# Wed, 16 Dec 2026 02:32:00 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Wed, 16 Dec 2026 02:32:00 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:32:02 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:32:03 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:32:03 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:32:03 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:32:03 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:7d45215827e4f54f84a7b15819e1a0c24cf6f91b8a64460e75da22a804d96ed4`  
		Last Modified: Wed, 16 Dec 2026 01:26:47 GMT  
		Size: 3.8 MB (3838581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:043475901a028d30050f832cfcdc9f1723de5014adc7880b8088da76479b5ebd`  
		Last Modified: Wed, 16 Dec 2026 02:32:09 GMT  
		Size: 7.1 MB (7103396 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c2e1b2d9d14513926471f37c094c510b7a94526f91d62e08cf0e1f131ab4cb4`  
		Last Modified: Wed, 16 Dec 2026 02:32:09 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f7bbf20e4d85d986ffb1afd77c0bb069c3934276094511d294f0fce6788d138`  
		Last Modified: Wed, 16 Dec 2026 02:32:09 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:d314efbbb3a6c4b049298ccfd7b3796e561c812a82e92b42139331997ce02cd8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.3 KB (14253 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9707f21c4cc55093ca5c3d461bae7ea0c7a08de18107d3b4a8ea9f77b60d4293`

```dockerfile
```

-	Layers:
	-	`sha256:77b5fe7a45451d2732f3a03f432922a48c848b677c2052557b4977aa671f5fb2`  
		Last Modified: Wed, 16 Dec 2026 02:32:09 GMT  
		Size: 14.3 KB (14253 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14-alpine3.25` - linux; s390x

```console
$ docker pull nats@sha256:5f4554b07f76e5544371718e06a7854f1b060276d404dd548f24498707fd3905
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.3 MB (11253292 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:77de44268daea65590061491791c552fcf60027f41f234f922a150c8ef24a401`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:23:26 GMT
ENV NATS_SERVER=2.14.11
# Wed, 16 Dec 2026 03:23:26 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Wed, 16 Dec 2026 03:23:26 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 03:23:26 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:23:26 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 03:23:26 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:23:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 03:23:26 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61d62c0c15c395185daa1bd75b7fa388be0b973e7bdeb03a85a83fda715dabbe`  
		Last Modified: Wed, 16 Dec 2026 03:23:34 GMT  
		Size: 7.5 MB (7519278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df792e0fcc5345edb8c814ff430b1072b47da3930f3405ae6fb8da5a122f7cba`  
		Last Modified: Wed, 16 Dec 2026 03:23:34 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d1fcd4755b516a68f8076e0448c707a9dab1c464b0aa7146ca5c47f3095742d`  
		Last Modified: Wed, 16 Dec 2026 03:23:34 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:1bbae10de01b61af3b4f0a22430d95c2e5ec572f95cbbfdcfeef5c53d9f57966
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.2 KB (14209 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:730cafd55c0f3fc11a102c0cf383ec35b0f265db9916534714c967a4f71f9272`

```dockerfile
```

-	Layers:
	-	`sha256:a546a2487ed88c093d73f53d3df4b9b521ba88736828093b39bd8ee1afec361e`  
		Last Modified: Wed, 16 Dec 2026 03:23:33 GMT  
		Size: 14.2 KB (14209 bytes)  
		MIME: application/vnd.in-toto+json

## `nats:2.14-linux`

```console
$ docker pull nats@sha256:c24307ca30cf14ac801ac53c8dbc9bf350da5fd7a4f07444dc4ed6a6912dbfc6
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
$ docker pull nats@sha256:c1c43d59eb0890eb982c72850745171055d09391e64318d57a69fc814e9d8230
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7307773 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:04e8f91bdb772495756152a80b6693820bd0a8006480f32c346175a644027f36`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:15:17 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:15:17 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:15:17 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:15:17 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:15:17 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:15:17 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:49acbc59f4d5cd47bcb5ee4adde7751b180c4997ff20dfbcc156a5b91ef0f7e5`  
		Last Modified: Tue, 15 Dec 2026 14:49:27 GMT  
		Size: 7.3 MB (7307263 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3fff42d265df266a85e9e5b4441d79d5a6709eee67293f52b2a17c213e437058`  
		Last Modified: Wed, 16 Dec 2026 03:15:21 GMT  
		Size: 510.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14-linux` - unknown; unknown

```console
$ docker pull nats@sha256:e48d966eb067ad08ee3927a8cf8188ebf44dfae4759491feb037827fe2d7be03
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 KB (8668 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0bb5ecc471a9495b3453b18ef690c667752a6f25a1eb62b06f399dc6735fdf22`

```dockerfile
```

-	Layers:
	-	`sha256:f5fb544ad0045a2c2b2a1fd03515cc79a49af0a87969628c0e1618497357181f`  
		Last Modified: Wed, 16 Dec 2026 03:15:21 GMT  
		Size: 8.7 KB (8668 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14-linux` - linux; arm variant v6

```console
$ docker pull nats@sha256:8dd83c4f8ebf72bf0ee8fc78555f59b44d60a44b128552a01d23474f8f88c919
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7061997 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0e0ba8cc6aa873cf0ce037f82d6ab24885151c2991a153c7f8664ba13b5ec9e2`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:19:25 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:19:25 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:19:25 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:19:25 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:19:25 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:19:25 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:ca628b1d4099762952f53ea6ec93538982af72d24a5979f577354fd7de7ed096`  
		Last Modified: Tue, 15 Dec 2026 14:49:24 GMT  
		Size: 7.1 MB (7061487 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78d7bb839db5285a13beedf9763494f6a862c1321b3f52a1cf91e79c51ae37fd`  
		Last Modified: Wed, 16 Dec 2026 03:19:29 GMT  
		Size: 510.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14-linux` - unknown; unknown

```console
$ docker pull nats@sha256:3909f568139bb588bbf62186a6413ad93ef9fbead0afb48562810a975c244e3a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.8 KB (8750 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d4f0455daa414b2ad12d09a11fe763d2bdcc514dea94aae2147117ce876e8fa2`

```dockerfile
```

-	Layers:
	-	`sha256:229afe51ec6864d8ba687e24d3831c6309aeae0046be6b0d7619568f4a2d4184`  
		Last Modified: Wed, 16 Dec 2026 03:19:29 GMT  
		Size: 8.8 KB (8750 bytes)  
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
$ docker pull nats@sha256:0681df5181afdcbe6636b18da65790e46f948e49331a2d877729f3d779b2abe5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6617438 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:65774b76759133addfc665944d898fa98b754b12209e497f70caadc2fbe441e4`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:43:17 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:43:17 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:43:17 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:43:17 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:43:17 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:43:17 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:5a422b12fb56a76e61e5cd927b4b8ff3d587f8538b71c3469153f1e37433d0cc`  
		Last Modified: Tue, 15 Dec 2026 14:49:24 GMT  
		Size: 6.6 MB (6616930 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b7b5234faa6395377028e38241867d7d1bd24845d7ebc2148a53b5fa9d24b8e`  
		Last Modified: Wed, 16 Dec 2026 03:43:21 GMT  
		Size: 508.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14-linux` - unknown; unknown

```console
$ docker pull nats@sha256:a74720d2d5f39f6566feeb0ed86de3a528891f8ca00bd5d747536151cbcd3cf8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.8 KB (8781 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cb05b1e4773ba7b3d3d4b0b72cca9f0db61192a2b1850fafd017d68b11534c7c`

```dockerfile
```

-	Layers:
	-	`sha256:531b65b2ae019990608cfdb2a1270f7f70e6a35d3916724281048d05331582d1`  
		Last Modified: Wed, 16 Dec 2026 03:43:21 GMT  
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
$ docker pull nats@sha256:c24307ca30cf14ac801ac53c8dbc9bf350da5fd7a4f07444dc4ed6a6912dbfc6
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
$ docker pull nats@sha256:c1c43d59eb0890eb982c72850745171055d09391e64318d57a69fc814e9d8230
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7307773 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:04e8f91bdb772495756152a80b6693820bd0a8006480f32c346175a644027f36`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:15:17 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:15:17 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:15:17 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:15:17 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:15:17 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:15:17 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:49acbc59f4d5cd47bcb5ee4adde7751b180c4997ff20dfbcc156a5b91ef0f7e5`  
		Last Modified: Tue, 15 Dec 2026 14:49:27 GMT  
		Size: 7.3 MB (7307263 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3fff42d265df266a85e9e5b4441d79d5a6709eee67293f52b2a17c213e437058`  
		Last Modified: Wed, 16 Dec 2026 03:15:21 GMT  
		Size: 510.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14-scratch` - unknown; unknown

```console
$ docker pull nats@sha256:e48d966eb067ad08ee3927a8cf8188ebf44dfae4759491feb037827fe2d7be03
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 KB (8668 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0bb5ecc471a9495b3453b18ef690c667752a6f25a1eb62b06f399dc6735fdf22`

```dockerfile
```

-	Layers:
	-	`sha256:f5fb544ad0045a2c2b2a1fd03515cc79a49af0a87969628c0e1618497357181f`  
		Last Modified: Wed, 16 Dec 2026 03:15:21 GMT  
		Size: 8.7 KB (8668 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14-scratch` - linux; arm variant v6

```console
$ docker pull nats@sha256:8dd83c4f8ebf72bf0ee8fc78555f59b44d60a44b128552a01d23474f8f88c919
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7061997 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0e0ba8cc6aa873cf0ce037f82d6ab24885151c2991a153c7f8664ba13b5ec9e2`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:19:25 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:19:25 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:19:25 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:19:25 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:19:25 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:19:25 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:ca628b1d4099762952f53ea6ec93538982af72d24a5979f577354fd7de7ed096`  
		Last Modified: Tue, 15 Dec 2026 14:49:24 GMT  
		Size: 7.1 MB (7061487 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78d7bb839db5285a13beedf9763494f6a862c1321b3f52a1cf91e79c51ae37fd`  
		Last Modified: Wed, 16 Dec 2026 03:19:29 GMT  
		Size: 510.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14-scratch` - unknown; unknown

```console
$ docker pull nats@sha256:3909f568139bb588bbf62186a6413ad93ef9fbead0afb48562810a975c244e3a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.8 KB (8750 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d4f0455daa414b2ad12d09a11fe763d2bdcc514dea94aae2147117ce876e8fa2`

```dockerfile
```

-	Layers:
	-	`sha256:229afe51ec6864d8ba687e24d3831c6309aeae0046be6b0d7619568f4a2d4184`  
		Last Modified: Wed, 16 Dec 2026 03:19:29 GMT  
		Size: 8.8 KB (8750 bytes)  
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
$ docker pull nats@sha256:0681df5181afdcbe6636b18da65790e46f948e49331a2d877729f3d779b2abe5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6617438 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:65774b76759133addfc665944d898fa98b754b12209e497f70caadc2fbe441e4`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:43:17 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:43:17 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:43:17 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:43:17 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:43:17 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:43:17 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:5a422b12fb56a76e61e5cd927b4b8ff3d587f8538b71c3469153f1e37433d0cc`  
		Last Modified: Tue, 15 Dec 2026 14:49:24 GMT  
		Size: 6.6 MB (6616930 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b7b5234faa6395377028e38241867d7d1bd24845d7ebc2148a53b5fa9d24b8e`  
		Last Modified: Wed, 16 Dec 2026 03:43:21 GMT  
		Size: 508.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14-scratch` - unknown; unknown

```console
$ docker pull nats@sha256:a74720d2d5f39f6566feeb0ed86de3a528891f8ca00bd5d747536151cbcd3cf8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.8 KB (8781 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cb05b1e4773ba7b3d3d4b0b72cca9f0db61192a2b1850fafd017d68b11534c7c`

```dockerfile
```

-	Layers:
	-	`sha256:531b65b2ae019990608cfdb2a1270f7f70e6a35d3916724281048d05331582d1`  
		Last Modified: Wed, 16 Dec 2026 03:43:21 GMT  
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
$ docker pull nats@sha256:b27de931e87fa67fd344f981e050332bc636dab6a4245b3db204e586d79dd272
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
$ docker pull nats@sha256:c1c43d59eb0890eb982c72850745171055d09391e64318d57a69fc814e9d8230
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7307773 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:04e8f91bdb772495756152a80b6693820bd0a8006480f32c346175a644027f36`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:15:17 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:15:17 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:15:17 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:15:17 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:15:17 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:15:17 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:49acbc59f4d5cd47bcb5ee4adde7751b180c4997ff20dfbcc156a5b91ef0f7e5`  
		Last Modified: Tue, 15 Dec 2026 14:49:27 GMT  
		Size: 7.3 MB (7307263 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3fff42d265df266a85e9e5b4441d79d5a6709eee67293f52b2a17c213e437058`  
		Last Modified: Wed, 16 Dec 2026 03:15:21 GMT  
		Size: 510.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11` - unknown; unknown

```console
$ docker pull nats@sha256:e48d966eb067ad08ee3927a8cf8188ebf44dfae4759491feb037827fe2d7be03
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 KB (8668 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0bb5ecc471a9495b3453b18ef690c667752a6f25a1eb62b06f399dc6735fdf22`

```dockerfile
```

-	Layers:
	-	`sha256:f5fb544ad0045a2c2b2a1fd03515cc79a49af0a87969628c0e1618497357181f`  
		Last Modified: Wed, 16 Dec 2026 03:15:21 GMT  
		Size: 8.7 KB (8668 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14.11` - linux; arm variant v6

```console
$ docker pull nats@sha256:8dd83c4f8ebf72bf0ee8fc78555f59b44d60a44b128552a01d23474f8f88c919
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7061997 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0e0ba8cc6aa873cf0ce037f82d6ab24885151c2991a153c7f8664ba13b5ec9e2`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:19:25 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:19:25 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:19:25 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:19:25 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:19:25 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:19:25 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:ca628b1d4099762952f53ea6ec93538982af72d24a5979f577354fd7de7ed096`  
		Last Modified: Tue, 15 Dec 2026 14:49:24 GMT  
		Size: 7.1 MB (7061487 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78d7bb839db5285a13beedf9763494f6a862c1321b3f52a1cf91e79c51ae37fd`  
		Last Modified: Wed, 16 Dec 2026 03:19:29 GMT  
		Size: 510.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11` - unknown; unknown

```console
$ docker pull nats@sha256:3909f568139bb588bbf62186a6413ad93ef9fbead0afb48562810a975c244e3a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.8 KB (8750 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d4f0455daa414b2ad12d09a11fe763d2bdcc514dea94aae2147117ce876e8fa2`

```dockerfile
```

-	Layers:
	-	`sha256:229afe51ec6864d8ba687e24d3831c6309aeae0046be6b0d7619568f4a2d4184`  
		Last Modified: Wed, 16 Dec 2026 03:19:29 GMT  
		Size: 8.8 KB (8750 bytes)  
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
$ docker pull nats@sha256:0681df5181afdcbe6636b18da65790e46f948e49331a2d877729f3d779b2abe5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6617438 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:65774b76759133addfc665944d898fa98b754b12209e497f70caadc2fbe441e4`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:43:17 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:43:17 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:43:17 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:43:17 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:43:17 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:43:17 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:5a422b12fb56a76e61e5cd927b4b8ff3d587f8538b71c3469153f1e37433d0cc`  
		Last Modified: Tue, 15 Dec 2026 14:49:24 GMT  
		Size: 6.6 MB (6616930 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b7b5234faa6395377028e38241867d7d1bd24845d7ebc2148a53b5fa9d24b8e`  
		Last Modified: Wed, 16 Dec 2026 03:43:21 GMT  
		Size: 508.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11` - unknown; unknown

```console
$ docker pull nats@sha256:a74720d2d5f39f6566feeb0ed86de3a528891f8ca00bd5d747536151cbcd3cf8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.8 KB (8781 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cb05b1e4773ba7b3d3d4b0b72cca9f0db61192a2b1850fafd017d68b11534c7c`

```dockerfile
```

-	Layers:
	-	`sha256:531b65b2ae019990608cfdb2a1270f7f70e6a35d3916724281048d05331582d1`  
		Last Modified: Wed, 16 Dec 2026 03:43:21 GMT  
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
$ docker pull nats@sha256:a715e29426041666c7111931b67d9949323e2fbd1f940f0b8372561fc4976830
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
$ docker pull nats@sha256:d5498d881ee6b4c7d4189bbb7df19f0ad21ae4708b67f8be6601ceb5f8ca4001
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.6 MB (11595440 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5b5444d16be7d2f8648430db6e01e549f77222a291457059c1b2e8207ab29d2d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:14:24 GMT
ENV NATS_SERVER=2.14.11
# Wed, 16 Dec 2026 02:14:24 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Wed, 16 Dec 2026 02:14:24 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:14:24 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:14:24 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:14:24 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:14:24 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:14:24 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1ed0fc84bcfad41b4424ee8e40e831eb5649e2919b09790fe9bf62f009bdd1a`  
		Last Modified: Wed, 16 Dec 2026 02:14:29 GMT  
		Size: 7.7 MB (7720655 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48d6ddd846a4d208014eb6927b1171a05911fbfa519a1e13ecf0fd91490be1db`  
		Last Modified: Wed, 16 Dec 2026 02:14:29 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0542bd1da50c3898b8eb82a75dc2b681a611cf9a53d2b7897b68a08de6ef6c62`  
		Last Modified: Wed, 16 Dec 2026 02:14:29 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:116114d43ee1d9ef378f750122a408d77c9499c3aa408dbd26e9c0159014fb8f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.2 KB (14209 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a40e515091e06cda654852ff9ec6a64450131d5a8bfb51cac9ed44e7ea292839`

```dockerfile
```

-	Layers:
	-	`sha256:5a753ab05ce67873d91ceab0401f39474868487e5797c534a3e881580b68056a`  
		Last Modified: Wed, 16 Dec 2026 02:14:29 GMT  
		Size: 14.2 KB (14209 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14.11-alpine` - linux; arm variant v6

```console
$ docker pull nats@sha256:a6cc1a21ab7900186d778f93333a1410f7d202f0b2dfcc3d4125548f0ecc94b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.1 MB (11057862 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e13f489037d8ba3aea83ed97ab3e0cb7f24c498ba201aa4f7aea8c94ba77680f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:17:43 GMT
ENV NATS_SERVER=2.14.11
# Wed, 16 Dec 2026 02:17:43 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Wed, 16 Dec 2026 02:17:43 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:17:43 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:17:43 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:17:43 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:17:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:17:43 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d1f173ed53a7f30c180c48ff89534eb18a59cacbcbb883950de4775f2649dbe`  
		Last Modified: Wed, 16 Dec 2026 02:17:47 GMT  
		Size: 7.5 MB (7477458 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b68198f1bda1cba47454e7f312ca8439f598cf92b67439fe615d76d6a15324fb`  
		Last Modified: Wed, 16 Dec 2026 02:17:47 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60d769941b91155d8a3132ff912afe450e9b4fbaead144caec2f145161a1c6b4`  
		Last Modified: Wed, 16 Dec 2026 02:17:47 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:8b974aa123741c4c208a48927c69999bcb963c9e99b0a125884b3d6e8e3c880e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.3 KB (14289 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cd80e3a848f9a86bab8a61f47d19eecad591e59a731ab60a8b9c8f73ba2812aa`

```dockerfile
```

-	Layers:
	-	`sha256:e5020b296dd811dbc0a6e0d1c0561e27c1a395ef1fe678b24057cadf5581066c`  
		Last Modified: Wed, 16 Dec 2026 02:17:47 GMT  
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
$ docker pull nats@sha256:16a4d20910d35e919d3b6c523d9a3f763d403a4a07b561a524457f59a23e596a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.2 MB (11243183 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:554e72cb185bcf4367a1d45bd40096f41b263de242279052a30b3cb9258db2dd`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:11:35 GMT
ENV NATS_SERVER=2.14.11
# Wed, 16 Dec 2026 02:11:35 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Wed, 16 Dec 2026 02:11:35 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:11:35 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:11:35 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:11:35 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:11:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:11:35 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7dd777af2d1e72aff3f920ab9f372a766cfaa64644841d90c6c61d62fc10731a`  
		Last Modified: Wed, 16 Dec 2026 02:11:40 GMT  
		Size: 7.0 MB (7033003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:833989e3bd6c752749a9e70597e9cb4c75f55a53be5e6eb2c40b710d033d91a6`  
		Last Modified: Wed, 16 Dec 2026 02:11:40 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a80e19f0324ebebe0d2830f3268f4338e861e1f58a87d1614965ce6d963b9ec`  
		Last Modified: Wed, 16 Dec 2026 02:11:40 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:e67d9fd7d826040765348362d0a824376cdf823675ba61225b09c99dc6ea9740
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.3 KB (14313 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c7cdd58f9847bdf9237d4459739667048be445cedd4f09402644de200360d7e`

```dockerfile
```

-	Layers:
	-	`sha256:e63364f75e6dd00f8025c8a6ccc8608f3783b3c75d216e59b42fc9f7c3e2197a`  
		Last Modified: Wed, 16 Dec 2026 02:11:40 GMT  
		Size: 14.3 KB (14313 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14.11-alpine` - linux; ppc64le

```console
$ docker pull nats@sha256:37d0f87ecda9275a8e5c4f257766021160715c0e187d0e5cc0838da692a2d528
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.9 MB (10942945 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:74e1e7d51b84810703bc95600c15db7da1c6e41e21c2a86e9af35de6f7283576`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:32:00 GMT
ENV NATS_SERVER=2.14.11
# Wed, 16 Dec 2026 02:32:00 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Wed, 16 Dec 2026 02:32:00 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:32:02 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:32:03 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:32:03 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:32:03 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:32:03 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:7d45215827e4f54f84a7b15819e1a0c24cf6f91b8a64460e75da22a804d96ed4`  
		Last Modified: Wed, 16 Dec 2026 01:26:47 GMT  
		Size: 3.8 MB (3838581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:043475901a028d30050f832cfcdc9f1723de5014adc7880b8088da76479b5ebd`  
		Last Modified: Wed, 16 Dec 2026 02:32:09 GMT  
		Size: 7.1 MB (7103396 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c2e1b2d9d14513926471f37c094c510b7a94526f91d62e08cf0e1f131ab4cb4`  
		Last Modified: Wed, 16 Dec 2026 02:32:09 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f7bbf20e4d85d986ffb1afd77c0bb069c3934276094511d294f0fce6788d138`  
		Last Modified: Wed, 16 Dec 2026 02:32:09 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:d314efbbb3a6c4b049298ccfd7b3796e561c812a82e92b42139331997ce02cd8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.3 KB (14253 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9707f21c4cc55093ca5c3d461bae7ea0c7a08de18107d3b4a8ea9f77b60d4293`

```dockerfile
```

-	Layers:
	-	`sha256:77b5fe7a45451d2732f3a03f432922a48c848b677c2052557b4977aa671f5fb2`  
		Last Modified: Wed, 16 Dec 2026 02:32:09 GMT  
		Size: 14.3 KB (14253 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14.11-alpine` - linux; s390x

```console
$ docker pull nats@sha256:5f4554b07f76e5544371718e06a7854f1b060276d404dd548f24498707fd3905
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.3 MB (11253292 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:77de44268daea65590061491791c552fcf60027f41f234f922a150c8ef24a401`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:23:26 GMT
ENV NATS_SERVER=2.14.11
# Wed, 16 Dec 2026 03:23:26 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Wed, 16 Dec 2026 03:23:26 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 03:23:26 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:23:26 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 03:23:26 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:23:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 03:23:26 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61d62c0c15c395185daa1bd75b7fa388be0b973e7bdeb03a85a83fda715dabbe`  
		Last Modified: Wed, 16 Dec 2026 03:23:34 GMT  
		Size: 7.5 MB (7519278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df792e0fcc5345edb8c814ff430b1072b47da3930f3405ae6fb8da5a122f7cba`  
		Last Modified: Wed, 16 Dec 2026 03:23:34 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d1fcd4755b516a68f8076e0448c707a9dab1c464b0aa7146ca5c47f3095742d`  
		Last Modified: Wed, 16 Dec 2026 03:23:34 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:1bbae10de01b61af3b4f0a22430d95c2e5ec572f95cbbfdcfeef5c53d9f57966
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.2 KB (14209 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:730cafd55c0f3fc11a102c0cf383ec35b0f265db9916534714c967a4f71f9272`

```dockerfile
```

-	Layers:
	-	`sha256:a546a2487ed88c093d73f53d3df4b9b521ba88736828093b39bd8ee1afec361e`  
		Last Modified: Wed, 16 Dec 2026 03:23:33 GMT  
		Size: 14.2 KB (14209 bytes)  
		MIME: application/vnd.in-toto+json

## `nats:2.14.11-alpine3.25`

```console
$ docker pull nats@sha256:a715e29426041666c7111931b67d9949323e2fbd1f940f0b8372561fc4976830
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
$ docker pull nats@sha256:d5498d881ee6b4c7d4189bbb7df19f0ad21ae4708b67f8be6601ceb5f8ca4001
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.6 MB (11595440 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5b5444d16be7d2f8648430db6e01e549f77222a291457059c1b2e8207ab29d2d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:14:24 GMT
ENV NATS_SERVER=2.14.11
# Wed, 16 Dec 2026 02:14:24 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Wed, 16 Dec 2026 02:14:24 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:14:24 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:14:24 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:14:24 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:14:24 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:14:24 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1ed0fc84bcfad41b4424ee8e40e831eb5649e2919b09790fe9bf62f009bdd1a`  
		Last Modified: Wed, 16 Dec 2026 02:14:29 GMT  
		Size: 7.7 MB (7720655 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48d6ddd846a4d208014eb6927b1171a05911fbfa519a1e13ecf0fd91490be1db`  
		Last Modified: Wed, 16 Dec 2026 02:14:29 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0542bd1da50c3898b8eb82a75dc2b681a611cf9a53d2b7897b68a08de6ef6c62`  
		Last Modified: Wed, 16 Dec 2026 02:14:29 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:116114d43ee1d9ef378f750122a408d77c9499c3aa408dbd26e9c0159014fb8f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.2 KB (14209 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a40e515091e06cda654852ff9ec6a64450131d5a8bfb51cac9ed44e7ea292839`

```dockerfile
```

-	Layers:
	-	`sha256:5a753ab05ce67873d91ceab0401f39474868487e5797c534a3e881580b68056a`  
		Last Modified: Wed, 16 Dec 2026 02:14:29 GMT  
		Size: 14.2 KB (14209 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14.11-alpine3.25` - linux; arm variant v6

```console
$ docker pull nats@sha256:a6cc1a21ab7900186d778f93333a1410f7d202f0b2dfcc3d4125548f0ecc94b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.1 MB (11057862 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e13f489037d8ba3aea83ed97ab3e0cb7f24c498ba201aa4f7aea8c94ba77680f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:17:43 GMT
ENV NATS_SERVER=2.14.11
# Wed, 16 Dec 2026 02:17:43 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Wed, 16 Dec 2026 02:17:43 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:17:43 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:17:43 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:17:43 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:17:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:17:43 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d1f173ed53a7f30c180c48ff89534eb18a59cacbcbb883950de4775f2649dbe`  
		Last Modified: Wed, 16 Dec 2026 02:17:47 GMT  
		Size: 7.5 MB (7477458 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b68198f1bda1cba47454e7f312ca8439f598cf92b67439fe615d76d6a15324fb`  
		Last Modified: Wed, 16 Dec 2026 02:17:47 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60d769941b91155d8a3132ff912afe450e9b4fbaead144caec2f145161a1c6b4`  
		Last Modified: Wed, 16 Dec 2026 02:17:47 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:8b974aa123741c4c208a48927c69999bcb963c9e99b0a125884b3d6e8e3c880e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.3 KB (14289 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cd80e3a848f9a86bab8a61f47d19eecad591e59a731ab60a8b9c8f73ba2812aa`

```dockerfile
```

-	Layers:
	-	`sha256:e5020b296dd811dbc0a6e0d1c0561e27c1a395ef1fe678b24057cadf5581066c`  
		Last Modified: Wed, 16 Dec 2026 02:17:47 GMT  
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
$ docker pull nats@sha256:16a4d20910d35e919d3b6c523d9a3f763d403a4a07b561a524457f59a23e596a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.2 MB (11243183 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:554e72cb185bcf4367a1d45bd40096f41b263de242279052a30b3cb9258db2dd`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:11:35 GMT
ENV NATS_SERVER=2.14.11
# Wed, 16 Dec 2026 02:11:35 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Wed, 16 Dec 2026 02:11:35 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:11:35 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:11:35 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:11:35 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:11:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:11:35 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7dd777af2d1e72aff3f920ab9f372a766cfaa64644841d90c6c61d62fc10731a`  
		Last Modified: Wed, 16 Dec 2026 02:11:40 GMT  
		Size: 7.0 MB (7033003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:833989e3bd6c752749a9e70597e9cb4c75f55a53be5e6eb2c40b710d033d91a6`  
		Last Modified: Wed, 16 Dec 2026 02:11:40 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a80e19f0324ebebe0d2830f3268f4338e861e1f58a87d1614965ce6d963b9ec`  
		Last Modified: Wed, 16 Dec 2026 02:11:40 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:e67d9fd7d826040765348362d0a824376cdf823675ba61225b09c99dc6ea9740
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.3 KB (14313 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c7cdd58f9847bdf9237d4459739667048be445cedd4f09402644de200360d7e`

```dockerfile
```

-	Layers:
	-	`sha256:e63364f75e6dd00f8025c8a6ccc8608f3783b3c75d216e59b42fc9f7c3e2197a`  
		Last Modified: Wed, 16 Dec 2026 02:11:40 GMT  
		Size: 14.3 KB (14313 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14.11-alpine3.25` - linux; ppc64le

```console
$ docker pull nats@sha256:37d0f87ecda9275a8e5c4f257766021160715c0e187d0e5cc0838da692a2d528
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.9 MB (10942945 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:74e1e7d51b84810703bc95600c15db7da1c6e41e21c2a86e9af35de6f7283576`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:32:00 GMT
ENV NATS_SERVER=2.14.11
# Wed, 16 Dec 2026 02:32:00 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Wed, 16 Dec 2026 02:32:00 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:32:02 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:32:03 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:32:03 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:32:03 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:32:03 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:7d45215827e4f54f84a7b15819e1a0c24cf6f91b8a64460e75da22a804d96ed4`  
		Last Modified: Wed, 16 Dec 2026 01:26:47 GMT  
		Size: 3.8 MB (3838581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:043475901a028d30050f832cfcdc9f1723de5014adc7880b8088da76479b5ebd`  
		Last Modified: Wed, 16 Dec 2026 02:32:09 GMT  
		Size: 7.1 MB (7103396 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c2e1b2d9d14513926471f37c094c510b7a94526f91d62e08cf0e1f131ab4cb4`  
		Last Modified: Wed, 16 Dec 2026 02:32:09 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f7bbf20e4d85d986ffb1afd77c0bb069c3934276094511d294f0fce6788d138`  
		Last Modified: Wed, 16 Dec 2026 02:32:09 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:d314efbbb3a6c4b049298ccfd7b3796e561c812a82e92b42139331997ce02cd8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.3 KB (14253 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9707f21c4cc55093ca5c3d461bae7ea0c7a08de18107d3b4a8ea9f77b60d4293`

```dockerfile
```

-	Layers:
	-	`sha256:77b5fe7a45451d2732f3a03f432922a48c848b677c2052557b4977aa671f5fb2`  
		Last Modified: Wed, 16 Dec 2026 02:32:09 GMT  
		Size: 14.3 KB (14253 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14.11-alpine3.25` - linux; s390x

```console
$ docker pull nats@sha256:5f4554b07f76e5544371718e06a7854f1b060276d404dd548f24498707fd3905
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.3 MB (11253292 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:77de44268daea65590061491791c552fcf60027f41f234f922a150c8ef24a401`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:23:26 GMT
ENV NATS_SERVER=2.14.11
# Wed, 16 Dec 2026 03:23:26 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.14.11
# Wed, 16 Dec 2026 03:23:26 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='c85b76fab00e8b11471bfed1ad4456ad049977154078ffa7fb6d2c3fb9fe9087' ;;     armhf) natsArch='arm6'; sha256='9a3f8ce69486d7bcfb5c686382e3c9264b6854dc66a365813ec0acbcda0f5e84' ;;     armv7) natsArch='arm7'; sha256='2f83a902e7710bdc31359c5d948c7644a7bbdf612e0bc726f180b20c35b0e611' ;;     x86_64) natsArch='amd64'; sha256='8f3a687c2bce0c5fb24755ed8ba2538dce7ac55b8d2076749da2660599abe883' ;;     x86) natsArch='386'; sha256='ce11d8c004c4ff1708925deef46c26a02ca110bd514431a4c040d6f84f7482ec' ;;     s390x) natsArch='s390x'; sha256='c7cc0112aa7ca1f09d8613cab74a216458c82c80bb6a26163efaf40343682de4' ;;     ppc64le) natsArch='ppc64le'; sha256='3f37147c8f72b77ca803c03b5c4a5bb0adf92f2329404f04b0161bb7da0249eb' ;;     loong64) natsArch='loong64'; sha256='c251283b8a0660f18b10959086adef67dfd0daa4f7643e785467d29aea923c00' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 03:23:26 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:23:26 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 03:23:26 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:23:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 03:23:26 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61d62c0c15c395185daa1bd75b7fa388be0b973e7bdeb03a85a83fda715dabbe`  
		Last Modified: Wed, 16 Dec 2026 03:23:34 GMT  
		Size: 7.5 MB (7519278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df792e0fcc5345edb8c814ff430b1072b47da3930f3405ae6fb8da5a122f7cba`  
		Last Modified: Wed, 16 Dec 2026 03:23:34 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d1fcd4755b516a68f8076e0448c707a9dab1c464b0aa7146ca5c47f3095742d`  
		Last Modified: Wed, 16 Dec 2026 03:23:34 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:1bbae10de01b61af3b4f0a22430d95c2e5ec572f95cbbfdcfeef5c53d9f57966
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.2 KB (14209 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:730cafd55c0f3fc11a102c0cf383ec35b0f265db9916534714c967a4f71f9272`

```dockerfile
```

-	Layers:
	-	`sha256:a546a2487ed88c093d73f53d3df4b9b521ba88736828093b39bd8ee1afec361e`  
		Last Modified: Wed, 16 Dec 2026 03:23:33 GMT  
		Size: 14.2 KB (14209 bytes)  
		MIME: application/vnd.in-toto+json

## `nats:2.14.11-linux`

```console
$ docker pull nats@sha256:c24307ca30cf14ac801ac53c8dbc9bf350da5fd7a4f07444dc4ed6a6912dbfc6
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
$ docker pull nats@sha256:c1c43d59eb0890eb982c72850745171055d09391e64318d57a69fc814e9d8230
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7307773 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:04e8f91bdb772495756152a80b6693820bd0a8006480f32c346175a644027f36`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:15:17 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:15:17 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:15:17 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:15:17 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:15:17 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:15:17 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:49acbc59f4d5cd47bcb5ee4adde7751b180c4997ff20dfbcc156a5b91ef0f7e5`  
		Last Modified: Tue, 15 Dec 2026 14:49:27 GMT  
		Size: 7.3 MB (7307263 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3fff42d265df266a85e9e5b4441d79d5a6709eee67293f52b2a17c213e437058`  
		Last Modified: Wed, 16 Dec 2026 03:15:21 GMT  
		Size: 510.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11-linux` - unknown; unknown

```console
$ docker pull nats@sha256:e48d966eb067ad08ee3927a8cf8188ebf44dfae4759491feb037827fe2d7be03
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 KB (8668 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0bb5ecc471a9495b3453b18ef690c667752a6f25a1eb62b06f399dc6735fdf22`

```dockerfile
```

-	Layers:
	-	`sha256:f5fb544ad0045a2c2b2a1fd03515cc79a49af0a87969628c0e1618497357181f`  
		Last Modified: Wed, 16 Dec 2026 03:15:21 GMT  
		Size: 8.7 KB (8668 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14.11-linux` - linux; arm variant v6

```console
$ docker pull nats@sha256:8dd83c4f8ebf72bf0ee8fc78555f59b44d60a44b128552a01d23474f8f88c919
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7061997 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0e0ba8cc6aa873cf0ce037f82d6ab24885151c2991a153c7f8664ba13b5ec9e2`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:19:25 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:19:25 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:19:25 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:19:25 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:19:25 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:19:25 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:ca628b1d4099762952f53ea6ec93538982af72d24a5979f577354fd7de7ed096`  
		Last Modified: Tue, 15 Dec 2026 14:49:24 GMT  
		Size: 7.1 MB (7061487 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78d7bb839db5285a13beedf9763494f6a862c1321b3f52a1cf91e79c51ae37fd`  
		Last Modified: Wed, 16 Dec 2026 03:19:29 GMT  
		Size: 510.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11-linux` - unknown; unknown

```console
$ docker pull nats@sha256:3909f568139bb588bbf62186a6413ad93ef9fbead0afb48562810a975c244e3a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.8 KB (8750 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d4f0455daa414b2ad12d09a11fe763d2bdcc514dea94aae2147117ce876e8fa2`

```dockerfile
```

-	Layers:
	-	`sha256:229afe51ec6864d8ba687e24d3831c6309aeae0046be6b0d7619568f4a2d4184`  
		Last Modified: Wed, 16 Dec 2026 03:19:29 GMT  
		Size: 8.8 KB (8750 bytes)  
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
$ docker pull nats@sha256:0681df5181afdcbe6636b18da65790e46f948e49331a2d877729f3d779b2abe5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6617438 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:65774b76759133addfc665944d898fa98b754b12209e497f70caadc2fbe441e4`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:43:17 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:43:17 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:43:17 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:43:17 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:43:17 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:43:17 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:5a422b12fb56a76e61e5cd927b4b8ff3d587f8538b71c3469153f1e37433d0cc`  
		Last Modified: Tue, 15 Dec 2026 14:49:24 GMT  
		Size: 6.6 MB (6616930 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b7b5234faa6395377028e38241867d7d1bd24845d7ebc2148a53b5fa9d24b8e`  
		Last Modified: Wed, 16 Dec 2026 03:43:21 GMT  
		Size: 508.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11-linux` - unknown; unknown

```console
$ docker pull nats@sha256:a74720d2d5f39f6566feeb0ed86de3a528891f8ca00bd5d747536151cbcd3cf8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.8 KB (8781 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cb05b1e4773ba7b3d3d4b0b72cca9f0db61192a2b1850fafd017d68b11534c7c`

```dockerfile
```

-	Layers:
	-	`sha256:531b65b2ae019990608cfdb2a1270f7f70e6a35d3916724281048d05331582d1`  
		Last Modified: Wed, 16 Dec 2026 03:43:21 GMT  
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
$ docker pull nats@sha256:c24307ca30cf14ac801ac53c8dbc9bf350da5fd7a4f07444dc4ed6a6912dbfc6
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
$ docker pull nats@sha256:c1c43d59eb0890eb982c72850745171055d09391e64318d57a69fc814e9d8230
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7307773 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:04e8f91bdb772495756152a80b6693820bd0a8006480f32c346175a644027f36`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:15:17 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:15:17 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:15:17 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:15:17 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:15:17 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:15:17 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:49acbc59f4d5cd47bcb5ee4adde7751b180c4997ff20dfbcc156a5b91ef0f7e5`  
		Last Modified: Tue, 15 Dec 2026 14:49:27 GMT  
		Size: 7.3 MB (7307263 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3fff42d265df266a85e9e5b4441d79d5a6709eee67293f52b2a17c213e437058`  
		Last Modified: Wed, 16 Dec 2026 03:15:21 GMT  
		Size: 510.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11-scratch` - unknown; unknown

```console
$ docker pull nats@sha256:e48d966eb067ad08ee3927a8cf8188ebf44dfae4759491feb037827fe2d7be03
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 KB (8668 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0bb5ecc471a9495b3453b18ef690c667752a6f25a1eb62b06f399dc6735fdf22`

```dockerfile
```

-	Layers:
	-	`sha256:f5fb544ad0045a2c2b2a1fd03515cc79a49af0a87969628c0e1618497357181f`  
		Last Modified: Wed, 16 Dec 2026 03:15:21 GMT  
		Size: 8.7 KB (8668 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.14.11-scratch` - linux; arm variant v6

```console
$ docker pull nats@sha256:8dd83c4f8ebf72bf0ee8fc78555f59b44d60a44b128552a01d23474f8f88c919
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7061997 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0e0ba8cc6aa873cf0ce037f82d6ab24885151c2991a153c7f8664ba13b5ec9e2`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:19:25 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:19:25 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:19:25 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:19:25 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:19:25 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:19:25 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:ca628b1d4099762952f53ea6ec93538982af72d24a5979f577354fd7de7ed096`  
		Last Modified: Tue, 15 Dec 2026 14:49:24 GMT  
		Size: 7.1 MB (7061487 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78d7bb839db5285a13beedf9763494f6a862c1321b3f52a1cf91e79c51ae37fd`  
		Last Modified: Wed, 16 Dec 2026 03:19:29 GMT  
		Size: 510.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11-scratch` - unknown; unknown

```console
$ docker pull nats@sha256:3909f568139bb588bbf62186a6413ad93ef9fbead0afb48562810a975c244e3a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.8 KB (8750 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d4f0455daa414b2ad12d09a11fe763d2bdcc514dea94aae2147117ce876e8fa2`

```dockerfile
```

-	Layers:
	-	`sha256:229afe51ec6864d8ba687e24d3831c6309aeae0046be6b0d7619568f4a2d4184`  
		Last Modified: Wed, 16 Dec 2026 03:19:29 GMT  
		Size: 8.8 KB (8750 bytes)  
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
$ docker pull nats@sha256:0681df5181afdcbe6636b18da65790e46f948e49331a2d877729f3d779b2abe5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6617438 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:65774b76759133addfc665944d898fa98b754b12209e497f70caadc2fbe441e4`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:43:17 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:43:17 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:43:17 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:43:17 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:43:17 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:43:17 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:5a422b12fb56a76e61e5cd927b4b8ff3d587f8538b71c3469153f1e37433d0cc`  
		Last Modified: Tue, 15 Dec 2026 14:49:24 GMT  
		Size: 6.6 MB (6616930 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b7b5234faa6395377028e38241867d7d1bd24845d7ebc2148a53b5fa9d24b8e`  
		Last Modified: Wed, 16 Dec 2026 03:43:21 GMT  
		Size: 508.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.14.11-scratch` - unknown; unknown

```console
$ docker pull nats@sha256:a74720d2d5f39f6566feeb0ed86de3a528891f8ca00bd5d747536151cbcd3cf8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.8 KB (8781 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cb05b1e4773ba7b3d3d4b0b72cca9f0db61192a2b1850fafd017d68b11534c7c`

```dockerfile
```

-	Layers:
	-	`sha256:531b65b2ae019990608cfdb2a1270f7f70e6a35d3916724281048d05331582d1`  
		Last Modified: Wed, 16 Dec 2026 03:43:21 GMT  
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
$ docker pull nats@sha256:b0b920f86439536bfa92b67c2b89fa126ab4db2650a24ebd9e5316a04f601ac8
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
$ docker pull nats@sha256:74b80b793c2acfae6f1ed78f352cb3dc309317a2d38401e5ee2b5193f6c44a50
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.6 MB (7590472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:13bed402c78bfa2e9025990850a7716fe322844989acf26e16621d401f3e76a0`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:15:15 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:15:15 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:15:15 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:15:15 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:15:15 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:15:15 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:1952f4c60b67342921bff10e35e3690f310bde84a55f7ab2c67bfcdf2f9e6c66`  
		Last Modified: Tue, 15 Dec 2026 14:49:35 GMT  
		Size: 7.6 MB (7589964 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af0778fdd26b675c4685cd29f9e93224bd4a1d271b1e2bb62392e9bac8af6e80`  
		Last Modified: Wed, 16 Dec 2026 03:15:19 GMT  
		Size: 508.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15` - unknown; unknown

```console
$ docker pull nats@sha256:af5e5c1cb6ade696f6d0d58f070b41cecb7313a64cf5551d4bf68b14fc7170ab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.4 KB (10422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9187e20e03f603ddcf837b1548c0354b10b82ef0c5990a7bcd4c564cde9d90a`

```dockerfile
```

-	Layers:
	-	`sha256:9edcded411f94ad53851588c4116d0900c31542b07bde555fd9926a236bd153e`  
		Last Modified: Wed, 16 Dec 2026 03:15:19 GMT  
		Size: 10.4 KB (10422 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.15` - linux; arm variant v6

```console
$ docker pull nats@sha256:f927117b4a1a26bc68444ddbae306ca83a4ee4809aa02240b068baebb8ab91ef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7328324 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9041884a689f23e72cfdb7e3d01c2ead8a99b1f2cdfeab6153edca29f8cf2d0e`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:19:22 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:19:22 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:19:22 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:19:22 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:19:22 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:19:22 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:233c0d3510231d7c1cb4badd6f895b116cae492ea3246869d1c891d0840a9010`  
		Last Modified: Tue, 15 Dec 2026 14:49:31 GMT  
		Size: 7.3 MB (7327815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5edc677b317191f3b60ab64fec17c14c2910673883b4949b73a4a8e0d832dabc`  
		Last Modified: Wed, 16 Dec 2026 03:19:26 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15` - unknown; unknown

```console
$ docker pull nats@sha256:522aadacbb68889b4b12b3e8b5299bbb4f6f854c56427ef5cea7e95cb26ab9fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 KB (10553 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:996fe2d566e38b559eb2ff4dbd508f55a02479718ab4d5351baeae82cee1ea8e`

```dockerfile
```

-	Layers:
	-	`sha256:705e34a7e68bd23598a4d7078a51fe687d22b51cd838923eb288be60f84fd368`  
		Last Modified: Wed, 16 Dec 2026 03:19:26 GMT  
		Size: 10.6 KB (10553 bytes)  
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
$ docker pull nats@sha256:9c78ea5975570023624596399c5e9ba31ac4eba131118cd0b003fcd08239ed71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.9 MB (6873818 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6845ab591e38122e9a5635b0957c75f372e4e9152490d234efb916ac2e34d6e4`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:43:06 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:43:06 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:43:06 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:43:06 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:43:06 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:43:06 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:cf9fc4116480c0d1410d54a5eaba94e44f0e819276310086b3904472d50c467a`  
		Last Modified: Tue, 15 Dec 2026 14:49:34 GMT  
		Size: 6.9 MB (6873309 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:946eca0b8bc48340295a44bc48bc04d5072a5ec1461099efce91b32470d415ef`  
		Last Modified: Wed, 16 Dec 2026 03:43:10 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15` - unknown; unknown

```console
$ docker pull nats@sha256:67ddd84bb6b14642c1a1f2a6220693f299e22df120ea1ed20383aaf671a89df0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 KB (10607 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2428ea0732ab61b76e433154b259cba40b4f42a7947098326fb9b3ffb22245b8`

```dockerfile
```

-	Layers:
	-	`sha256:3b28446c1802cc493b6085c048e57b58318f6880b4d8c537fd63676a61151089`  
		Last Modified: Wed, 16 Dec 2026 03:43:10 GMT  
		Size: 10.6 KB (10607 bytes)  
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
$ docker pull nats@sha256:9d87459b262d93aded7f4cd00b68e4c7d8e3c86a232d8bde61597affabe62a13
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
$ docker pull nats@sha256:b88c8eef9987be4f8a0f6e0e352959f17672557f6d7dd950f007a9533a75a389
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.9 MB (11879109 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6776d7aefff36cae0316597f7361dc1b16e1e06d8c398083eb7968d90e3fd7fd`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:14:17 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 02:14:17 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 02:14:17 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:14:17 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:14:17 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:14:17 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:14:17 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:14:17 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9e9464aaa2e1b49acb9162ff116199e4c51a74a97a5b1d4fead53442d329d5e`  
		Last Modified: Wed, 16 Dec 2026 02:14:22 GMT  
		Size: 8.0 MB (8004326 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92b03e14d94ff115f674ba7402e4c6b1bc41b426117ae57b788644b7efcc7c8f`  
		Last Modified: Wed, 16 Dec 2026 02:14:22 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85ec4a060faa4bdaf657e9549736964e1f97b047d0c10025a17adb9c4b32d694`  
		Last Modified: Wed, 16 Dec 2026 02:14:22 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:d750f6175713f73b2f0bc5204ed4b436384b31104e19876275a739d9d84486f4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.4 KB (15404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:66a3123d8a8c05bbbab69679977e908f20afc40667503c665f67c33983ced353`

```dockerfile
```

-	Layers:
	-	`sha256:4e6dcec5569da83715d0497e7e835682009b6ed27d5ac96ca934b77847d3c168`  
		Last Modified: Wed, 16 Dec 2026 02:14:22 GMT  
		Size: 15.4 KB (15404 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.15-alpine` - linux; arm variant v6

```console
$ docker pull nats@sha256:7363241cab8dbce0379c5f77dd4aa31f2b1630034fa0c057dae867b656628e80
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.3 MB (11322939 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:70324a678e64e9386a7ae930ed94218a5baedd027cd81e10ffc39fabe46119dc`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:17:39 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 02:17:39 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 02:17:39 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:17:39 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:17:39 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:17:39 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:17:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:17:39 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4aa460bbc8eb6b5d65e266b616c974a9766edb90809e8313e7129db887acfbd3`  
		Last Modified: Wed, 16 Dec 2026 02:17:44 GMT  
		Size: 7.7 MB (7742537 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e67b79cc71e2cd20963d8350a2b64cf9b5a6093782a8576b76d1c156d24b7244`  
		Last Modified: Wed, 16 Dec 2026 02:17:43 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e402bc0c345e1ee4fd15ddb6069cc3805ca2dcb296d173aec387d079ae3c70e`  
		Last Modified: Wed, 16 Dec 2026 02:17:43 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:24db4fc68526b0141f8e87f38ab16900d322482d64386cbe44e7523155a104ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15516 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d66247ca16c8955a2ec74012c4ac10952293e6efcc223c1d1fe926b06483878c`

```dockerfile
```

-	Layers:
	-	`sha256:779849fda4fb6cf813abc5ee894c7805a3256d46bbcfac10c6c2d4155ad0b888`  
		Last Modified: Wed, 16 Dec 2026 02:17:43 GMT  
		Size: 15.5 KB (15516 bytes)  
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
$ docker pull nats@sha256:b2200b0545e271d3f297a3cfbf6b9de23cbe1feecb88fd2675aafad1b61f7ed3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.5 MB (11499803 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:37ab29753b52ea4e91283cd85e926bf44aa85d6d03bd67da750e7b77078aea9d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:14:03 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 02:14:03 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 02:14:03 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:14:03 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:14:03 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:14:03 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:14:03 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:14:03 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20cd207e585a3580fb3af42341e9d7abab95d58aaaf852151351a6380618206c`  
		Last Modified: Wed, 16 Dec 2026 02:14:08 GMT  
		Size: 7.3 MB (7289622 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:63e4a4ce9ae52b150deb913cc527411d1a997b44d690a56ada06a618b07048cc`  
		Last Modified: Wed, 16 Dec 2026 02:14:08 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffc932e0fa75c7bdb2cadf173484212e74f394e326c86d1ce6e278ded3951aa9`  
		Last Modified: Wed, 16 Dec 2026 02:14:08 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:2421236859d4164fe8be7db2ac5df323c6cf0948cee8b2996a69475100e8b9d8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.6 KB (15556 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:91e913f23f9146359e80fd8d3b9b580ea9557d2b413fbea79895a01247244301`

```dockerfile
```

-	Layers:
	-	`sha256:019fc593a1568291156b5785d5569b77e5890f9634810ab5ca357c5193178904`  
		Last Modified: Wed, 16 Dec 2026 02:14:08 GMT  
		Size: 15.6 KB (15556 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.15-alpine` - linux; ppc64le

```console
$ docker pull nats@sha256:fe0abce73cfa53bcdeb792112c758e2a9be6425b6a3db2ccf58a4b202e5c35d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.2 MB (11203189 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac1a18f785cd5c159d4852fa82a47be01c4e077c7b333ac26b9210cbce48fafe`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:31:36 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 02:31:36 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 02:31:36 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:31:36 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:31:37 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:31:37 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:31:37 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:31:37 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:7d45215827e4f54f84a7b15819e1a0c24cf6f91b8a64460e75da22a804d96ed4`  
		Last Modified: Wed, 16 Dec 2026 01:26:47 GMT  
		Size: 3.8 MB (3838581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84087cf37433eaf93bf54bd60941ec5be269e0326a123cc2122b2cecf20bcc59`  
		Last Modified: Wed, 16 Dec 2026 02:31:44 GMT  
		Size: 7.4 MB (7363642 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46e9f07e178247d12339f3019f6b34d486e0f943701c5bcf85f6d98f7a272f09`  
		Last Modified: Wed, 16 Dec 2026 02:31:44 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b607c49c8c093f36831ddd2488b7c902d46e38831c455d3f2291443f62a0232`  
		Last Modified: Wed, 16 Dec 2026 02:31:44 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:ee9ce2825d2c131891f75e20405727bc37c59ec2136e3ba593f6f02f3c039bce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ea4b991b684205bb2dcea2dbd3db7150b256027fbdb7ac52b21fc96fa253c77`

```dockerfile
```

-	Layers:
	-	`sha256:4a9c35e8c2e874b11eaf023f0186eea0b5b41e06528224e16ebc94cba93a7f48`  
		Last Modified: Wed, 16 Dec 2026 02:31:44 GMT  
		Size: 15.5 KB (15472 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.15-alpine` - linux; s390x

```console
$ docker pull nats@sha256:03ebd3a719315e5de3713f90dbfeee603ce40637bd2ca480580373d5adc148a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.5 MB (11529959 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e22bf812b70859b3db05062a3905de738cfcf1b8d90b707aa7f0f2709d8ec8b2`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:23:14 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 03:23:14 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 03:23:14 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 03:23:14 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:23:14 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 03:23:14 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:23:14 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 03:23:14 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bf8a44af7e78af355bcd4e7bf2ad19492d4e72dc31210b0061003565e3542f96`  
		Last Modified: Wed, 16 Dec 2026 03:23:22 GMT  
		Size: 7.8 MB (7795946 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6b8fd11d1e9bf278152f7b861c25126942c7dbff0c338db2b3bfaaa4a546430`  
		Last Modified: Wed, 16 Dec 2026 03:23:22 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72843d7b7087a45828cea9b87e1aded1932bc5000cd1795612df6353d4de8261`  
		Last Modified: Wed, 16 Dec 2026 03:23:22 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:5f87a883f5bb4f89efcc871aa883bff5e8916767ee4cc9647a56ca76a2dc4486
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.4 KB (15404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6eab71614e2bbd7aa0aa55ed91cdcb2361ce59055739a4ee1ed836c9ef0d8a76`

```dockerfile
```

-	Layers:
	-	`sha256:9ce791cccdc622de931a7c1efcbdfe651ad94e4f380ad0c7c796f109c8403d1c`  
		Last Modified: Wed, 16 Dec 2026 03:23:22 GMT  
		Size: 15.4 KB (15404 bytes)  
		MIME: application/vnd.in-toto+json

## `nats:2.15-alpine3.25`

```console
$ docker pull nats@sha256:9d87459b262d93aded7f4cd00b68e4c7d8e3c86a232d8bde61597affabe62a13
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
$ docker pull nats@sha256:b88c8eef9987be4f8a0f6e0e352959f17672557f6d7dd950f007a9533a75a389
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.9 MB (11879109 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6776d7aefff36cae0316597f7361dc1b16e1e06d8c398083eb7968d90e3fd7fd`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:14:17 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 02:14:17 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 02:14:17 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:14:17 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:14:17 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:14:17 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:14:17 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:14:17 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9e9464aaa2e1b49acb9162ff116199e4c51a74a97a5b1d4fead53442d329d5e`  
		Last Modified: Wed, 16 Dec 2026 02:14:22 GMT  
		Size: 8.0 MB (8004326 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92b03e14d94ff115f674ba7402e4c6b1bc41b426117ae57b788644b7efcc7c8f`  
		Last Modified: Wed, 16 Dec 2026 02:14:22 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85ec4a060faa4bdaf657e9549736964e1f97b047d0c10025a17adb9c4b32d694`  
		Last Modified: Wed, 16 Dec 2026 02:14:22 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:d750f6175713f73b2f0bc5204ed4b436384b31104e19876275a739d9d84486f4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.4 KB (15404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:66a3123d8a8c05bbbab69679977e908f20afc40667503c665f67c33983ced353`

```dockerfile
```

-	Layers:
	-	`sha256:4e6dcec5569da83715d0497e7e835682009b6ed27d5ac96ca934b77847d3c168`  
		Last Modified: Wed, 16 Dec 2026 02:14:22 GMT  
		Size: 15.4 KB (15404 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.15-alpine3.25` - linux; arm variant v6

```console
$ docker pull nats@sha256:7363241cab8dbce0379c5f77dd4aa31f2b1630034fa0c057dae867b656628e80
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.3 MB (11322939 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:70324a678e64e9386a7ae930ed94218a5baedd027cd81e10ffc39fabe46119dc`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:17:39 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 02:17:39 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 02:17:39 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:17:39 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:17:39 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:17:39 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:17:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:17:39 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4aa460bbc8eb6b5d65e266b616c974a9766edb90809e8313e7129db887acfbd3`  
		Last Modified: Wed, 16 Dec 2026 02:17:44 GMT  
		Size: 7.7 MB (7742537 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e67b79cc71e2cd20963d8350a2b64cf9b5a6093782a8576b76d1c156d24b7244`  
		Last Modified: Wed, 16 Dec 2026 02:17:43 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e402bc0c345e1ee4fd15ddb6069cc3805ca2dcb296d173aec387d079ae3c70e`  
		Last Modified: Wed, 16 Dec 2026 02:17:43 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:24db4fc68526b0141f8e87f38ab16900d322482d64386cbe44e7523155a104ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15516 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d66247ca16c8955a2ec74012c4ac10952293e6efcc223c1d1fe926b06483878c`

```dockerfile
```

-	Layers:
	-	`sha256:779849fda4fb6cf813abc5ee894c7805a3256d46bbcfac10c6c2d4155ad0b888`  
		Last Modified: Wed, 16 Dec 2026 02:17:43 GMT  
		Size: 15.5 KB (15516 bytes)  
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
$ docker pull nats@sha256:b2200b0545e271d3f297a3cfbf6b9de23cbe1feecb88fd2675aafad1b61f7ed3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.5 MB (11499803 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:37ab29753b52ea4e91283cd85e926bf44aa85d6d03bd67da750e7b77078aea9d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:14:03 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 02:14:03 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 02:14:03 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:14:03 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:14:03 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:14:03 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:14:03 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:14:03 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20cd207e585a3580fb3af42341e9d7abab95d58aaaf852151351a6380618206c`  
		Last Modified: Wed, 16 Dec 2026 02:14:08 GMT  
		Size: 7.3 MB (7289622 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:63e4a4ce9ae52b150deb913cc527411d1a997b44d690a56ada06a618b07048cc`  
		Last Modified: Wed, 16 Dec 2026 02:14:08 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffc932e0fa75c7bdb2cadf173484212e74f394e326c86d1ce6e278ded3951aa9`  
		Last Modified: Wed, 16 Dec 2026 02:14:08 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:2421236859d4164fe8be7db2ac5df323c6cf0948cee8b2996a69475100e8b9d8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.6 KB (15556 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:91e913f23f9146359e80fd8d3b9b580ea9557d2b413fbea79895a01247244301`

```dockerfile
```

-	Layers:
	-	`sha256:019fc593a1568291156b5785d5569b77e5890f9634810ab5ca357c5193178904`  
		Last Modified: Wed, 16 Dec 2026 02:14:08 GMT  
		Size: 15.6 KB (15556 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.15-alpine3.25` - linux; ppc64le

```console
$ docker pull nats@sha256:fe0abce73cfa53bcdeb792112c758e2a9be6425b6a3db2ccf58a4b202e5c35d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.2 MB (11203189 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac1a18f785cd5c159d4852fa82a47be01c4e077c7b333ac26b9210cbce48fafe`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:31:36 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 02:31:36 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 02:31:36 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:31:36 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:31:37 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:31:37 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:31:37 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:31:37 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:7d45215827e4f54f84a7b15819e1a0c24cf6f91b8a64460e75da22a804d96ed4`  
		Last Modified: Wed, 16 Dec 2026 01:26:47 GMT  
		Size: 3.8 MB (3838581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84087cf37433eaf93bf54bd60941ec5be269e0326a123cc2122b2cecf20bcc59`  
		Last Modified: Wed, 16 Dec 2026 02:31:44 GMT  
		Size: 7.4 MB (7363642 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46e9f07e178247d12339f3019f6b34d486e0f943701c5bcf85f6d98f7a272f09`  
		Last Modified: Wed, 16 Dec 2026 02:31:44 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b607c49c8c093f36831ddd2488b7c902d46e38831c455d3f2291443f62a0232`  
		Last Modified: Wed, 16 Dec 2026 02:31:44 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:ee9ce2825d2c131891f75e20405727bc37c59ec2136e3ba593f6f02f3c039bce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ea4b991b684205bb2dcea2dbd3db7150b256027fbdb7ac52b21fc96fa253c77`

```dockerfile
```

-	Layers:
	-	`sha256:4a9c35e8c2e874b11eaf023f0186eea0b5b41e06528224e16ebc94cba93a7f48`  
		Last Modified: Wed, 16 Dec 2026 02:31:44 GMT  
		Size: 15.5 KB (15472 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.15-alpine3.25` - linux; s390x

```console
$ docker pull nats@sha256:03ebd3a719315e5de3713f90dbfeee603ce40637bd2ca480580373d5adc148a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.5 MB (11529959 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e22bf812b70859b3db05062a3905de738cfcf1b8d90b707aa7f0f2709d8ec8b2`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:23:14 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 03:23:14 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 03:23:14 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 03:23:14 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:23:14 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 03:23:14 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:23:14 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 03:23:14 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bf8a44af7e78af355bcd4e7bf2ad19492d4e72dc31210b0061003565e3542f96`  
		Last Modified: Wed, 16 Dec 2026 03:23:22 GMT  
		Size: 7.8 MB (7795946 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6b8fd11d1e9bf278152f7b861c25126942c7dbff0c338db2b3bfaaa4a546430`  
		Last Modified: Wed, 16 Dec 2026 03:23:22 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72843d7b7087a45828cea9b87e1aded1932bc5000cd1795612df6353d4de8261`  
		Last Modified: Wed, 16 Dec 2026 03:23:22 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:5f87a883f5bb4f89efcc871aa883bff5e8916767ee4cc9647a56ca76a2dc4486
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.4 KB (15404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6eab71614e2bbd7aa0aa55ed91cdcb2361ce59055739a4ee1ed836c9ef0d8a76`

```dockerfile
```

-	Layers:
	-	`sha256:9ce791cccdc622de931a7c1efcbdfe651ad94e4f380ad0c7c796f109c8403d1c`  
		Last Modified: Wed, 16 Dec 2026 03:23:22 GMT  
		Size: 15.4 KB (15404 bytes)  
		MIME: application/vnd.in-toto+json

## `nats:2.15-linux`

```console
$ docker pull nats@sha256:c715602927fdaa7a39512818f10463b4f1665f3c569a70390f3eb97fd3381b95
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
$ docker pull nats@sha256:74b80b793c2acfae6f1ed78f352cb3dc309317a2d38401e5ee2b5193f6c44a50
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.6 MB (7590472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:13bed402c78bfa2e9025990850a7716fe322844989acf26e16621d401f3e76a0`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:15:15 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:15:15 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:15:15 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:15:15 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:15:15 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:15:15 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:1952f4c60b67342921bff10e35e3690f310bde84a55f7ab2c67bfcdf2f9e6c66`  
		Last Modified: Tue, 15 Dec 2026 14:49:35 GMT  
		Size: 7.6 MB (7589964 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af0778fdd26b675c4685cd29f9e93224bd4a1d271b1e2bb62392e9bac8af6e80`  
		Last Modified: Wed, 16 Dec 2026 03:15:19 GMT  
		Size: 508.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15-linux` - unknown; unknown

```console
$ docker pull nats@sha256:af5e5c1cb6ade696f6d0d58f070b41cecb7313a64cf5551d4bf68b14fc7170ab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.4 KB (10422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9187e20e03f603ddcf837b1548c0354b10b82ef0c5990a7bcd4c564cde9d90a`

```dockerfile
```

-	Layers:
	-	`sha256:9edcded411f94ad53851588c4116d0900c31542b07bde555fd9926a236bd153e`  
		Last Modified: Wed, 16 Dec 2026 03:15:19 GMT  
		Size: 10.4 KB (10422 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.15-linux` - linux; arm variant v6

```console
$ docker pull nats@sha256:f927117b4a1a26bc68444ddbae306ca83a4ee4809aa02240b068baebb8ab91ef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7328324 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9041884a689f23e72cfdb7e3d01c2ead8a99b1f2cdfeab6153edca29f8cf2d0e`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:19:22 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:19:22 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:19:22 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:19:22 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:19:22 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:19:22 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:233c0d3510231d7c1cb4badd6f895b116cae492ea3246869d1c891d0840a9010`  
		Last Modified: Tue, 15 Dec 2026 14:49:31 GMT  
		Size: 7.3 MB (7327815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5edc677b317191f3b60ab64fec17c14c2910673883b4949b73a4a8e0d832dabc`  
		Last Modified: Wed, 16 Dec 2026 03:19:26 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15-linux` - unknown; unknown

```console
$ docker pull nats@sha256:522aadacbb68889b4b12b3e8b5299bbb4f6f854c56427ef5cea7e95cb26ab9fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 KB (10553 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:996fe2d566e38b559eb2ff4dbd508f55a02479718ab4d5351baeae82cee1ea8e`

```dockerfile
```

-	Layers:
	-	`sha256:705e34a7e68bd23598a4d7078a51fe687d22b51cd838923eb288be60f84fd368`  
		Last Modified: Wed, 16 Dec 2026 03:19:26 GMT  
		Size: 10.6 KB (10553 bytes)  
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
$ docker pull nats@sha256:9c78ea5975570023624596399c5e9ba31ac4eba131118cd0b003fcd08239ed71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.9 MB (6873818 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6845ab591e38122e9a5635b0957c75f372e4e9152490d234efb916ac2e34d6e4`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:43:06 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:43:06 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:43:06 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:43:06 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:43:06 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:43:06 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:cf9fc4116480c0d1410d54a5eaba94e44f0e819276310086b3904472d50c467a`  
		Last Modified: Tue, 15 Dec 2026 14:49:34 GMT  
		Size: 6.9 MB (6873309 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:946eca0b8bc48340295a44bc48bc04d5072a5ec1461099efce91b32470d415ef`  
		Last Modified: Wed, 16 Dec 2026 03:43:10 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15-linux` - unknown; unknown

```console
$ docker pull nats@sha256:67ddd84bb6b14642c1a1f2a6220693f299e22df120ea1ed20383aaf671a89df0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 KB (10607 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2428ea0732ab61b76e433154b259cba40b4f42a7947098326fb9b3ffb22245b8`

```dockerfile
```

-	Layers:
	-	`sha256:3b28446c1802cc493b6085c048e57b58318f6880b4d8c537fd63676a61151089`  
		Last Modified: Wed, 16 Dec 2026 03:43:10 GMT  
		Size: 10.6 KB (10607 bytes)  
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
$ docker pull nats@sha256:c715602927fdaa7a39512818f10463b4f1665f3c569a70390f3eb97fd3381b95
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
$ docker pull nats@sha256:74b80b793c2acfae6f1ed78f352cb3dc309317a2d38401e5ee2b5193f6c44a50
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.6 MB (7590472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:13bed402c78bfa2e9025990850a7716fe322844989acf26e16621d401f3e76a0`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:15:15 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:15:15 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:15:15 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:15:15 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:15:15 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:15:15 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:1952f4c60b67342921bff10e35e3690f310bde84a55f7ab2c67bfcdf2f9e6c66`  
		Last Modified: Tue, 15 Dec 2026 14:49:35 GMT  
		Size: 7.6 MB (7589964 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af0778fdd26b675c4685cd29f9e93224bd4a1d271b1e2bb62392e9bac8af6e80`  
		Last Modified: Wed, 16 Dec 2026 03:15:19 GMT  
		Size: 508.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15-scratch` - unknown; unknown

```console
$ docker pull nats@sha256:af5e5c1cb6ade696f6d0d58f070b41cecb7313a64cf5551d4bf68b14fc7170ab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.4 KB (10422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9187e20e03f603ddcf837b1548c0354b10b82ef0c5990a7bcd4c564cde9d90a`

```dockerfile
```

-	Layers:
	-	`sha256:9edcded411f94ad53851588c4116d0900c31542b07bde555fd9926a236bd153e`  
		Last Modified: Wed, 16 Dec 2026 03:15:19 GMT  
		Size: 10.4 KB (10422 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.15-scratch` - linux; arm variant v6

```console
$ docker pull nats@sha256:f927117b4a1a26bc68444ddbae306ca83a4ee4809aa02240b068baebb8ab91ef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7328324 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9041884a689f23e72cfdb7e3d01c2ead8a99b1f2cdfeab6153edca29f8cf2d0e`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:19:22 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:19:22 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:19:22 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:19:22 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:19:22 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:19:22 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:233c0d3510231d7c1cb4badd6f895b116cae492ea3246869d1c891d0840a9010`  
		Last Modified: Tue, 15 Dec 2026 14:49:31 GMT  
		Size: 7.3 MB (7327815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5edc677b317191f3b60ab64fec17c14c2910673883b4949b73a4a8e0d832dabc`  
		Last Modified: Wed, 16 Dec 2026 03:19:26 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15-scratch` - unknown; unknown

```console
$ docker pull nats@sha256:522aadacbb68889b4b12b3e8b5299bbb4f6f854c56427ef5cea7e95cb26ab9fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 KB (10553 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:996fe2d566e38b559eb2ff4dbd508f55a02479718ab4d5351baeae82cee1ea8e`

```dockerfile
```

-	Layers:
	-	`sha256:705e34a7e68bd23598a4d7078a51fe687d22b51cd838923eb288be60f84fd368`  
		Last Modified: Wed, 16 Dec 2026 03:19:26 GMT  
		Size: 10.6 KB (10553 bytes)  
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
$ docker pull nats@sha256:9c78ea5975570023624596399c5e9ba31ac4eba131118cd0b003fcd08239ed71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.9 MB (6873818 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6845ab591e38122e9a5635b0957c75f372e4e9152490d234efb916ac2e34d6e4`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:43:06 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:43:06 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:43:06 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:43:06 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:43:06 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:43:06 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:cf9fc4116480c0d1410d54a5eaba94e44f0e819276310086b3904472d50c467a`  
		Last Modified: Tue, 15 Dec 2026 14:49:34 GMT  
		Size: 6.9 MB (6873309 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:946eca0b8bc48340295a44bc48bc04d5072a5ec1461099efce91b32470d415ef`  
		Last Modified: Wed, 16 Dec 2026 03:43:10 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15-scratch` - unknown; unknown

```console
$ docker pull nats@sha256:67ddd84bb6b14642c1a1f2a6220693f299e22df120ea1ed20383aaf671a89df0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 KB (10607 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2428ea0732ab61b76e433154b259cba40b4f42a7947098326fb9b3ffb22245b8`

```dockerfile
```

-	Layers:
	-	`sha256:3b28446c1802cc493b6085c048e57b58318f6880b4d8c537fd63676a61151089`  
		Last Modified: Wed, 16 Dec 2026 03:43:10 GMT  
		Size: 10.6 KB (10607 bytes)  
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
$ docker pull nats@sha256:b0b920f86439536bfa92b67c2b89fa126ab4db2650a24ebd9e5316a04f601ac8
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
$ docker pull nats@sha256:74b80b793c2acfae6f1ed78f352cb3dc309317a2d38401e5ee2b5193f6c44a50
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.6 MB (7590472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:13bed402c78bfa2e9025990850a7716fe322844989acf26e16621d401f3e76a0`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:15:15 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:15:15 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:15:15 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:15:15 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:15:15 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:15:15 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:1952f4c60b67342921bff10e35e3690f310bde84a55f7ab2c67bfcdf2f9e6c66`  
		Last Modified: Tue, 15 Dec 2026 14:49:35 GMT  
		Size: 7.6 MB (7589964 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af0778fdd26b675c4685cd29f9e93224bd4a1d271b1e2bb62392e9bac8af6e80`  
		Last Modified: Wed, 16 Dec 2026 03:15:19 GMT  
		Size: 508.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15.4` - unknown; unknown

```console
$ docker pull nats@sha256:af5e5c1cb6ade696f6d0d58f070b41cecb7313a64cf5551d4bf68b14fc7170ab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.4 KB (10422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9187e20e03f603ddcf837b1548c0354b10b82ef0c5990a7bcd4c564cde9d90a`

```dockerfile
```

-	Layers:
	-	`sha256:9edcded411f94ad53851588c4116d0900c31542b07bde555fd9926a236bd153e`  
		Last Modified: Wed, 16 Dec 2026 03:15:19 GMT  
		Size: 10.4 KB (10422 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.15.4` - linux; arm variant v6

```console
$ docker pull nats@sha256:f927117b4a1a26bc68444ddbae306ca83a4ee4809aa02240b068baebb8ab91ef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7328324 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9041884a689f23e72cfdb7e3d01c2ead8a99b1f2cdfeab6153edca29f8cf2d0e`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:19:22 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:19:22 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:19:22 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:19:22 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:19:22 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:19:22 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:233c0d3510231d7c1cb4badd6f895b116cae492ea3246869d1c891d0840a9010`  
		Last Modified: Tue, 15 Dec 2026 14:49:31 GMT  
		Size: 7.3 MB (7327815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5edc677b317191f3b60ab64fec17c14c2910673883b4949b73a4a8e0d832dabc`  
		Last Modified: Wed, 16 Dec 2026 03:19:26 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15.4` - unknown; unknown

```console
$ docker pull nats@sha256:522aadacbb68889b4b12b3e8b5299bbb4f6f854c56427ef5cea7e95cb26ab9fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 KB (10553 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:996fe2d566e38b559eb2ff4dbd508f55a02479718ab4d5351baeae82cee1ea8e`

```dockerfile
```

-	Layers:
	-	`sha256:705e34a7e68bd23598a4d7078a51fe687d22b51cd838923eb288be60f84fd368`  
		Last Modified: Wed, 16 Dec 2026 03:19:26 GMT  
		Size: 10.6 KB (10553 bytes)  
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
$ docker pull nats@sha256:9c78ea5975570023624596399c5e9ba31ac4eba131118cd0b003fcd08239ed71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.9 MB (6873818 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6845ab591e38122e9a5635b0957c75f372e4e9152490d234efb916ac2e34d6e4`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:43:06 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:43:06 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:43:06 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:43:06 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:43:06 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:43:06 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:cf9fc4116480c0d1410d54a5eaba94e44f0e819276310086b3904472d50c467a`  
		Last Modified: Tue, 15 Dec 2026 14:49:34 GMT  
		Size: 6.9 MB (6873309 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:946eca0b8bc48340295a44bc48bc04d5072a5ec1461099efce91b32470d415ef`  
		Last Modified: Wed, 16 Dec 2026 03:43:10 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15.4` - unknown; unknown

```console
$ docker pull nats@sha256:67ddd84bb6b14642c1a1f2a6220693f299e22df120ea1ed20383aaf671a89df0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 KB (10607 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2428ea0732ab61b76e433154b259cba40b4f42a7947098326fb9b3ffb22245b8`

```dockerfile
```

-	Layers:
	-	`sha256:3b28446c1802cc493b6085c048e57b58318f6880b4d8c537fd63676a61151089`  
		Last Modified: Wed, 16 Dec 2026 03:43:10 GMT  
		Size: 10.6 KB (10607 bytes)  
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
$ docker pull nats@sha256:9d87459b262d93aded7f4cd00b68e4c7d8e3c86a232d8bde61597affabe62a13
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
$ docker pull nats@sha256:b88c8eef9987be4f8a0f6e0e352959f17672557f6d7dd950f007a9533a75a389
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.9 MB (11879109 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6776d7aefff36cae0316597f7361dc1b16e1e06d8c398083eb7968d90e3fd7fd`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:14:17 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 02:14:17 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 02:14:17 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:14:17 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:14:17 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:14:17 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:14:17 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:14:17 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9e9464aaa2e1b49acb9162ff116199e4c51a74a97a5b1d4fead53442d329d5e`  
		Last Modified: Wed, 16 Dec 2026 02:14:22 GMT  
		Size: 8.0 MB (8004326 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92b03e14d94ff115f674ba7402e4c6b1bc41b426117ae57b788644b7efcc7c8f`  
		Last Modified: Wed, 16 Dec 2026 02:14:22 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85ec4a060faa4bdaf657e9549736964e1f97b047d0c10025a17adb9c4b32d694`  
		Last Modified: Wed, 16 Dec 2026 02:14:22 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15.4-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:d750f6175713f73b2f0bc5204ed4b436384b31104e19876275a739d9d84486f4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.4 KB (15404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:66a3123d8a8c05bbbab69679977e908f20afc40667503c665f67c33983ced353`

```dockerfile
```

-	Layers:
	-	`sha256:4e6dcec5569da83715d0497e7e835682009b6ed27d5ac96ca934b77847d3c168`  
		Last Modified: Wed, 16 Dec 2026 02:14:22 GMT  
		Size: 15.4 KB (15404 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.15.4-alpine` - linux; arm variant v6

```console
$ docker pull nats@sha256:7363241cab8dbce0379c5f77dd4aa31f2b1630034fa0c057dae867b656628e80
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.3 MB (11322939 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:70324a678e64e9386a7ae930ed94218a5baedd027cd81e10ffc39fabe46119dc`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:17:39 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 02:17:39 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 02:17:39 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:17:39 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:17:39 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:17:39 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:17:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:17:39 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4aa460bbc8eb6b5d65e266b616c974a9766edb90809e8313e7129db887acfbd3`  
		Last Modified: Wed, 16 Dec 2026 02:17:44 GMT  
		Size: 7.7 MB (7742537 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e67b79cc71e2cd20963d8350a2b64cf9b5a6093782a8576b76d1c156d24b7244`  
		Last Modified: Wed, 16 Dec 2026 02:17:43 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e402bc0c345e1ee4fd15ddb6069cc3805ca2dcb296d173aec387d079ae3c70e`  
		Last Modified: Wed, 16 Dec 2026 02:17:43 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15.4-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:24db4fc68526b0141f8e87f38ab16900d322482d64386cbe44e7523155a104ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15516 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d66247ca16c8955a2ec74012c4ac10952293e6efcc223c1d1fe926b06483878c`

```dockerfile
```

-	Layers:
	-	`sha256:779849fda4fb6cf813abc5ee894c7805a3256d46bbcfac10c6c2d4155ad0b888`  
		Last Modified: Wed, 16 Dec 2026 02:17:43 GMT  
		Size: 15.5 KB (15516 bytes)  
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
$ docker pull nats@sha256:b2200b0545e271d3f297a3cfbf6b9de23cbe1feecb88fd2675aafad1b61f7ed3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.5 MB (11499803 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:37ab29753b52ea4e91283cd85e926bf44aa85d6d03bd67da750e7b77078aea9d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:14:03 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 02:14:03 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 02:14:03 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:14:03 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:14:03 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:14:03 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:14:03 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:14:03 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20cd207e585a3580fb3af42341e9d7abab95d58aaaf852151351a6380618206c`  
		Last Modified: Wed, 16 Dec 2026 02:14:08 GMT  
		Size: 7.3 MB (7289622 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:63e4a4ce9ae52b150deb913cc527411d1a997b44d690a56ada06a618b07048cc`  
		Last Modified: Wed, 16 Dec 2026 02:14:08 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffc932e0fa75c7bdb2cadf173484212e74f394e326c86d1ce6e278ded3951aa9`  
		Last Modified: Wed, 16 Dec 2026 02:14:08 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15.4-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:2421236859d4164fe8be7db2ac5df323c6cf0948cee8b2996a69475100e8b9d8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.6 KB (15556 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:91e913f23f9146359e80fd8d3b9b580ea9557d2b413fbea79895a01247244301`

```dockerfile
```

-	Layers:
	-	`sha256:019fc593a1568291156b5785d5569b77e5890f9634810ab5ca357c5193178904`  
		Last Modified: Wed, 16 Dec 2026 02:14:08 GMT  
		Size: 15.6 KB (15556 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.15.4-alpine` - linux; ppc64le

```console
$ docker pull nats@sha256:fe0abce73cfa53bcdeb792112c758e2a9be6425b6a3db2ccf58a4b202e5c35d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.2 MB (11203189 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac1a18f785cd5c159d4852fa82a47be01c4e077c7b333ac26b9210cbce48fafe`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:31:36 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 02:31:36 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 02:31:36 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:31:36 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:31:37 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:31:37 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:31:37 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:31:37 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:7d45215827e4f54f84a7b15819e1a0c24cf6f91b8a64460e75da22a804d96ed4`  
		Last Modified: Wed, 16 Dec 2026 01:26:47 GMT  
		Size: 3.8 MB (3838581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84087cf37433eaf93bf54bd60941ec5be269e0326a123cc2122b2cecf20bcc59`  
		Last Modified: Wed, 16 Dec 2026 02:31:44 GMT  
		Size: 7.4 MB (7363642 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46e9f07e178247d12339f3019f6b34d486e0f943701c5bcf85f6d98f7a272f09`  
		Last Modified: Wed, 16 Dec 2026 02:31:44 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b607c49c8c093f36831ddd2488b7c902d46e38831c455d3f2291443f62a0232`  
		Last Modified: Wed, 16 Dec 2026 02:31:44 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15.4-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:ee9ce2825d2c131891f75e20405727bc37c59ec2136e3ba593f6f02f3c039bce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ea4b991b684205bb2dcea2dbd3db7150b256027fbdb7ac52b21fc96fa253c77`

```dockerfile
```

-	Layers:
	-	`sha256:4a9c35e8c2e874b11eaf023f0186eea0b5b41e06528224e16ebc94cba93a7f48`  
		Last Modified: Wed, 16 Dec 2026 02:31:44 GMT  
		Size: 15.5 KB (15472 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.15.4-alpine` - linux; s390x

```console
$ docker pull nats@sha256:03ebd3a719315e5de3713f90dbfeee603ce40637bd2ca480580373d5adc148a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.5 MB (11529959 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e22bf812b70859b3db05062a3905de738cfcf1b8d90b707aa7f0f2709d8ec8b2`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:23:14 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 03:23:14 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 03:23:14 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 03:23:14 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:23:14 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 03:23:14 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:23:14 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 03:23:14 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bf8a44af7e78af355bcd4e7bf2ad19492d4e72dc31210b0061003565e3542f96`  
		Last Modified: Wed, 16 Dec 2026 03:23:22 GMT  
		Size: 7.8 MB (7795946 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6b8fd11d1e9bf278152f7b861c25126942c7dbff0c338db2b3bfaaa4a546430`  
		Last Modified: Wed, 16 Dec 2026 03:23:22 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72843d7b7087a45828cea9b87e1aded1932bc5000cd1795612df6353d4de8261`  
		Last Modified: Wed, 16 Dec 2026 03:23:22 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15.4-alpine` - unknown; unknown

```console
$ docker pull nats@sha256:5f87a883f5bb4f89efcc871aa883bff5e8916767ee4cc9647a56ca76a2dc4486
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.4 KB (15404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6eab71614e2bbd7aa0aa55ed91cdcb2361ce59055739a4ee1ed836c9ef0d8a76`

```dockerfile
```

-	Layers:
	-	`sha256:9ce791cccdc622de931a7c1efcbdfe651ad94e4f380ad0c7c796f109c8403d1c`  
		Last Modified: Wed, 16 Dec 2026 03:23:22 GMT  
		Size: 15.4 KB (15404 bytes)  
		MIME: application/vnd.in-toto+json

## `nats:2.15.4-alpine3.25`

```console
$ docker pull nats@sha256:9d87459b262d93aded7f4cd00b68e4c7d8e3c86a232d8bde61597affabe62a13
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
$ docker pull nats@sha256:b88c8eef9987be4f8a0f6e0e352959f17672557f6d7dd950f007a9533a75a389
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.9 MB (11879109 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6776d7aefff36cae0316597f7361dc1b16e1e06d8c398083eb7968d90e3fd7fd`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:14:17 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 02:14:17 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 02:14:17 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:14:17 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:14:17 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:14:17 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:14:17 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:14:17 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9e9464aaa2e1b49acb9162ff116199e4c51a74a97a5b1d4fead53442d329d5e`  
		Last Modified: Wed, 16 Dec 2026 02:14:22 GMT  
		Size: 8.0 MB (8004326 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92b03e14d94ff115f674ba7402e4c6b1bc41b426117ae57b788644b7efcc7c8f`  
		Last Modified: Wed, 16 Dec 2026 02:14:22 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85ec4a060faa4bdaf657e9549736964e1f97b047d0c10025a17adb9c4b32d694`  
		Last Modified: Wed, 16 Dec 2026 02:14:22 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15.4-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:d750f6175713f73b2f0bc5204ed4b436384b31104e19876275a739d9d84486f4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.4 KB (15404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:66a3123d8a8c05bbbab69679977e908f20afc40667503c665f67c33983ced353`

```dockerfile
```

-	Layers:
	-	`sha256:4e6dcec5569da83715d0497e7e835682009b6ed27d5ac96ca934b77847d3c168`  
		Last Modified: Wed, 16 Dec 2026 02:14:22 GMT  
		Size: 15.4 KB (15404 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.15.4-alpine3.25` - linux; arm variant v6

```console
$ docker pull nats@sha256:7363241cab8dbce0379c5f77dd4aa31f2b1630034fa0c057dae867b656628e80
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.3 MB (11322939 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:70324a678e64e9386a7ae930ed94218a5baedd027cd81e10ffc39fabe46119dc`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:17:39 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 02:17:39 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 02:17:39 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:17:39 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:17:39 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:17:39 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:17:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:17:39 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4aa460bbc8eb6b5d65e266b616c974a9766edb90809e8313e7129db887acfbd3`  
		Last Modified: Wed, 16 Dec 2026 02:17:44 GMT  
		Size: 7.7 MB (7742537 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e67b79cc71e2cd20963d8350a2b64cf9b5a6093782a8576b76d1c156d24b7244`  
		Last Modified: Wed, 16 Dec 2026 02:17:43 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e402bc0c345e1ee4fd15ddb6069cc3805ca2dcb296d173aec387d079ae3c70e`  
		Last Modified: Wed, 16 Dec 2026 02:17:43 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15.4-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:24db4fc68526b0141f8e87f38ab16900d322482d64386cbe44e7523155a104ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15516 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d66247ca16c8955a2ec74012c4ac10952293e6efcc223c1d1fe926b06483878c`

```dockerfile
```

-	Layers:
	-	`sha256:779849fda4fb6cf813abc5ee894c7805a3256d46bbcfac10c6c2d4155ad0b888`  
		Last Modified: Wed, 16 Dec 2026 02:17:43 GMT  
		Size: 15.5 KB (15516 bytes)  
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
$ docker pull nats@sha256:b2200b0545e271d3f297a3cfbf6b9de23cbe1feecb88fd2675aafad1b61f7ed3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.5 MB (11499803 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:37ab29753b52ea4e91283cd85e926bf44aa85d6d03bd67da750e7b77078aea9d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:14:03 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 02:14:03 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 02:14:03 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:14:03 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:14:03 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:14:03 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:14:03 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:14:03 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20cd207e585a3580fb3af42341e9d7abab95d58aaaf852151351a6380618206c`  
		Last Modified: Wed, 16 Dec 2026 02:14:08 GMT  
		Size: 7.3 MB (7289622 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:63e4a4ce9ae52b150deb913cc527411d1a997b44d690a56ada06a618b07048cc`  
		Last Modified: Wed, 16 Dec 2026 02:14:08 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffc932e0fa75c7bdb2cadf173484212e74f394e326c86d1ce6e278ded3951aa9`  
		Last Modified: Wed, 16 Dec 2026 02:14:08 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15.4-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:2421236859d4164fe8be7db2ac5df323c6cf0948cee8b2996a69475100e8b9d8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.6 KB (15556 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:91e913f23f9146359e80fd8d3b9b580ea9557d2b413fbea79895a01247244301`

```dockerfile
```

-	Layers:
	-	`sha256:019fc593a1568291156b5785d5569b77e5890f9634810ab5ca357c5193178904`  
		Last Modified: Wed, 16 Dec 2026 02:14:08 GMT  
		Size: 15.6 KB (15556 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.15.4-alpine3.25` - linux; ppc64le

```console
$ docker pull nats@sha256:fe0abce73cfa53bcdeb792112c758e2a9be6425b6a3db2ccf58a4b202e5c35d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.2 MB (11203189 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac1a18f785cd5c159d4852fa82a47be01c4e077c7b333ac26b9210cbce48fafe`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:31:36 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 02:31:36 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 02:31:36 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:31:36 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:31:37 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:31:37 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:31:37 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:31:37 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:7d45215827e4f54f84a7b15819e1a0c24cf6f91b8a64460e75da22a804d96ed4`  
		Last Modified: Wed, 16 Dec 2026 01:26:47 GMT  
		Size: 3.8 MB (3838581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84087cf37433eaf93bf54bd60941ec5be269e0326a123cc2122b2cecf20bcc59`  
		Last Modified: Wed, 16 Dec 2026 02:31:44 GMT  
		Size: 7.4 MB (7363642 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46e9f07e178247d12339f3019f6b34d486e0f943701c5bcf85f6d98f7a272f09`  
		Last Modified: Wed, 16 Dec 2026 02:31:44 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b607c49c8c093f36831ddd2488b7c902d46e38831c455d3f2291443f62a0232`  
		Last Modified: Wed, 16 Dec 2026 02:31:44 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15.4-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:ee9ce2825d2c131891f75e20405727bc37c59ec2136e3ba593f6f02f3c039bce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ea4b991b684205bb2dcea2dbd3db7150b256027fbdb7ac52b21fc96fa253c77`

```dockerfile
```

-	Layers:
	-	`sha256:4a9c35e8c2e874b11eaf023f0186eea0b5b41e06528224e16ebc94cba93a7f48`  
		Last Modified: Wed, 16 Dec 2026 02:31:44 GMT  
		Size: 15.5 KB (15472 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.15.4-alpine3.25` - linux; s390x

```console
$ docker pull nats@sha256:03ebd3a719315e5de3713f90dbfeee603ce40637bd2ca480580373d5adc148a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.5 MB (11529959 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e22bf812b70859b3db05062a3905de738cfcf1b8d90b707aa7f0f2709d8ec8b2`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:23:14 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 03:23:14 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 03:23:14 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 03:23:14 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:23:14 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 03:23:14 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:23:14 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 03:23:14 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bf8a44af7e78af355bcd4e7bf2ad19492d4e72dc31210b0061003565e3542f96`  
		Last Modified: Wed, 16 Dec 2026 03:23:22 GMT  
		Size: 7.8 MB (7795946 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6b8fd11d1e9bf278152f7b861c25126942c7dbff0c338db2b3bfaaa4a546430`  
		Last Modified: Wed, 16 Dec 2026 03:23:22 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72843d7b7087a45828cea9b87e1aded1932bc5000cd1795612df6353d4de8261`  
		Last Modified: Wed, 16 Dec 2026 03:23:22 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15.4-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:5f87a883f5bb4f89efcc871aa883bff5e8916767ee4cc9647a56ca76a2dc4486
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.4 KB (15404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6eab71614e2bbd7aa0aa55ed91cdcb2361ce59055739a4ee1ed836c9ef0d8a76`

```dockerfile
```

-	Layers:
	-	`sha256:9ce791cccdc622de931a7c1efcbdfe651ad94e4f380ad0c7c796f109c8403d1c`  
		Last Modified: Wed, 16 Dec 2026 03:23:22 GMT  
		Size: 15.4 KB (15404 bytes)  
		MIME: application/vnd.in-toto+json

## `nats:2.15.4-linux`

```console
$ docker pull nats@sha256:c715602927fdaa7a39512818f10463b4f1665f3c569a70390f3eb97fd3381b95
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
$ docker pull nats@sha256:74b80b793c2acfae6f1ed78f352cb3dc309317a2d38401e5ee2b5193f6c44a50
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.6 MB (7590472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:13bed402c78bfa2e9025990850a7716fe322844989acf26e16621d401f3e76a0`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:15:15 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:15:15 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:15:15 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:15:15 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:15:15 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:15:15 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:1952f4c60b67342921bff10e35e3690f310bde84a55f7ab2c67bfcdf2f9e6c66`  
		Last Modified: Tue, 15 Dec 2026 14:49:35 GMT  
		Size: 7.6 MB (7589964 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af0778fdd26b675c4685cd29f9e93224bd4a1d271b1e2bb62392e9bac8af6e80`  
		Last Modified: Wed, 16 Dec 2026 03:15:19 GMT  
		Size: 508.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15.4-linux` - unknown; unknown

```console
$ docker pull nats@sha256:af5e5c1cb6ade696f6d0d58f070b41cecb7313a64cf5551d4bf68b14fc7170ab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.4 KB (10422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9187e20e03f603ddcf837b1548c0354b10b82ef0c5990a7bcd4c564cde9d90a`

```dockerfile
```

-	Layers:
	-	`sha256:9edcded411f94ad53851588c4116d0900c31542b07bde555fd9926a236bd153e`  
		Last Modified: Wed, 16 Dec 2026 03:15:19 GMT  
		Size: 10.4 KB (10422 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.15.4-linux` - linux; arm variant v6

```console
$ docker pull nats@sha256:f927117b4a1a26bc68444ddbae306ca83a4ee4809aa02240b068baebb8ab91ef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7328324 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9041884a689f23e72cfdb7e3d01c2ead8a99b1f2cdfeab6153edca29f8cf2d0e`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:19:22 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:19:22 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:19:22 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:19:22 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:19:22 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:19:22 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:233c0d3510231d7c1cb4badd6f895b116cae492ea3246869d1c891d0840a9010`  
		Last Modified: Tue, 15 Dec 2026 14:49:31 GMT  
		Size: 7.3 MB (7327815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5edc677b317191f3b60ab64fec17c14c2910673883b4949b73a4a8e0d832dabc`  
		Last Modified: Wed, 16 Dec 2026 03:19:26 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15.4-linux` - unknown; unknown

```console
$ docker pull nats@sha256:522aadacbb68889b4b12b3e8b5299bbb4f6f854c56427ef5cea7e95cb26ab9fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 KB (10553 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:996fe2d566e38b559eb2ff4dbd508f55a02479718ab4d5351baeae82cee1ea8e`

```dockerfile
```

-	Layers:
	-	`sha256:705e34a7e68bd23598a4d7078a51fe687d22b51cd838923eb288be60f84fd368`  
		Last Modified: Wed, 16 Dec 2026 03:19:26 GMT  
		Size: 10.6 KB (10553 bytes)  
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
$ docker pull nats@sha256:9c78ea5975570023624596399c5e9ba31ac4eba131118cd0b003fcd08239ed71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.9 MB (6873818 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6845ab591e38122e9a5635b0957c75f372e4e9152490d234efb916ac2e34d6e4`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:43:06 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:43:06 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:43:06 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:43:06 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:43:06 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:43:06 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:cf9fc4116480c0d1410d54a5eaba94e44f0e819276310086b3904472d50c467a`  
		Last Modified: Tue, 15 Dec 2026 14:49:34 GMT  
		Size: 6.9 MB (6873309 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:946eca0b8bc48340295a44bc48bc04d5072a5ec1461099efce91b32470d415ef`  
		Last Modified: Wed, 16 Dec 2026 03:43:10 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15.4-linux` - unknown; unknown

```console
$ docker pull nats@sha256:67ddd84bb6b14642c1a1f2a6220693f299e22df120ea1ed20383aaf671a89df0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 KB (10607 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2428ea0732ab61b76e433154b259cba40b4f42a7947098326fb9b3ffb22245b8`

```dockerfile
```

-	Layers:
	-	`sha256:3b28446c1802cc493b6085c048e57b58318f6880b4d8c537fd63676a61151089`  
		Last Modified: Wed, 16 Dec 2026 03:43:10 GMT  
		Size: 10.6 KB (10607 bytes)  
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
$ docker pull nats@sha256:c715602927fdaa7a39512818f10463b4f1665f3c569a70390f3eb97fd3381b95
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
$ docker pull nats@sha256:74b80b793c2acfae6f1ed78f352cb3dc309317a2d38401e5ee2b5193f6c44a50
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.6 MB (7590472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:13bed402c78bfa2e9025990850a7716fe322844989acf26e16621d401f3e76a0`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:15:15 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:15:15 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:15:15 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:15:15 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:15:15 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:15:15 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:1952f4c60b67342921bff10e35e3690f310bde84a55f7ab2c67bfcdf2f9e6c66`  
		Last Modified: Tue, 15 Dec 2026 14:49:35 GMT  
		Size: 7.6 MB (7589964 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af0778fdd26b675c4685cd29f9e93224bd4a1d271b1e2bb62392e9bac8af6e80`  
		Last Modified: Wed, 16 Dec 2026 03:15:19 GMT  
		Size: 508.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15.4-scratch` - unknown; unknown

```console
$ docker pull nats@sha256:af5e5c1cb6ade696f6d0d58f070b41cecb7313a64cf5551d4bf68b14fc7170ab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.4 KB (10422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9187e20e03f603ddcf837b1548c0354b10b82ef0c5990a7bcd4c564cde9d90a`

```dockerfile
```

-	Layers:
	-	`sha256:9edcded411f94ad53851588c4116d0900c31542b07bde555fd9926a236bd153e`  
		Last Modified: Wed, 16 Dec 2026 03:15:19 GMT  
		Size: 10.4 KB (10422 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2.15.4-scratch` - linux; arm variant v6

```console
$ docker pull nats@sha256:f927117b4a1a26bc68444ddbae306ca83a4ee4809aa02240b068baebb8ab91ef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7328324 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9041884a689f23e72cfdb7e3d01c2ead8a99b1f2cdfeab6153edca29f8cf2d0e`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:19:22 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:19:22 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:19:22 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:19:22 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:19:22 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:19:22 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:233c0d3510231d7c1cb4badd6f895b116cae492ea3246869d1c891d0840a9010`  
		Last Modified: Tue, 15 Dec 2026 14:49:31 GMT  
		Size: 7.3 MB (7327815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5edc677b317191f3b60ab64fec17c14c2910673883b4949b73a4a8e0d832dabc`  
		Last Modified: Wed, 16 Dec 2026 03:19:26 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15.4-scratch` - unknown; unknown

```console
$ docker pull nats@sha256:522aadacbb68889b4b12b3e8b5299bbb4f6f854c56427ef5cea7e95cb26ab9fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 KB (10553 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:996fe2d566e38b559eb2ff4dbd508f55a02479718ab4d5351baeae82cee1ea8e`

```dockerfile
```

-	Layers:
	-	`sha256:705e34a7e68bd23598a4d7078a51fe687d22b51cd838923eb288be60f84fd368`  
		Last Modified: Wed, 16 Dec 2026 03:19:26 GMT  
		Size: 10.6 KB (10553 bytes)  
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
$ docker pull nats@sha256:9c78ea5975570023624596399c5e9ba31ac4eba131118cd0b003fcd08239ed71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.9 MB (6873818 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6845ab591e38122e9a5635b0957c75f372e4e9152490d234efb916ac2e34d6e4`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:43:06 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:43:06 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:43:06 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:43:06 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:43:06 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:43:06 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:cf9fc4116480c0d1410d54a5eaba94e44f0e819276310086b3904472d50c467a`  
		Last Modified: Tue, 15 Dec 2026 14:49:34 GMT  
		Size: 6.9 MB (6873309 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:946eca0b8bc48340295a44bc48bc04d5072a5ec1461099efce91b32470d415ef`  
		Last Modified: Wed, 16 Dec 2026 03:43:10 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2.15.4-scratch` - unknown; unknown

```console
$ docker pull nats@sha256:67ddd84bb6b14642c1a1f2a6220693f299e22df120ea1ed20383aaf671a89df0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 KB (10607 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2428ea0732ab61b76e433154b259cba40b4f42a7947098326fb9b3ffb22245b8`

```dockerfile
```

-	Layers:
	-	`sha256:3b28446c1802cc493b6085c048e57b58318f6880b4d8c537fd63676a61151089`  
		Last Modified: Wed, 16 Dec 2026 03:43:10 GMT  
		Size: 10.6 KB (10607 bytes)  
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
$ docker pull nats@sha256:9d87459b262d93aded7f4cd00b68e4c7d8e3c86a232d8bde61597affabe62a13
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
$ docker pull nats@sha256:b88c8eef9987be4f8a0f6e0e352959f17672557f6d7dd950f007a9533a75a389
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.9 MB (11879109 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6776d7aefff36cae0316597f7361dc1b16e1e06d8c398083eb7968d90e3fd7fd`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:14:17 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 02:14:17 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 02:14:17 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:14:17 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:14:17 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:14:17 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:14:17 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:14:17 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9e9464aaa2e1b49acb9162ff116199e4c51a74a97a5b1d4fead53442d329d5e`  
		Last Modified: Wed, 16 Dec 2026 02:14:22 GMT  
		Size: 8.0 MB (8004326 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92b03e14d94ff115f674ba7402e4c6b1bc41b426117ae57b788644b7efcc7c8f`  
		Last Modified: Wed, 16 Dec 2026 02:14:22 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85ec4a060faa4bdaf657e9549736964e1f97b047d0c10025a17adb9c4b32d694`  
		Last Modified: Wed, 16 Dec 2026 02:14:22 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:alpine` - unknown; unknown

```console
$ docker pull nats@sha256:d750f6175713f73b2f0bc5204ed4b436384b31104e19876275a739d9d84486f4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.4 KB (15404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:66a3123d8a8c05bbbab69679977e908f20afc40667503c665f67c33983ced353`

```dockerfile
```

-	Layers:
	-	`sha256:4e6dcec5569da83715d0497e7e835682009b6ed27d5ac96ca934b77847d3c168`  
		Last Modified: Wed, 16 Dec 2026 02:14:22 GMT  
		Size: 15.4 KB (15404 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:alpine` - linux; arm variant v6

```console
$ docker pull nats@sha256:7363241cab8dbce0379c5f77dd4aa31f2b1630034fa0c057dae867b656628e80
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.3 MB (11322939 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:70324a678e64e9386a7ae930ed94218a5baedd027cd81e10ffc39fabe46119dc`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:17:39 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 02:17:39 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 02:17:39 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:17:39 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:17:39 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:17:39 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:17:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:17:39 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4aa460bbc8eb6b5d65e266b616c974a9766edb90809e8313e7129db887acfbd3`  
		Last Modified: Wed, 16 Dec 2026 02:17:44 GMT  
		Size: 7.7 MB (7742537 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e67b79cc71e2cd20963d8350a2b64cf9b5a6093782a8576b76d1c156d24b7244`  
		Last Modified: Wed, 16 Dec 2026 02:17:43 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e402bc0c345e1ee4fd15ddb6069cc3805ca2dcb296d173aec387d079ae3c70e`  
		Last Modified: Wed, 16 Dec 2026 02:17:43 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:alpine` - unknown; unknown

```console
$ docker pull nats@sha256:24db4fc68526b0141f8e87f38ab16900d322482d64386cbe44e7523155a104ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15516 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d66247ca16c8955a2ec74012c4ac10952293e6efcc223c1d1fe926b06483878c`

```dockerfile
```

-	Layers:
	-	`sha256:779849fda4fb6cf813abc5ee894c7805a3256d46bbcfac10c6c2d4155ad0b888`  
		Last Modified: Wed, 16 Dec 2026 02:17:43 GMT  
		Size: 15.5 KB (15516 bytes)  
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
$ docker pull nats@sha256:b2200b0545e271d3f297a3cfbf6b9de23cbe1feecb88fd2675aafad1b61f7ed3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.5 MB (11499803 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:37ab29753b52ea4e91283cd85e926bf44aa85d6d03bd67da750e7b77078aea9d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:14:03 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 02:14:03 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 02:14:03 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:14:03 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:14:03 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:14:03 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:14:03 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:14:03 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20cd207e585a3580fb3af42341e9d7abab95d58aaaf852151351a6380618206c`  
		Last Modified: Wed, 16 Dec 2026 02:14:08 GMT  
		Size: 7.3 MB (7289622 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:63e4a4ce9ae52b150deb913cc527411d1a997b44d690a56ada06a618b07048cc`  
		Last Modified: Wed, 16 Dec 2026 02:14:08 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffc932e0fa75c7bdb2cadf173484212e74f394e326c86d1ce6e278ded3951aa9`  
		Last Modified: Wed, 16 Dec 2026 02:14:08 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:alpine` - unknown; unknown

```console
$ docker pull nats@sha256:2421236859d4164fe8be7db2ac5df323c6cf0948cee8b2996a69475100e8b9d8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.6 KB (15556 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:91e913f23f9146359e80fd8d3b9b580ea9557d2b413fbea79895a01247244301`

```dockerfile
```

-	Layers:
	-	`sha256:019fc593a1568291156b5785d5569b77e5890f9634810ab5ca357c5193178904`  
		Last Modified: Wed, 16 Dec 2026 02:14:08 GMT  
		Size: 15.6 KB (15556 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:alpine` - linux; ppc64le

```console
$ docker pull nats@sha256:fe0abce73cfa53bcdeb792112c758e2a9be6425b6a3db2ccf58a4b202e5c35d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.2 MB (11203189 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac1a18f785cd5c159d4852fa82a47be01c4e077c7b333ac26b9210cbce48fafe`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:31:36 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 02:31:36 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 02:31:36 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:31:36 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:31:37 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:31:37 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:31:37 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:31:37 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:7d45215827e4f54f84a7b15819e1a0c24cf6f91b8a64460e75da22a804d96ed4`  
		Last Modified: Wed, 16 Dec 2026 01:26:47 GMT  
		Size: 3.8 MB (3838581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84087cf37433eaf93bf54bd60941ec5be269e0326a123cc2122b2cecf20bcc59`  
		Last Modified: Wed, 16 Dec 2026 02:31:44 GMT  
		Size: 7.4 MB (7363642 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46e9f07e178247d12339f3019f6b34d486e0f943701c5bcf85f6d98f7a272f09`  
		Last Modified: Wed, 16 Dec 2026 02:31:44 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b607c49c8c093f36831ddd2488b7c902d46e38831c455d3f2291443f62a0232`  
		Last Modified: Wed, 16 Dec 2026 02:31:44 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:alpine` - unknown; unknown

```console
$ docker pull nats@sha256:ee9ce2825d2c131891f75e20405727bc37c59ec2136e3ba593f6f02f3c039bce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ea4b991b684205bb2dcea2dbd3db7150b256027fbdb7ac52b21fc96fa253c77`

```dockerfile
```

-	Layers:
	-	`sha256:4a9c35e8c2e874b11eaf023f0186eea0b5b41e06528224e16ebc94cba93a7f48`  
		Last Modified: Wed, 16 Dec 2026 02:31:44 GMT  
		Size: 15.5 KB (15472 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:alpine` - linux; s390x

```console
$ docker pull nats@sha256:03ebd3a719315e5de3713f90dbfeee603ce40637bd2ca480580373d5adc148a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.5 MB (11529959 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e22bf812b70859b3db05062a3905de738cfcf1b8d90b707aa7f0f2709d8ec8b2`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:23:14 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 03:23:14 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 03:23:14 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 03:23:14 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:23:14 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 03:23:14 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:23:14 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 03:23:14 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bf8a44af7e78af355bcd4e7bf2ad19492d4e72dc31210b0061003565e3542f96`  
		Last Modified: Wed, 16 Dec 2026 03:23:22 GMT  
		Size: 7.8 MB (7795946 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6b8fd11d1e9bf278152f7b861c25126942c7dbff0c338db2b3bfaaa4a546430`  
		Last Modified: Wed, 16 Dec 2026 03:23:22 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72843d7b7087a45828cea9b87e1aded1932bc5000cd1795612df6353d4de8261`  
		Last Modified: Wed, 16 Dec 2026 03:23:22 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:alpine` - unknown; unknown

```console
$ docker pull nats@sha256:5f87a883f5bb4f89efcc871aa883bff5e8916767ee4cc9647a56ca76a2dc4486
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.4 KB (15404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6eab71614e2bbd7aa0aa55ed91cdcb2361ce59055739a4ee1ed836c9ef0d8a76`

```dockerfile
```

-	Layers:
	-	`sha256:9ce791cccdc622de931a7c1efcbdfe651ad94e4f380ad0c7c796f109c8403d1c`  
		Last Modified: Wed, 16 Dec 2026 03:23:22 GMT  
		Size: 15.4 KB (15404 bytes)  
		MIME: application/vnd.in-toto+json

## `nats:alpine3.25`

```console
$ docker pull nats@sha256:9d87459b262d93aded7f4cd00b68e4c7d8e3c86a232d8bde61597affabe62a13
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
$ docker pull nats@sha256:b88c8eef9987be4f8a0f6e0e352959f17672557f6d7dd950f007a9533a75a389
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.9 MB (11879109 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6776d7aefff36cae0316597f7361dc1b16e1e06d8c398083eb7968d90e3fd7fd`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:14:17 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 02:14:17 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 02:14:17 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:14:17 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:14:17 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:14:17 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:14:17 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:14:17 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9e9464aaa2e1b49acb9162ff116199e4c51a74a97a5b1d4fead53442d329d5e`  
		Last Modified: Wed, 16 Dec 2026 02:14:22 GMT  
		Size: 8.0 MB (8004326 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92b03e14d94ff115f674ba7402e4c6b1bc41b426117ae57b788644b7efcc7c8f`  
		Last Modified: Wed, 16 Dec 2026 02:14:22 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85ec4a060faa4bdaf657e9549736964e1f97b047d0c10025a17adb9c4b32d694`  
		Last Modified: Wed, 16 Dec 2026 02:14:22 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:d750f6175713f73b2f0bc5204ed4b436384b31104e19876275a739d9d84486f4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.4 KB (15404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:66a3123d8a8c05bbbab69679977e908f20afc40667503c665f67c33983ced353`

```dockerfile
```

-	Layers:
	-	`sha256:4e6dcec5569da83715d0497e7e835682009b6ed27d5ac96ca934b77847d3c168`  
		Last Modified: Wed, 16 Dec 2026 02:14:22 GMT  
		Size: 15.4 KB (15404 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:alpine3.25` - linux; arm variant v6

```console
$ docker pull nats@sha256:7363241cab8dbce0379c5f77dd4aa31f2b1630034fa0c057dae867b656628e80
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.3 MB (11322939 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:70324a678e64e9386a7ae930ed94218a5baedd027cd81e10ffc39fabe46119dc`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:17:39 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 02:17:39 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 02:17:39 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:17:39 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:17:39 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:17:39 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:17:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:17:39 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4aa460bbc8eb6b5d65e266b616c974a9766edb90809e8313e7129db887acfbd3`  
		Last Modified: Wed, 16 Dec 2026 02:17:44 GMT  
		Size: 7.7 MB (7742537 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e67b79cc71e2cd20963d8350a2b64cf9b5a6093782a8576b76d1c156d24b7244`  
		Last Modified: Wed, 16 Dec 2026 02:17:43 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e402bc0c345e1ee4fd15ddb6069cc3805ca2dcb296d173aec387d079ae3c70e`  
		Last Modified: Wed, 16 Dec 2026 02:17:43 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:24db4fc68526b0141f8e87f38ab16900d322482d64386cbe44e7523155a104ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15516 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d66247ca16c8955a2ec74012c4ac10952293e6efcc223c1d1fe926b06483878c`

```dockerfile
```

-	Layers:
	-	`sha256:779849fda4fb6cf813abc5ee894c7805a3256d46bbcfac10c6c2d4155ad0b888`  
		Last Modified: Wed, 16 Dec 2026 02:17:43 GMT  
		Size: 15.5 KB (15516 bytes)  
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
$ docker pull nats@sha256:b2200b0545e271d3f297a3cfbf6b9de23cbe1feecb88fd2675aafad1b61f7ed3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.5 MB (11499803 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:37ab29753b52ea4e91283cd85e926bf44aa85d6d03bd67da750e7b77078aea9d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:14:03 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 02:14:03 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 02:14:03 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:14:03 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:14:03 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:14:03 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:14:03 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:14:03 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20cd207e585a3580fb3af42341e9d7abab95d58aaaf852151351a6380618206c`  
		Last Modified: Wed, 16 Dec 2026 02:14:08 GMT  
		Size: 7.3 MB (7289622 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:63e4a4ce9ae52b150deb913cc527411d1a997b44d690a56ada06a618b07048cc`  
		Last Modified: Wed, 16 Dec 2026 02:14:08 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffc932e0fa75c7bdb2cadf173484212e74f394e326c86d1ce6e278ded3951aa9`  
		Last Modified: Wed, 16 Dec 2026 02:14:08 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:2421236859d4164fe8be7db2ac5df323c6cf0948cee8b2996a69475100e8b9d8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.6 KB (15556 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:91e913f23f9146359e80fd8d3b9b580ea9557d2b413fbea79895a01247244301`

```dockerfile
```

-	Layers:
	-	`sha256:019fc593a1568291156b5785d5569b77e5890f9634810ab5ca357c5193178904`  
		Last Modified: Wed, 16 Dec 2026 02:14:08 GMT  
		Size: 15.6 KB (15556 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:alpine3.25` - linux; ppc64le

```console
$ docker pull nats@sha256:fe0abce73cfa53bcdeb792112c758e2a9be6425b6a3db2ccf58a4b202e5c35d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.2 MB (11203189 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac1a18f785cd5c159d4852fa82a47be01c4e077c7b333ac26b9210cbce48fafe`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:31:36 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 02:31:36 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 02:31:36 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:31:36 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:31:37 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:31:37 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:31:37 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:31:37 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:7d45215827e4f54f84a7b15819e1a0c24cf6f91b8a64460e75da22a804d96ed4`  
		Last Modified: Wed, 16 Dec 2026 01:26:47 GMT  
		Size: 3.8 MB (3838581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84087cf37433eaf93bf54bd60941ec5be269e0326a123cc2122b2cecf20bcc59`  
		Last Modified: Wed, 16 Dec 2026 02:31:44 GMT  
		Size: 7.4 MB (7363642 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46e9f07e178247d12339f3019f6b34d486e0f943701c5bcf85f6d98f7a272f09`  
		Last Modified: Wed, 16 Dec 2026 02:31:44 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b607c49c8c093f36831ddd2488b7c902d46e38831c455d3f2291443f62a0232`  
		Last Modified: Wed, 16 Dec 2026 02:31:44 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:ee9ce2825d2c131891f75e20405727bc37c59ec2136e3ba593f6f02f3c039bce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ea4b991b684205bb2dcea2dbd3db7150b256027fbdb7ac52b21fc96fa253c77`

```dockerfile
```

-	Layers:
	-	`sha256:4a9c35e8c2e874b11eaf023f0186eea0b5b41e06528224e16ebc94cba93a7f48`  
		Last Modified: Wed, 16 Dec 2026 02:31:44 GMT  
		Size: 15.5 KB (15472 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:alpine3.25` - linux; s390x

```console
$ docker pull nats@sha256:03ebd3a719315e5de3713f90dbfeee603ce40637bd2ca480580373d5adc148a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.5 MB (11529959 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e22bf812b70859b3db05062a3905de738cfcf1b8d90b707aa7f0f2709d8ec8b2`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:23:14 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 03:23:14 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 03:23:14 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 03:23:14 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:23:14 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 03:23:14 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:23:14 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 03:23:14 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bf8a44af7e78af355bcd4e7bf2ad19492d4e72dc31210b0061003565e3542f96`  
		Last Modified: Wed, 16 Dec 2026 03:23:22 GMT  
		Size: 7.8 MB (7795946 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6b8fd11d1e9bf278152f7b861c25126942c7dbff0c338db2b3bfaaa4a546430`  
		Last Modified: Wed, 16 Dec 2026 03:23:22 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72843d7b7087a45828cea9b87e1aded1932bc5000cd1795612df6353d4de8261`  
		Last Modified: Wed, 16 Dec 2026 03:23:22 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:5f87a883f5bb4f89efcc871aa883bff5e8916767ee4cc9647a56ca76a2dc4486
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.4 KB (15404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6eab71614e2bbd7aa0aa55ed91cdcb2361ce59055739a4ee1ed836c9ef0d8a76`

```dockerfile
```

-	Layers:
	-	`sha256:9ce791cccdc622de931a7c1efcbdfe651ad94e4f380ad0c7c796f109c8403d1c`  
		Last Modified: Wed, 16 Dec 2026 03:23:22 GMT  
		Size: 15.4 KB (15404 bytes)  
		MIME: application/vnd.in-toto+json

## `nats:latest`

```console
$ docker pull nats@sha256:b0b920f86439536bfa92b67c2b89fa126ab4db2650a24ebd9e5316a04f601ac8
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
$ docker pull nats@sha256:74b80b793c2acfae6f1ed78f352cb3dc309317a2d38401e5ee2b5193f6c44a50
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.6 MB (7590472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:13bed402c78bfa2e9025990850a7716fe322844989acf26e16621d401f3e76a0`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:15:15 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:15:15 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:15:15 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:15:15 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:15:15 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:15:15 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:1952f4c60b67342921bff10e35e3690f310bde84a55f7ab2c67bfcdf2f9e6c66`  
		Last Modified: Tue, 15 Dec 2026 14:49:35 GMT  
		Size: 7.6 MB (7589964 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af0778fdd26b675c4685cd29f9e93224bd4a1d271b1e2bb62392e9bac8af6e80`  
		Last Modified: Wed, 16 Dec 2026 03:15:19 GMT  
		Size: 508.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:latest` - unknown; unknown

```console
$ docker pull nats@sha256:af5e5c1cb6ade696f6d0d58f070b41cecb7313a64cf5551d4bf68b14fc7170ab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.4 KB (10422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9187e20e03f603ddcf837b1548c0354b10b82ef0c5990a7bcd4c564cde9d90a`

```dockerfile
```

-	Layers:
	-	`sha256:9edcded411f94ad53851588c4116d0900c31542b07bde555fd9926a236bd153e`  
		Last Modified: Wed, 16 Dec 2026 03:15:19 GMT  
		Size: 10.4 KB (10422 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:latest` - linux; arm variant v6

```console
$ docker pull nats@sha256:f927117b4a1a26bc68444ddbae306ca83a4ee4809aa02240b068baebb8ab91ef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7328324 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9041884a689f23e72cfdb7e3d01c2ead8a99b1f2cdfeab6153edca29f8cf2d0e`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:19:22 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:19:22 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:19:22 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:19:22 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:19:22 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:19:22 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:233c0d3510231d7c1cb4badd6f895b116cae492ea3246869d1c891d0840a9010`  
		Last Modified: Tue, 15 Dec 2026 14:49:31 GMT  
		Size: 7.3 MB (7327815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5edc677b317191f3b60ab64fec17c14c2910673883b4949b73a4a8e0d832dabc`  
		Last Modified: Wed, 16 Dec 2026 03:19:26 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:latest` - unknown; unknown

```console
$ docker pull nats@sha256:522aadacbb68889b4b12b3e8b5299bbb4f6f854c56427ef5cea7e95cb26ab9fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 KB (10553 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:996fe2d566e38b559eb2ff4dbd508f55a02479718ab4d5351baeae82cee1ea8e`

```dockerfile
```

-	Layers:
	-	`sha256:705e34a7e68bd23598a4d7078a51fe687d22b51cd838923eb288be60f84fd368`  
		Last Modified: Wed, 16 Dec 2026 03:19:26 GMT  
		Size: 10.6 KB (10553 bytes)  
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
$ docker pull nats@sha256:9c78ea5975570023624596399c5e9ba31ac4eba131118cd0b003fcd08239ed71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.9 MB (6873818 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6845ab591e38122e9a5635b0957c75f372e4e9152490d234efb916ac2e34d6e4`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:43:06 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:43:06 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:43:06 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:43:06 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:43:06 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:43:06 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:cf9fc4116480c0d1410d54a5eaba94e44f0e819276310086b3904472d50c467a`  
		Last Modified: Tue, 15 Dec 2026 14:49:34 GMT  
		Size: 6.9 MB (6873309 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:946eca0b8bc48340295a44bc48bc04d5072a5ec1461099efce91b32470d415ef`  
		Last Modified: Wed, 16 Dec 2026 03:43:10 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:latest` - unknown; unknown

```console
$ docker pull nats@sha256:67ddd84bb6b14642c1a1f2a6220693f299e22df120ea1ed20383aaf671a89df0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 KB (10607 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2428ea0732ab61b76e433154b259cba40b4f42a7947098326fb9b3ffb22245b8`

```dockerfile
```

-	Layers:
	-	`sha256:3b28446c1802cc493b6085c048e57b58318f6880b4d8c537fd63676a61151089`  
		Last Modified: Wed, 16 Dec 2026 03:43:10 GMT  
		Size: 10.6 KB (10607 bytes)  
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
$ docker pull nats@sha256:c715602927fdaa7a39512818f10463b4f1665f3c569a70390f3eb97fd3381b95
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
$ docker pull nats@sha256:74b80b793c2acfae6f1ed78f352cb3dc309317a2d38401e5ee2b5193f6c44a50
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.6 MB (7590472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:13bed402c78bfa2e9025990850a7716fe322844989acf26e16621d401f3e76a0`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:15:15 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:15:15 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:15:15 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:15:15 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:15:15 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:15:15 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:1952f4c60b67342921bff10e35e3690f310bde84a55f7ab2c67bfcdf2f9e6c66`  
		Last Modified: Tue, 15 Dec 2026 14:49:35 GMT  
		Size: 7.6 MB (7589964 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af0778fdd26b675c4685cd29f9e93224bd4a1d271b1e2bb62392e9bac8af6e80`  
		Last Modified: Wed, 16 Dec 2026 03:15:19 GMT  
		Size: 508.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:linux` - unknown; unknown

```console
$ docker pull nats@sha256:af5e5c1cb6ade696f6d0d58f070b41cecb7313a64cf5551d4bf68b14fc7170ab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.4 KB (10422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9187e20e03f603ddcf837b1548c0354b10b82ef0c5990a7bcd4c564cde9d90a`

```dockerfile
```

-	Layers:
	-	`sha256:9edcded411f94ad53851588c4116d0900c31542b07bde555fd9926a236bd153e`  
		Last Modified: Wed, 16 Dec 2026 03:15:19 GMT  
		Size: 10.4 KB (10422 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:linux` - linux; arm variant v6

```console
$ docker pull nats@sha256:f927117b4a1a26bc68444ddbae306ca83a4ee4809aa02240b068baebb8ab91ef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7328324 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9041884a689f23e72cfdb7e3d01c2ead8a99b1f2cdfeab6153edca29f8cf2d0e`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:19:22 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:19:22 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:19:22 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:19:22 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:19:22 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:19:22 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:233c0d3510231d7c1cb4badd6f895b116cae492ea3246869d1c891d0840a9010`  
		Last Modified: Tue, 15 Dec 2026 14:49:31 GMT  
		Size: 7.3 MB (7327815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5edc677b317191f3b60ab64fec17c14c2910673883b4949b73a4a8e0d832dabc`  
		Last Modified: Wed, 16 Dec 2026 03:19:26 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:linux` - unknown; unknown

```console
$ docker pull nats@sha256:522aadacbb68889b4b12b3e8b5299bbb4f6f854c56427ef5cea7e95cb26ab9fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 KB (10553 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:996fe2d566e38b559eb2ff4dbd508f55a02479718ab4d5351baeae82cee1ea8e`

```dockerfile
```

-	Layers:
	-	`sha256:705e34a7e68bd23598a4d7078a51fe687d22b51cd838923eb288be60f84fd368`  
		Last Modified: Wed, 16 Dec 2026 03:19:26 GMT  
		Size: 10.6 KB (10553 bytes)  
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
$ docker pull nats@sha256:9c78ea5975570023624596399c5e9ba31ac4eba131118cd0b003fcd08239ed71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.9 MB (6873818 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6845ab591e38122e9a5635b0957c75f372e4e9152490d234efb916ac2e34d6e4`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:43:06 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:43:06 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:43:06 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:43:06 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:43:06 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:43:06 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:cf9fc4116480c0d1410d54a5eaba94e44f0e819276310086b3904472d50c467a`  
		Last Modified: Tue, 15 Dec 2026 14:49:34 GMT  
		Size: 6.9 MB (6873309 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:946eca0b8bc48340295a44bc48bc04d5072a5ec1461099efce91b32470d415ef`  
		Last Modified: Wed, 16 Dec 2026 03:43:10 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:linux` - unknown; unknown

```console
$ docker pull nats@sha256:67ddd84bb6b14642c1a1f2a6220693f299e22df120ea1ed20383aaf671a89df0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 KB (10607 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2428ea0732ab61b76e433154b259cba40b4f42a7947098326fb9b3ffb22245b8`

```dockerfile
```

-	Layers:
	-	`sha256:3b28446c1802cc493b6085c048e57b58318f6880b4d8c537fd63676a61151089`  
		Last Modified: Wed, 16 Dec 2026 03:43:10 GMT  
		Size: 10.6 KB (10607 bytes)  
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
$ docker pull nats@sha256:c715602927fdaa7a39512818f10463b4f1665f3c569a70390f3eb97fd3381b95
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
$ docker pull nats@sha256:74b80b793c2acfae6f1ed78f352cb3dc309317a2d38401e5ee2b5193f6c44a50
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.6 MB (7590472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:13bed402c78bfa2e9025990850a7716fe322844989acf26e16621d401f3e76a0`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:15:15 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:15:15 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:15:15 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:15:15 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:15:15 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:15:15 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:1952f4c60b67342921bff10e35e3690f310bde84a55f7ab2c67bfcdf2f9e6c66`  
		Last Modified: Tue, 15 Dec 2026 14:49:35 GMT  
		Size: 7.6 MB (7589964 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af0778fdd26b675c4685cd29f9e93224bd4a1d271b1e2bb62392e9bac8af6e80`  
		Last Modified: Wed, 16 Dec 2026 03:15:19 GMT  
		Size: 508.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:scratch` - unknown; unknown

```console
$ docker pull nats@sha256:af5e5c1cb6ade696f6d0d58f070b41cecb7313a64cf5551d4bf68b14fc7170ab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.4 KB (10422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9187e20e03f603ddcf837b1548c0354b10b82ef0c5990a7bcd4c564cde9d90a`

```dockerfile
```

-	Layers:
	-	`sha256:9edcded411f94ad53851588c4116d0900c31542b07bde555fd9926a236bd153e`  
		Last Modified: Wed, 16 Dec 2026 03:15:19 GMT  
		Size: 10.4 KB (10422 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:scratch` - linux; arm variant v6

```console
$ docker pull nats@sha256:f927117b4a1a26bc68444ddbae306ca83a4ee4809aa02240b068baebb8ab91ef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7328324 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9041884a689f23e72cfdb7e3d01c2ead8a99b1f2cdfeab6153edca29f8cf2d0e`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:19:22 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:19:22 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:19:22 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:19:22 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:19:22 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:19:22 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:233c0d3510231d7c1cb4badd6f895b116cae492ea3246869d1c891d0840a9010`  
		Last Modified: Tue, 15 Dec 2026 14:49:31 GMT  
		Size: 7.3 MB (7327815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5edc677b317191f3b60ab64fec17c14c2910673883b4949b73a4a8e0d832dabc`  
		Last Modified: Wed, 16 Dec 2026 03:19:26 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:scratch` - unknown; unknown

```console
$ docker pull nats@sha256:522aadacbb68889b4b12b3e8b5299bbb4f6f854c56427ef5cea7e95cb26ab9fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 KB (10553 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:996fe2d566e38b559eb2ff4dbd508f55a02479718ab4d5351baeae82cee1ea8e`

```dockerfile
```

-	Layers:
	-	`sha256:705e34a7e68bd23598a4d7078a51fe687d22b51cd838923eb288be60f84fd368`  
		Last Modified: Wed, 16 Dec 2026 03:19:26 GMT  
		Size: 10.6 KB (10553 bytes)  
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
$ docker pull nats@sha256:9c78ea5975570023624596399c5e9ba31ac4eba131118cd0b003fcd08239ed71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.9 MB (6873818 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6845ab591e38122e9a5635b0957c75f372e4e9152490d234efb916ac2e34d6e4`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:43:06 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:43:06 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:43:06 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:43:06 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:43:06 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:43:06 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:cf9fc4116480c0d1410d54a5eaba94e44f0e819276310086b3904472d50c467a`  
		Last Modified: Tue, 15 Dec 2026 14:49:34 GMT  
		Size: 6.9 MB (6873309 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:946eca0b8bc48340295a44bc48bc04d5072a5ec1461099efce91b32470d415ef`  
		Last Modified: Wed, 16 Dec 2026 03:43:10 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:scratch` - unknown; unknown

```console
$ docker pull nats@sha256:67ddd84bb6b14642c1a1f2a6220693f299e22df120ea1ed20383aaf671a89df0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 KB (10607 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2428ea0732ab61b76e433154b259cba40b4f42a7947098326fb9b3ffb22245b8`

```dockerfile
```

-	Layers:
	-	`sha256:3b28446c1802cc493b6085c048e57b58318f6880b4d8c537fd63676a61151089`  
		Last Modified: Wed, 16 Dec 2026 03:43:10 GMT  
		Size: 10.6 KB (10607 bytes)  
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
