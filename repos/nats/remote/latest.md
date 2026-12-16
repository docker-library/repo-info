## `nats:latest`

```console
$ docker pull nats@sha256:a12897667ebef56d372cf2d3cc18bdea3491c1af362e641e28668f71e83fe23d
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
$ docker pull nats@sha256:d76176535bf30402e84d4cb1009f92dc0073073f3e0346f8286d5f821cedc964
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7319579 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:49ebed8636ff8502884e788ce31dad51a2f6529ffdacfb9b17a75cbf01c006e4`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 03:24:10 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 03:24:10 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 03:24:10 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:24:10 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:24:10 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 03:24:10 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:4e58108bbb093c2797c4bd7770f1a0681e7970f0f332f44d304d49e8a3e5f98e`  
		Last Modified: Tue, 15 Dec 2026 14:49:31 GMT  
		Size: 7.3 MB (7319070 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:65a325ac65d4dd21d110c8389acfb7cb915f3a47c90358fd66590459f9850cc5`  
		Last Modified: Wed, 16 Dec 2026 03:24:14 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:latest` - unknown; unknown

```console
$ docker pull nats@sha256:7d4c785e4c28542349cc3d41dd4c7c702680a71e5688bd57b280ccdf524a1290
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 KB (10553 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8e1196538289a12f8f691cf4d85de60087d97d3cc21dba27225180628339be8`

```dockerfile
```

-	Layers:
	-	`sha256:2670184c910f4bb6abc7584fba6540997a8c84cdbb305a1cd28e4c0c5460c681`  
		Last Modified: Wed, 16 Dec 2026 03:24:14 GMT  
		Size: 10.6 KB (10553 bytes)  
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
$ docker pull nats@sha256:6ef0f38af5aae163e90c6dc346270a9e3f62e4c9c7f0dd97aa18b73d4192484e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.9 MB (6948009 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:91f358f20884e482cd3f60e9985c36b491acd889764189c3a31dcecaefd7c177`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 07:00:31 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 07:00:31 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 07:00:33 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 07:00:33 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 07:00:33 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 07:00:33 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:7f39d09ea6bc66353fd9c71e9bef70a0809803a4f6bc97c87f9a0d73a9ba4670`  
		Last Modified: Tue, 15 Dec 2026 14:49:34 GMT  
		Size: 6.9 MB (6947501 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af85a6322de368d4a61068fdc92068d0fa7dc4324b3b6b16852d6395df6e2bdb`  
		Last Modified: Wed, 16 Dec 2026 07:00:39 GMT  
		Size: 508.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:latest` - unknown; unknown

```console
$ docker pull nats@sha256:41e94e553a74e37e179a132e2f14b3643bbebb684cdfb4c108e134f3b2f9ef2b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.5 KB (10513 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:288d0b22ee9045c5b093774d93a412d5e45a4d1eebdc4676428547a90de21b76`

```dockerfile
```

-	Layers:
	-	`sha256:61a94d8115e99d390c84e7011685293dd8ec115e6037cc49df378badea8543c5`  
		Last Modified: Wed, 16 Dec 2026 07:00:39 GMT  
		Size: 10.5 KB (10513 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:latest` - linux; s390x

```console
$ docker pull nats@sha256:b88ebbb8170ac13c1827ce9646bb5d37c8b0ab7e0c89a798e96ef43bc8cb6a28
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7380520 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9fa44428f50b5cb59e8cc9731b6c51daee663336068e8856821c2bf3b9ff9ae`
-	Entrypoint: `["\/nats-server"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 05:19:29 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/
# Wed, 16 Dec 2026 05:19:29 GMT
COPY /usr/local/bin/nats-server /nats-server # buildkit
# Wed, 16 Dec 2026 05:19:29 GMT
COPY nats-server.conf /nats-server.conf # buildkit
# Wed, 16 Dec 2026 05:19:29 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 05:19:29 GMT
ENTRYPOINT ["/nats-server"]
# Wed, 16 Dec 2026 05:19:29 GMT
CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:5d8e14ef6976db03cb93a91a330f16dc86762ecc6ac7c1478bcb3c0a0789e052`  
		Last Modified: Tue, 15 Dec 2026 14:49:34 GMT  
		Size: 7.4 MB (7380011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af3c1c923a21a011b2905140cff2b5c4d17e7d2f48b5f070bb88039d8b13db53`  
		Last Modified: Wed, 16 Dec 2026 05:19:36 GMT  
		Size: 509.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:latest` - unknown; unknown

```console
$ docker pull nats@sha256:f60cf3a352a207c550ecfa93709c8c3e1b2cf625880bb3333354820ece3a24fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.4 KB (10423 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0ce03af5872048ac6095f88bce7dc0096c9535f2d9daa234c394e5ccf38c419f`

```dockerfile
```

-	Layers:
	-	`sha256:bccb8b33943abf236c94337db9838bc844af8d07c841cedc1d2244140a9454cc`  
		Last Modified: Wed, 16 Dec 2026 05:19:36 GMT  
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
