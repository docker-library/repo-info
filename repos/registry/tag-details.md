<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `registry`

-	[`registry:3`](#registry3)
-	[`registry:3.1`](#registry31)
-	[`registry:3.1.4`](#registry314)
-	[`registry:latest`](#registrylatest)

## `registry:3`

```console
$ docker pull registry@sha256:f7f2ef46e524502a084096c8ed6dbc8c01e5728d5997642d9563bb4a8fc3338d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 14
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
	-	linux; riscv64
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `registry:3` - linux; amd64

```console
$ docker pull registry@sha256:d0fc43ca211844e3b8a41aed0c6c5c98306d4766d550d105e75b76b4a3a7c684
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.2 MB (17160308 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9615db73ee6455f5a796924870ca1b8c867d57756e0c82691be132d2b1f6574e`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:23:57 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 16 Dec 2026 02:23:57 GMT
RUN set -eux; 	version='3.1.4'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='e8bca42afb26203cab3c82dff2fafdc043d8d7e58e01171fa1726162a4f7d24e' ;; 		aarch64) arch='arm64';   sha256='5354f954868bf14072f9720d284fa52329ac281339ef427ba844d416935f1bc6' ;; 		armhf)   arch='armv6';   sha256='aa5a20f84d30a1262a1d8e7e055dcbaba5ad6563e1938e959ac30711f49fc3fa' ;; 		armv7)   arch='armv7';   sha256='b05aada64e6a5491e37bb8fb8346c7536a6a16d9ae40d39f7d249d43117c2317' ;; 		ppc64le) arch='ppc64le'; sha256='8025505cd5951afda9c001d633902c394692a2fbaa48a3b31abc5dec6915af37' ;; 		s390x)   arch='s390x';   sha256='3fed8bc3fd31493a1ede56708fc94f128dc89713a2642c1a9b2ffdb375159448' ;; 		riscv64) arch='riscv64'; sha256='e7ee8c9290af051b73cde5ba01969d5a3d35f48fc3cb3a3bbdd76c1bb0f23f31' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Wed, 16 Dec 2026 02:23:57 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Wed, 16 Dec 2026 02:23:58 GMT
ENV OTEL_TRACES_EXPORTER=none
# Wed, 16 Dec 2026 02:23:58 GMT
VOLUME [/var/lib/registry]
# Wed, 16 Dec 2026 02:23:58 GMT
EXPOSE map[5000/tcp:{}]
# Wed, 16 Dec 2026 02:23:58 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:23:58 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 02:23:58 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4af416520b6a5b613ef975e7395c2a23fc65b68f0181e122b0449f7337534c4`  
		Last Modified: Wed, 16 Dec 2026 02:24:05 GMT  
		Size: 244.5 KB (244469 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9bf56d94e40a0ae65fbd095e7a8fc20ed5de564d39d2513398ac9005539fe3a3`  
		Last Modified: Wed, 16 Dec 2026 02:24:05 GMT  
		Size: 13.0 MB (13041413 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2966b2662943a078e81dcbce00fa1c697fb855cabf12f54e19f3d4eec2de9473`  
		Last Modified: Wed, 16 Dec 2026 02:24:05 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0173da0e7a316d55c9f19a4df08cfc253c2a568296d5caceacd5c78b12ec9b2`  
		Last Modified: Wed, 16 Dec 2026 02:24:05 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3` - unknown; unknown

```console
$ docker pull registry@sha256:63c59a65a83abfa918c00a8541a9fb19afa2d27f829ab6dbf21e96631704321e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **379.5 KB (379471 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:150921f5a8a57f939299767b61eca2ac67860f35086497fb44c22cc1f7ed64d1`

```dockerfile
```

-	Layers:
	-	`sha256:d2541d557120b109bfda3b8c6db84998ef0cf8939b6ec9e5b365e421796567bc`  
		Last Modified: Wed, 16 Dec 2026 02:24:05 GMT  
		Size: 365.1 KB (365146 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1978774db88a52fd047ac6c7382bc6cd141bb19be89b68230f60a836f2253028`  
		Last Modified: Wed, 16 Dec 2026 02:24:05 GMT  
		Size: 14.3 KB (14325 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3` - linux; arm variant v6

```console
$ docker pull registry@sha256:fbce4860e8cdde99e96efc4d5b1b6e0c51a19606ae1a00c4db991bf4a258e66b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.2 MB (16205452 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7cfba4eefde57231ee1d2cbb1248f69d12d25c16fa4337c7cd22e0bc46ef924a`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 17:45:34 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 09 Dec 2026 17:45:36 GMT
RUN set -eux; 	version='3.1.4'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='e8bca42afb26203cab3c82dff2fafdc043d8d7e58e01171fa1726162a4f7d24e' ;; 		aarch64) arch='arm64';   sha256='5354f954868bf14072f9720d284fa52329ac281339ef427ba844d416935f1bc6' ;; 		armhf)   arch='armv6';   sha256='aa5a20f84d30a1262a1d8e7e055dcbaba5ad6563e1938e959ac30711f49fc3fa' ;; 		armv7)   arch='armv7';   sha256='b05aada64e6a5491e37bb8fb8346c7536a6a16d9ae40d39f7d249d43117c2317' ;; 		ppc64le) arch='ppc64le'; sha256='8025505cd5951afda9c001d633902c394692a2fbaa48a3b31abc5dec6915af37' ;; 		s390x)   arch='s390x';   sha256='3fed8bc3fd31493a1ede56708fc94f128dc89713a2642c1a9b2ffdb375159448' ;; 		riscv64) arch='riscv64'; sha256='e7ee8c9290af051b73cde5ba01969d5a3d35f48fc3cb3a3bbdd76c1bb0f23f31' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Wed, 09 Dec 2026 17:45:36 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Wed, 09 Dec 2026 17:45:37 GMT
ENV OTEL_TRACES_EXPORTER=none
# Wed, 09 Dec 2026 17:45:37 GMT
VOLUME [/var/lib/registry]
# Wed, 09 Dec 2026 17:45:37 GMT
EXPOSE map[5000/tcp:{}]
# Wed, 09 Dec 2026 17:45:37 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 09 Dec 2026 17:45:37 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 09 Dec 2026 17:45:37 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23804d62e974a597b5890a19940b9bcc3ecd71a5a6670d8f55f72b64e47a42d9`  
		Last Modified: Wed, 09 Dec 2026 17:45:42 GMT  
		Size: 245.6 KB (245587 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d985379951882720a3f3f94a6eeb52bbcd03a3a8b1c51f921af9b6edcb52270`  
		Last Modified: Wed, 09 Dec 2026 17:45:42 GMT  
		Size: 12.4 MB (12381050 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97f588a5d858fa5b711d2700a8c7d8c24a87147ef7c88e872beb133534650ce6`  
		Last Modified: Wed, 09 Dec 2026 17:45:42 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e0fb25d148956edefa141a98549366f3e0ea29c271b6cf48fff893f925a7549e`  
		Last Modified: Wed, 09 Dec 2026 17:45:42 GMT  
		Size: 214.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3` - unknown; unknown

```console
$ docker pull registry@sha256:5dff77dd150b4515c4818345561cab874026852cc0129baf8ee70b75474dd570
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.2 KB (14203 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1c3ac0a208c1ac47c890f2f710b0f55d510883445d69af67d1911380f36f6236`

```dockerfile
```

-	Layers:
	-	`sha256:12c9b8c4aa2205e3783a307ceefb231e52ead42fbe70072006beb6c66cd08893`  
		Last Modified: Wed, 09 Dec 2026 17:45:42 GMT  
		Size: 14.2 KB (14203 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3` - linux; arm variant v7

```console
$ docker pull registry@sha256:b4f214f5e54da4e94cf7208bb57a742ab39619a3f391a19264f28c969af6e20e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.9 MB (15899302 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ca0f7f3d00e9a492f58e3edec959259cd592c3799090c16b8976e2f67c61af16`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 17:45:58 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 09 Dec 2026 17:46:00 GMT
RUN set -eux; 	version='3.1.4'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='e8bca42afb26203cab3c82dff2fafdc043d8d7e58e01171fa1726162a4f7d24e' ;; 		aarch64) arch='arm64';   sha256='5354f954868bf14072f9720d284fa52329ac281339ef427ba844d416935f1bc6' ;; 		armhf)   arch='armv6';   sha256='aa5a20f84d30a1262a1d8e7e055dcbaba5ad6563e1938e959ac30711f49fc3fa' ;; 		armv7)   arch='armv7';   sha256='b05aada64e6a5491e37bb8fb8346c7536a6a16d9ae40d39f7d249d43117c2317' ;; 		ppc64le) arch='ppc64le'; sha256='8025505cd5951afda9c001d633902c394692a2fbaa48a3b31abc5dec6915af37' ;; 		s390x)   arch='s390x';   sha256='3fed8bc3fd31493a1ede56708fc94f128dc89713a2642c1a9b2ffdb375159448' ;; 		riscv64) arch='riscv64'; sha256='e7ee8c9290af051b73cde5ba01969d5a3d35f48fc3cb3a3bbdd76c1bb0f23f31' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Wed, 09 Dec 2026 17:46:00 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Wed, 09 Dec 2026 17:46:00 GMT
ENV OTEL_TRACES_EXPORTER=none
# Wed, 09 Dec 2026 17:46:00 GMT
VOLUME [/var/lib/registry]
# Wed, 09 Dec 2026 17:46:00 GMT
EXPOSE map[5000/tcp:{}]
# Wed, 09 Dec 2026 17:46:00 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 09 Dec 2026 17:46:00 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 09 Dec 2026 17:46:00 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d59a05cfeb3fc7a82dc25c80eb2f538635498c4bf184e9c566b47d64613588e6`  
		Last Modified: Wed, 09 Dec 2026 17:46:09 GMT  
		Size: 244.5 KB (244522 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f55a3f0b42856415bc82ba83a43e1141255881c3ed9001e16a2e7e05e9f06805`  
		Last Modified: Wed, 09 Dec 2026 17:46:09 GMT  
		Size: 12.4 MB (12368653 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d3bada9c7118db931cdbc3f5eca7781d8582db8efb4384cc021ef4871a1c996`  
		Last Modified: Wed, 09 Dec 2026 17:46:08 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3a0302f0f136143593a1d918e622b1f29298e303eaa2ba8a847ba5fefa2d4f6`  
		Last Modified: Wed, 09 Dec 2026 17:46:09 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3` - unknown; unknown

```console
$ docker pull registry@sha256:00d048dc36dc07a57c1350435531cc54c64c35949a7e470c4729478a6d8a558e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **258.6 KB (258565 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f35568122a00915110348a79956c23b1262167aa887fc5aea20ce710e12d101d`

```dockerfile
```

-	Layers:
	-	`sha256:b14ba5e3b75b53047d86cab8b885c92f60650b9890929448fa1dcfdfb708514a`  
		Last Modified: Wed, 09 Dec 2026 17:46:09 GMT  
		Size: 244.1 KB (244149 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:65a70ab6bbb7712580319e9f86308afee5c64eeb39f0cee03505bbb1905b80b0`  
		Last Modified: Wed, 09 Dec 2026 17:46:08 GMT  
		Size: 14.4 KB (14416 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3` - linux; arm64 variant v8

```console
$ docker pull registry@sha256:12671794dcd871ebe9a56e4d9f7082b617ed0ca79cb68f825b1158761d30da86
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.2 MB (16244967 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:31fa26cacd4e7ee4e4632c36a379f6c6cf5eadb8d79bdfe555e720e1fbd4dbf3`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:25:12 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 16 Dec 2026 02:25:13 GMT
RUN set -eux; 	version='3.1.4'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='e8bca42afb26203cab3c82dff2fafdc043d8d7e58e01171fa1726162a4f7d24e' ;; 		aarch64) arch='arm64';   sha256='5354f954868bf14072f9720d284fa52329ac281339ef427ba844d416935f1bc6' ;; 		armhf)   arch='armv6';   sha256='aa5a20f84d30a1262a1d8e7e055dcbaba5ad6563e1938e959ac30711f49fc3fa' ;; 		armv7)   arch='armv7';   sha256='b05aada64e6a5491e37bb8fb8346c7536a6a16d9ae40d39f7d249d43117c2317' ;; 		ppc64le) arch='ppc64le'; sha256='8025505cd5951afda9c001d633902c394692a2fbaa48a3b31abc5dec6915af37' ;; 		s390x)   arch='s390x';   sha256='3fed8bc3fd31493a1ede56708fc94f128dc89713a2642c1a9b2ffdb375159448' ;; 		riscv64) arch='riscv64'; sha256='e7ee8c9290af051b73cde5ba01969d5a3d35f48fc3cb3a3bbdd76c1bb0f23f31' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Wed, 16 Dec 2026 02:25:13 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Wed, 16 Dec 2026 02:25:13 GMT
ENV OTEL_TRACES_EXPORTER=none
# Wed, 16 Dec 2026 02:25:13 GMT
VOLUME [/var/lib/registry]
# Wed, 16 Dec 2026 02:25:13 GMT
EXPOSE map[5000/tcp:{}]
# Wed, 16 Dec 2026 02:25:13 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:25:13 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 02:25:13 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab41a2fbb50ac5049b8a89374343abeaef73c9f6ec7a84a87d8052014552ff09`  
		Last Modified: Wed, 16 Dec 2026 02:25:20 GMT  
		Size: 247.0 KB (246958 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a8dbb74678558a2c6eb706d81bbaa164a96e1209238771f6222fa53fe900fcc`  
		Last Modified: Wed, 16 Dec 2026 02:25:21 GMT  
		Size: 11.8 MB (11788190 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:912d260b4e0526335e316f20ca3f69d7686aaf1bfd8f18331dc8d9374b6b766d`  
		Last Modified: Wed, 16 Dec 2026 02:25:20 GMT  
		Size: 395.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fb8d111971f264e0a2e3ef53b539c059d288ca7040df9cf1655b3e81e76a41a`  
		Last Modified: Wed, 16 Dec 2026 02:25:20 GMT  
		Size: 212.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3` - unknown; unknown

```console
$ docker pull registry@sha256:ec6d08c98fe3cb9fa944a7c6d2b43189f75f36a37c442642f5c7b35bac63a99b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **379.0 KB (379018 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:10733eef901fe45f94479a4857c57e322097ed23fa17f3cba8252a92020d3860`

```dockerfile
```

-	Layers:
	-	`sha256:1b3ec64c4431c4b5b08caeaa082b651fbb98c3d650e05aab8cc2cd9cc92ccff9`  
		Last Modified: Wed, 16 Dec 2026 02:25:20 GMT  
		Size: 364.6 KB (364575 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:25bb6c772862e269ab86e646a7c09022fdfe6ba8067bffdefd17f09e02513b0b`  
		Last Modified: Wed, 16 Dec 2026 02:25:20 GMT  
		Size: 14.4 KB (14443 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3` - linux; ppc64le

```console
$ docker pull registry@sha256:4ebc5777a776a5433403cd198d09b458fa1116af675e590a87232ea03c663a60
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.9 MB (15858360 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9138278393fda783066eaa6d7224cd68dcc4f230b3473d72073412a2c958bbbe`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Fri, 04 Dec 2026 01:46:28 GMT
ADD alpine-minirootfs-3.25.0-ppc64le.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:46:28 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:30:42 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 09 Dec 2026 17:46:16 GMT
RUN set -eux; 	version='3.1.4'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='e8bca42afb26203cab3c82dff2fafdc043d8d7e58e01171fa1726162a4f7d24e' ;; 		aarch64) arch='arm64';   sha256='5354f954868bf14072f9720d284fa52329ac281339ef427ba844d416935f1bc6' ;; 		armhf)   arch='armv6';   sha256='aa5a20f84d30a1262a1d8e7e055dcbaba5ad6563e1938e959ac30711f49fc3fa' ;; 		armv7)   arch='armv7';   sha256='b05aada64e6a5491e37bb8fb8346c7536a6a16d9ae40d39f7d249d43117c2317' ;; 		ppc64le) arch='ppc64le'; sha256='8025505cd5951afda9c001d633902c394692a2fbaa48a3b31abc5dec6915af37' ;; 		s390x)   arch='s390x';   sha256='3fed8bc3fd31493a1ede56708fc94f128dc89713a2642c1a9b2ffdb375159448' ;; 		riscv64) arch='riscv64'; sha256='e7ee8c9290af051b73cde5ba01969d5a3d35f48fc3cb3a3bbdd76c1bb0f23f31' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Wed, 09 Dec 2026 17:46:16 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Wed, 09 Dec 2026 17:46:16 GMT
ENV OTEL_TRACES_EXPORTER=none
# Wed, 09 Dec 2026 17:46:16 GMT
VOLUME [/var/lib/registry]
# Wed, 09 Dec 2026 17:46:16 GMT
EXPOSE map[5000/tcp:{}]
# Wed, 09 Dec 2026 17:46:16 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 09 Dec 2026 17:46:16 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 09 Dec 2026 17:46:16 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:27566861a3922d00c54c643ab0ecde690b5e51cfc5481300eed1d56fdbc4a6d9`  
		Last Modified: Fri, 04 Dec 2026 01:46:40 GMT  
		Size: 3.8 MB (3837217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5674abfe7def01239d68359c6b03e14f84502290df85b8257cd788d05b9ace2f`  
		Last Modified: Tue, 08 Dec 2026 18:31:15 GMT  
		Size: 247.4 KB (247367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e693773da06f76f1b12d42d3e72d9560504467cf92d63637e18e54a39ea0873`  
		Last Modified: Wed, 09 Dec 2026 17:46:33 GMT  
		Size: 11.8 MB (11773168 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:787ba68fe2045e04174e69212465d0f3159dc791f10181a5eda126c35e12f99c`  
		Last Modified: Wed, 09 Dec 2026 17:46:32 GMT  
		Size: 395.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7aecebbe0e93ec9bc25e5c6bbe51adc389660e2df57969ff1eb8a1580bb24bd`  
		Last Modified: Wed, 09 Dec 2026 17:46:32 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3` - unknown; unknown

```console
$ docker pull registry@sha256:591acf5edf0e766f1c39357f4396a34609e23151f2a3d8e43b5ccd84d3d681c1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **258.5 KB (258517 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a0f41ad9265c3c162236e71b22a1b5db4ae83ee3dd8d824d2fd73e2cdad1a41a`

```dockerfile
```

-	Layers:
	-	`sha256:893b8557c7ff41f9364edbe646bcc0a31bb5dfefafd72f91f74ff651f30e0a66`  
		Last Modified: Wed, 09 Dec 2026 17:46:32 GMT  
		Size: 244.1 KB (244146 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:37339752449bfa7c5a60e398eda7642ec1425f8aceb0040b8cb038769e021af9`  
		Last Modified: Wed, 09 Dec 2026 17:46:32 GMT  
		Size: 14.4 KB (14371 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3` - linux; riscv64

```console
$ docker pull registry@sha256:4b993d11826e2d8f1144ac4619d7b705cc66e631ce475ca475745bd6efc80f83
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.2 MB (16173803 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b65ff0d7c6f7888299c12be808e9d365842b128ef0ae8e399568f750ed71c2f2`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Fri, 04 Dec 2026 03:17:46 GMT
ADD alpine-minirootfs-3.25.0-riscv64.tar.gz / # buildkit
# Fri, 04 Dec 2026 03:17:46 GMT
CMD ["/bin/sh"]
# Fri, 11 Dec 2026 07:24:11 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Sat, 12 Dec 2026 13:28:57 GMT
RUN set -eux; 	version='3.1.4'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='e8bca42afb26203cab3c82dff2fafdc043d8d7e58e01171fa1726162a4f7d24e' ;; 		aarch64) arch='arm64';   sha256='5354f954868bf14072f9720d284fa52329ac281339ef427ba844d416935f1bc6' ;; 		armhf)   arch='armv6';   sha256='aa5a20f84d30a1262a1d8e7e055dcbaba5ad6563e1938e959ac30711f49fc3fa' ;; 		armv7)   arch='armv7';   sha256='b05aada64e6a5491e37bb8fb8346c7536a6a16d9ae40d39f7d249d43117c2317' ;; 		ppc64le) arch='ppc64le'; sha256='8025505cd5951afda9c001d633902c394692a2fbaa48a3b31abc5dec6915af37' ;; 		s390x)   arch='s390x';   sha256='3fed8bc3fd31493a1ede56708fc94f128dc89713a2642c1a9b2ffdb375159448' ;; 		riscv64) arch='riscv64'; sha256='e7ee8c9290af051b73cde5ba01969d5a3d35f48fc3cb3a3bbdd76c1bb0f23f31' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Sat, 12 Dec 2026 13:28:57 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Sat, 12 Dec 2026 13:28:57 GMT
ENV OTEL_TRACES_EXPORTER=none
# Sat, 12 Dec 2026 13:28:57 GMT
VOLUME [/var/lib/registry]
# Sat, 12 Dec 2026 13:28:57 GMT
EXPOSE map[5000/tcp:{}]
# Sat, 12 Dec 2026 13:28:57 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 12 Dec 2026 13:28:57 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 12 Dec 2026 13:28:57 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:0d1701ffbb80f163afe2631dd823ed5785e7db0144464aaf85b3838326ae8d5b`  
		Last Modified: Fri, 04 Dec 2026 03:18:21 GMT  
		Size: 3.6 MB (3595988 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cf3b60b82fc07f5f3182d3eb498b6ebf54ecd93db01bff1fd257d805f216e21`  
		Last Modified: Fri, 11 Dec 2026 07:26:41 GMT  
		Size: 244.9 KB (244893 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aaf4a8b5322d47e7aeb91aade801bb3d316b2f6bba9a96a0736a6e6b9b23ddc3`  
		Last Modified: Sat, 12 Dec 2026 13:30:00 GMT  
		Size: 12.3 MB (12332313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a727c115ac8ab0db7a722e49e73f4e2396e0cde164493716f6db62dd017f96b3`  
		Last Modified: Sat, 12 Dec 2026 13:29:58 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98edc65240cc85814a75d4975d9a6032c63ee3f470463f5612afb3040ced6d69`  
		Last Modified: Sat, 12 Dec 2026 13:29:58 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3` - unknown; unknown

```console
$ docker pull registry@sha256:b30001dabee0a7b0a493b4ff320d7718dcdd1667b20b61e9ab88eb34f8430937
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **258.5 KB (258513 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e33f3704143d4e75acbb8ba88023f4cb788c5cdd8450638ed15365965566c2b6`

```dockerfile
```

-	Layers:
	-	`sha256:c7a8f9dd430e3bbb73b0b3ba5f3d364fca9f6cd8c99bbf47c4a40a7326ae0d25`  
		Last Modified: Sat, 12 Dec 2026 13:29:58 GMT  
		Size: 244.1 KB (244142 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e0c437013706830cd6b295418dcfb69f5d180de9df07bce9a6feb0264eef2050`  
		Last Modified: Sat, 12 Dec 2026 13:29:58 GMT  
		Size: 14.4 KB (14371 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3` - linux; s390x

```console
$ docker pull registry@sha256:13096651463caa642058d8fabb18f1588f350ea526da141e0ccac09ed196a528
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.6 MB (16596921 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:32c1f6f44676a248822f7681724c0feb236456df72ff57d3d996e1f84099b762`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:58:13 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 16 Dec 2026 03:58:14 GMT
RUN set -eux; 	version='3.1.4'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='e8bca42afb26203cab3c82dff2fafdc043d8d7e58e01171fa1726162a4f7d24e' ;; 		aarch64) arch='arm64';   sha256='5354f954868bf14072f9720d284fa52329ac281339ef427ba844d416935f1bc6' ;; 		armhf)   arch='armv6';   sha256='aa5a20f84d30a1262a1d8e7e055dcbaba5ad6563e1938e959ac30711f49fc3fa' ;; 		armv7)   arch='armv7';   sha256='b05aada64e6a5491e37bb8fb8346c7536a6a16d9ae40d39f7d249d43117c2317' ;; 		ppc64le) arch='ppc64le'; sha256='8025505cd5951afda9c001d633902c394692a2fbaa48a3b31abc5dec6915af37' ;; 		s390x)   arch='s390x';   sha256='3fed8bc3fd31493a1ede56708fc94f128dc89713a2642c1a9b2ffdb375159448' ;; 		riscv64) arch='riscv64'; sha256='e7ee8c9290af051b73cde5ba01969d5a3d35f48fc3cb3a3bbdd76c1bb0f23f31' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Wed, 16 Dec 2026 03:58:15 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Wed, 16 Dec 2026 03:58:15 GMT
ENV OTEL_TRACES_EXPORTER=none
# Wed, 16 Dec 2026 03:58:15 GMT
VOLUME [/var/lib/registry]
# Wed, 16 Dec 2026 03:58:15 GMT
EXPOSE map[5000/tcp:{}]
# Wed, 16 Dec 2026 03:58:15 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 03:58:15 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 03:58:15 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:04f9689cd56bde4eb2cd5c36659083817946d3b51e6cb3e164b10eeacd3c4b96`  
		Last Modified: Wed, 16 Dec 2026 03:58:28 GMT  
		Size: 245.6 KB (245570 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1315e7de30a0e73405f5fc3c3bdc6bec31f8340dedd4ed357bdfaefdae89baae`  
		Last Modified: Wed, 16 Dec 2026 03:58:28 GMT  
		Size: 12.6 MB (12617695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6418753f724afbb47694da8bc51668108ddc3d611c5a223afea3d33cdac6fa57`  
		Last Modified: Wed, 16 Dec 2026 03:58:28 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3162716a94410a78f851c0b733520856a02a618f77b8ede4b8a44c70eb2b98f1`  
		Last Modified: Wed, 16 Dec 2026 03:58:28 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3` - unknown; unknown

```console
$ docker pull registry@sha256:6c151fdd26b28e03a98cac6db233af9595be7446b732b86510e0b4920670a51c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **379.6 KB (379594 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f02ec977aa32a63e3c94138e56babd2522fc508a3cf6ef263e03a79944541c64`

```dockerfile
```

-	Layers:
	-	`sha256:1b7621af7d5f48d5eccd918873aee8648fa3dc9b5fc8a1bf804f22d8a04bf4fa`  
		Last Modified: Wed, 16 Dec 2026 03:58:28 GMT  
		Size: 365.3 KB (365269 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d657b406030b2fdab2b03a5456ec3d00b044cb9534e01b762fa375b413f5b6aa`  
		Last Modified: Wed, 16 Dec 2026 03:58:28 GMT  
		Size: 14.3 KB (14325 bytes)  
		MIME: application/vnd.in-toto+json

## `registry:3.1`

```console
$ docker pull registry@sha256:f7f2ef46e524502a084096c8ed6dbc8c01e5728d5997642d9563bb4a8fc3338d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 14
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
	-	linux; riscv64
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `registry:3.1` - linux; amd64

```console
$ docker pull registry@sha256:d0fc43ca211844e3b8a41aed0c6c5c98306d4766d550d105e75b76b4a3a7c684
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.2 MB (17160308 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9615db73ee6455f5a796924870ca1b8c867d57756e0c82691be132d2b1f6574e`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:23:57 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 16 Dec 2026 02:23:57 GMT
RUN set -eux; 	version='3.1.4'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='e8bca42afb26203cab3c82dff2fafdc043d8d7e58e01171fa1726162a4f7d24e' ;; 		aarch64) arch='arm64';   sha256='5354f954868bf14072f9720d284fa52329ac281339ef427ba844d416935f1bc6' ;; 		armhf)   arch='armv6';   sha256='aa5a20f84d30a1262a1d8e7e055dcbaba5ad6563e1938e959ac30711f49fc3fa' ;; 		armv7)   arch='armv7';   sha256='b05aada64e6a5491e37bb8fb8346c7536a6a16d9ae40d39f7d249d43117c2317' ;; 		ppc64le) arch='ppc64le'; sha256='8025505cd5951afda9c001d633902c394692a2fbaa48a3b31abc5dec6915af37' ;; 		s390x)   arch='s390x';   sha256='3fed8bc3fd31493a1ede56708fc94f128dc89713a2642c1a9b2ffdb375159448' ;; 		riscv64) arch='riscv64'; sha256='e7ee8c9290af051b73cde5ba01969d5a3d35f48fc3cb3a3bbdd76c1bb0f23f31' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Wed, 16 Dec 2026 02:23:57 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Wed, 16 Dec 2026 02:23:58 GMT
ENV OTEL_TRACES_EXPORTER=none
# Wed, 16 Dec 2026 02:23:58 GMT
VOLUME [/var/lib/registry]
# Wed, 16 Dec 2026 02:23:58 GMT
EXPOSE map[5000/tcp:{}]
# Wed, 16 Dec 2026 02:23:58 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:23:58 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 02:23:58 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4af416520b6a5b613ef975e7395c2a23fc65b68f0181e122b0449f7337534c4`  
		Last Modified: Wed, 16 Dec 2026 02:24:05 GMT  
		Size: 244.5 KB (244469 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9bf56d94e40a0ae65fbd095e7a8fc20ed5de564d39d2513398ac9005539fe3a3`  
		Last Modified: Wed, 16 Dec 2026 02:24:05 GMT  
		Size: 13.0 MB (13041413 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2966b2662943a078e81dcbce00fa1c697fb855cabf12f54e19f3d4eec2de9473`  
		Last Modified: Wed, 16 Dec 2026 02:24:05 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0173da0e7a316d55c9f19a4df08cfc253c2a568296d5caceacd5c78b12ec9b2`  
		Last Modified: Wed, 16 Dec 2026 02:24:05 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1` - unknown; unknown

```console
$ docker pull registry@sha256:63c59a65a83abfa918c00a8541a9fb19afa2d27f829ab6dbf21e96631704321e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **379.5 KB (379471 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:150921f5a8a57f939299767b61eca2ac67860f35086497fb44c22cc1f7ed64d1`

```dockerfile
```

-	Layers:
	-	`sha256:d2541d557120b109bfda3b8c6db84998ef0cf8939b6ec9e5b365e421796567bc`  
		Last Modified: Wed, 16 Dec 2026 02:24:05 GMT  
		Size: 365.1 KB (365146 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1978774db88a52fd047ac6c7382bc6cd141bb19be89b68230f60a836f2253028`  
		Last Modified: Wed, 16 Dec 2026 02:24:05 GMT  
		Size: 14.3 KB (14325 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3.1` - linux; arm variant v6

```console
$ docker pull registry@sha256:fbce4860e8cdde99e96efc4d5b1b6e0c51a19606ae1a00c4db991bf4a258e66b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.2 MB (16205452 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7cfba4eefde57231ee1d2cbb1248f69d12d25c16fa4337c7cd22e0bc46ef924a`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 17:45:34 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 09 Dec 2026 17:45:36 GMT
RUN set -eux; 	version='3.1.4'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='e8bca42afb26203cab3c82dff2fafdc043d8d7e58e01171fa1726162a4f7d24e' ;; 		aarch64) arch='arm64';   sha256='5354f954868bf14072f9720d284fa52329ac281339ef427ba844d416935f1bc6' ;; 		armhf)   arch='armv6';   sha256='aa5a20f84d30a1262a1d8e7e055dcbaba5ad6563e1938e959ac30711f49fc3fa' ;; 		armv7)   arch='armv7';   sha256='b05aada64e6a5491e37bb8fb8346c7536a6a16d9ae40d39f7d249d43117c2317' ;; 		ppc64le) arch='ppc64le'; sha256='8025505cd5951afda9c001d633902c394692a2fbaa48a3b31abc5dec6915af37' ;; 		s390x)   arch='s390x';   sha256='3fed8bc3fd31493a1ede56708fc94f128dc89713a2642c1a9b2ffdb375159448' ;; 		riscv64) arch='riscv64'; sha256='e7ee8c9290af051b73cde5ba01969d5a3d35f48fc3cb3a3bbdd76c1bb0f23f31' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Wed, 09 Dec 2026 17:45:36 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Wed, 09 Dec 2026 17:45:37 GMT
ENV OTEL_TRACES_EXPORTER=none
# Wed, 09 Dec 2026 17:45:37 GMT
VOLUME [/var/lib/registry]
# Wed, 09 Dec 2026 17:45:37 GMT
EXPOSE map[5000/tcp:{}]
# Wed, 09 Dec 2026 17:45:37 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 09 Dec 2026 17:45:37 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 09 Dec 2026 17:45:37 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23804d62e974a597b5890a19940b9bcc3ecd71a5a6670d8f55f72b64e47a42d9`  
		Last Modified: Wed, 09 Dec 2026 17:45:42 GMT  
		Size: 245.6 KB (245587 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d985379951882720a3f3f94a6eeb52bbcd03a3a8b1c51f921af9b6edcb52270`  
		Last Modified: Wed, 09 Dec 2026 17:45:42 GMT  
		Size: 12.4 MB (12381050 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97f588a5d858fa5b711d2700a8c7d8c24a87147ef7c88e872beb133534650ce6`  
		Last Modified: Wed, 09 Dec 2026 17:45:42 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e0fb25d148956edefa141a98549366f3e0ea29c271b6cf48fff893f925a7549e`  
		Last Modified: Wed, 09 Dec 2026 17:45:42 GMT  
		Size: 214.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1` - unknown; unknown

```console
$ docker pull registry@sha256:5dff77dd150b4515c4818345561cab874026852cc0129baf8ee70b75474dd570
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.2 KB (14203 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1c3ac0a208c1ac47c890f2f710b0f55d510883445d69af67d1911380f36f6236`

```dockerfile
```

-	Layers:
	-	`sha256:12c9b8c4aa2205e3783a307ceefb231e52ead42fbe70072006beb6c66cd08893`  
		Last Modified: Wed, 09 Dec 2026 17:45:42 GMT  
		Size: 14.2 KB (14203 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3.1` - linux; arm variant v7

```console
$ docker pull registry@sha256:b4f214f5e54da4e94cf7208bb57a742ab39619a3f391a19264f28c969af6e20e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.9 MB (15899302 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ca0f7f3d00e9a492f58e3edec959259cd592c3799090c16b8976e2f67c61af16`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 17:45:58 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 09 Dec 2026 17:46:00 GMT
RUN set -eux; 	version='3.1.4'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='e8bca42afb26203cab3c82dff2fafdc043d8d7e58e01171fa1726162a4f7d24e' ;; 		aarch64) arch='arm64';   sha256='5354f954868bf14072f9720d284fa52329ac281339ef427ba844d416935f1bc6' ;; 		armhf)   arch='armv6';   sha256='aa5a20f84d30a1262a1d8e7e055dcbaba5ad6563e1938e959ac30711f49fc3fa' ;; 		armv7)   arch='armv7';   sha256='b05aada64e6a5491e37bb8fb8346c7536a6a16d9ae40d39f7d249d43117c2317' ;; 		ppc64le) arch='ppc64le'; sha256='8025505cd5951afda9c001d633902c394692a2fbaa48a3b31abc5dec6915af37' ;; 		s390x)   arch='s390x';   sha256='3fed8bc3fd31493a1ede56708fc94f128dc89713a2642c1a9b2ffdb375159448' ;; 		riscv64) arch='riscv64'; sha256='e7ee8c9290af051b73cde5ba01969d5a3d35f48fc3cb3a3bbdd76c1bb0f23f31' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Wed, 09 Dec 2026 17:46:00 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Wed, 09 Dec 2026 17:46:00 GMT
ENV OTEL_TRACES_EXPORTER=none
# Wed, 09 Dec 2026 17:46:00 GMT
VOLUME [/var/lib/registry]
# Wed, 09 Dec 2026 17:46:00 GMT
EXPOSE map[5000/tcp:{}]
# Wed, 09 Dec 2026 17:46:00 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 09 Dec 2026 17:46:00 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 09 Dec 2026 17:46:00 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d59a05cfeb3fc7a82dc25c80eb2f538635498c4bf184e9c566b47d64613588e6`  
		Last Modified: Wed, 09 Dec 2026 17:46:09 GMT  
		Size: 244.5 KB (244522 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f55a3f0b42856415bc82ba83a43e1141255881c3ed9001e16a2e7e05e9f06805`  
		Last Modified: Wed, 09 Dec 2026 17:46:09 GMT  
		Size: 12.4 MB (12368653 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d3bada9c7118db931cdbc3f5eca7781d8582db8efb4384cc021ef4871a1c996`  
		Last Modified: Wed, 09 Dec 2026 17:46:08 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3a0302f0f136143593a1d918e622b1f29298e303eaa2ba8a847ba5fefa2d4f6`  
		Last Modified: Wed, 09 Dec 2026 17:46:09 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1` - unknown; unknown

```console
$ docker pull registry@sha256:00d048dc36dc07a57c1350435531cc54c64c35949a7e470c4729478a6d8a558e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **258.6 KB (258565 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f35568122a00915110348a79956c23b1262167aa887fc5aea20ce710e12d101d`

```dockerfile
```

-	Layers:
	-	`sha256:b14ba5e3b75b53047d86cab8b885c92f60650b9890929448fa1dcfdfb708514a`  
		Last Modified: Wed, 09 Dec 2026 17:46:09 GMT  
		Size: 244.1 KB (244149 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:65a70ab6bbb7712580319e9f86308afee5c64eeb39f0cee03505bbb1905b80b0`  
		Last Modified: Wed, 09 Dec 2026 17:46:08 GMT  
		Size: 14.4 KB (14416 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3.1` - linux; arm64 variant v8

```console
$ docker pull registry@sha256:12671794dcd871ebe9a56e4d9f7082b617ed0ca79cb68f825b1158761d30da86
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.2 MB (16244967 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:31fa26cacd4e7ee4e4632c36a379f6c6cf5eadb8d79bdfe555e720e1fbd4dbf3`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:25:12 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 16 Dec 2026 02:25:13 GMT
RUN set -eux; 	version='3.1.4'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='e8bca42afb26203cab3c82dff2fafdc043d8d7e58e01171fa1726162a4f7d24e' ;; 		aarch64) arch='arm64';   sha256='5354f954868bf14072f9720d284fa52329ac281339ef427ba844d416935f1bc6' ;; 		armhf)   arch='armv6';   sha256='aa5a20f84d30a1262a1d8e7e055dcbaba5ad6563e1938e959ac30711f49fc3fa' ;; 		armv7)   arch='armv7';   sha256='b05aada64e6a5491e37bb8fb8346c7536a6a16d9ae40d39f7d249d43117c2317' ;; 		ppc64le) arch='ppc64le'; sha256='8025505cd5951afda9c001d633902c394692a2fbaa48a3b31abc5dec6915af37' ;; 		s390x)   arch='s390x';   sha256='3fed8bc3fd31493a1ede56708fc94f128dc89713a2642c1a9b2ffdb375159448' ;; 		riscv64) arch='riscv64'; sha256='e7ee8c9290af051b73cde5ba01969d5a3d35f48fc3cb3a3bbdd76c1bb0f23f31' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Wed, 16 Dec 2026 02:25:13 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Wed, 16 Dec 2026 02:25:13 GMT
ENV OTEL_TRACES_EXPORTER=none
# Wed, 16 Dec 2026 02:25:13 GMT
VOLUME [/var/lib/registry]
# Wed, 16 Dec 2026 02:25:13 GMT
EXPOSE map[5000/tcp:{}]
# Wed, 16 Dec 2026 02:25:13 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:25:13 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 02:25:13 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab41a2fbb50ac5049b8a89374343abeaef73c9f6ec7a84a87d8052014552ff09`  
		Last Modified: Wed, 16 Dec 2026 02:25:20 GMT  
		Size: 247.0 KB (246958 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a8dbb74678558a2c6eb706d81bbaa164a96e1209238771f6222fa53fe900fcc`  
		Last Modified: Wed, 16 Dec 2026 02:25:21 GMT  
		Size: 11.8 MB (11788190 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:912d260b4e0526335e316f20ca3f69d7686aaf1bfd8f18331dc8d9374b6b766d`  
		Last Modified: Wed, 16 Dec 2026 02:25:20 GMT  
		Size: 395.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fb8d111971f264e0a2e3ef53b539c059d288ca7040df9cf1655b3e81e76a41a`  
		Last Modified: Wed, 16 Dec 2026 02:25:20 GMT  
		Size: 212.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1` - unknown; unknown

```console
$ docker pull registry@sha256:ec6d08c98fe3cb9fa944a7c6d2b43189f75f36a37c442642f5c7b35bac63a99b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **379.0 KB (379018 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:10733eef901fe45f94479a4857c57e322097ed23fa17f3cba8252a92020d3860`

```dockerfile
```

-	Layers:
	-	`sha256:1b3ec64c4431c4b5b08caeaa082b651fbb98c3d650e05aab8cc2cd9cc92ccff9`  
		Last Modified: Wed, 16 Dec 2026 02:25:20 GMT  
		Size: 364.6 KB (364575 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:25bb6c772862e269ab86e646a7c09022fdfe6ba8067bffdefd17f09e02513b0b`  
		Last Modified: Wed, 16 Dec 2026 02:25:20 GMT  
		Size: 14.4 KB (14443 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3.1` - linux; ppc64le

```console
$ docker pull registry@sha256:4ebc5777a776a5433403cd198d09b458fa1116af675e590a87232ea03c663a60
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.9 MB (15858360 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9138278393fda783066eaa6d7224cd68dcc4f230b3473d72073412a2c958bbbe`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Fri, 04 Dec 2026 01:46:28 GMT
ADD alpine-minirootfs-3.25.0-ppc64le.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:46:28 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:30:42 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 09 Dec 2026 17:46:16 GMT
RUN set -eux; 	version='3.1.4'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='e8bca42afb26203cab3c82dff2fafdc043d8d7e58e01171fa1726162a4f7d24e' ;; 		aarch64) arch='arm64';   sha256='5354f954868bf14072f9720d284fa52329ac281339ef427ba844d416935f1bc6' ;; 		armhf)   arch='armv6';   sha256='aa5a20f84d30a1262a1d8e7e055dcbaba5ad6563e1938e959ac30711f49fc3fa' ;; 		armv7)   arch='armv7';   sha256='b05aada64e6a5491e37bb8fb8346c7536a6a16d9ae40d39f7d249d43117c2317' ;; 		ppc64le) arch='ppc64le'; sha256='8025505cd5951afda9c001d633902c394692a2fbaa48a3b31abc5dec6915af37' ;; 		s390x)   arch='s390x';   sha256='3fed8bc3fd31493a1ede56708fc94f128dc89713a2642c1a9b2ffdb375159448' ;; 		riscv64) arch='riscv64'; sha256='e7ee8c9290af051b73cde5ba01969d5a3d35f48fc3cb3a3bbdd76c1bb0f23f31' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Wed, 09 Dec 2026 17:46:16 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Wed, 09 Dec 2026 17:46:16 GMT
ENV OTEL_TRACES_EXPORTER=none
# Wed, 09 Dec 2026 17:46:16 GMT
VOLUME [/var/lib/registry]
# Wed, 09 Dec 2026 17:46:16 GMT
EXPOSE map[5000/tcp:{}]
# Wed, 09 Dec 2026 17:46:16 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 09 Dec 2026 17:46:16 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 09 Dec 2026 17:46:16 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:27566861a3922d00c54c643ab0ecde690b5e51cfc5481300eed1d56fdbc4a6d9`  
		Last Modified: Fri, 04 Dec 2026 01:46:40 GMT  
		Size: 3.8 MB (3837217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5674abfe7def01239d68359c6b03e14f84502290df85b8257cd788d05b9ace2f`  
		Last Modified: Tue, 08 Dec 2026 18:31:15 GMT  
		Size: 247.4 KB (247367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e693773da06f76f1b12d42d3e72d9560504467cf92d63637e18e54a39ea0873`  
		Last Modified: Wed, 09 Dec 2026 17:46:33 GMT  
		Size: 11.8 MB (11773168 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:787ba68fe2045e04174e69212465d0f3159dc791f10181a5eda126c35e12f99c`  
		Last Modified: Wed, 09 Dec 2026 17:46:32 GMT  
		Size: 395.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7aecebbe0e93ec9bc25e5c6bbe51adc389660e2df57969ff1eb8a1580bb24bd`  
		Last Modified: Wed, 09 Dec 2026 17:46:32 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1` - unknown; unknown

```console
$ docker pull registry@sha256:591acf5edf0e766f1c39357f4396a34609e23151f2a3d8e43b5ccd84d3d681c1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **258.5 KB (258517 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a0f41ad9265c3c162236e71b22a1b5db4ae83ee3dd8d824d2fd73e2cdad1a41a`

```dockerfile
```

-	Layers:
	-	`sha256:893b8557c7ff41f9364edbe646bcc0a31bb5dfefafd72f91f74ff651f30e0a66`  
		Last Modified: Wed, 09 Dec 2026 17:46:32 GMT  
		Size: 244.1 KB (244146 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:37339752449bfa7c5a60e398eda7642ec1425f8aceb0040b8cb038769e021af9`  
		Last Modified: Wed, 09 Dec 2026 17:46:32 GMT  
		Size: 14.4 KB (14371 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3.1` - linux; riscv64

```console
$ docker pull registry@sha256:4b993d11826e2d8f1144ac4619d7b705cc66e631ce475ca475745bd6efc80f83
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.2 MB (16173803 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b65ff0d7c6f7888299c12be808e9d365842b128ef0ae8e399568f750ed71c2f2`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Fri, 04 Dec 2026 03:17:46 GMT
ADD alpine-minirootfs-3.25.0-riscv64.tar.gz / # buildkit
# Fri, 04 Dec 2026 03:17:46 GMT
CMD ["/bin/sh"]
# Fri, 11 Dec 2026 07:24:11 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Sat, 12 Dec 2026 13:28:57 GMT
RUN set -eux; 	version='3.1.4'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='e8bca42afb26203cab3c82dff2fafdc043d8d7e58e01171fa1726162a4f7d24e' ;; 		aarch64) arch='arm64';   sha256='5354f954868bf14072f9720d284fa52329ac281339ef427ba844d416935f1bc6' ;; 		armhf)   arch='armv6';   sha256='aa5a20f84d30a1262a1d8e7e055dcbaba5ad6563e1938e959ac30711f49fc3fa' ;; 		armv7)   arch='armv7';   sha256='b05aada64e6a5491e37bb8fb8346c7536a6a16d9ae40d39f7d249d43117c2317' ;; 		ppc64le) arch='ppc64le'; sha256='8025505cd5951afda9c001d633902c394692a2fbaa48a3b31abc5dec6915af37' ;; 		s390x)   arch='s390x';   sha256='3fed8bc3fd31493a1ede56708fc94f128dc89713a2642c1a9b2ffdb375159448' ;; 		riscv64) arch='riscv64'; sha256='e7ee8c9290af051b73cde5ba01969d5a3d35f48fc3cb3a3bbdd76c1bb0f23f31' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Sat, 12 Dec 2026 13:28:57 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Sat, 12 Dec 2026 13:28:57 GMT
ENV OTEL_TRACES_EXPORTER=none
# Sat, 12 Dec 2026 13:28:57 GMT
VOLUME [/var/lib/registry]
# Sat, 12 Dec 2026 13:28:57 GMT
EXPOSE map[5000/tcp:{}]
# Sat, 12 Dec 2026 13:28:57 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 12 Dec 2026 13:28:57 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 12 Dec 2026 13:28:57 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:0d1701ffbb80f163afe2631dd823ed5785e7db0144464aaf85b3838326ae8d5b`  
		Last Modified: Fri, 04 Dec 2026 03:18:21 GMT  
		Size: 3.6 MB (3595988 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cf3b60b82fc07f5f3182d3eb498b6ebf54ecd93db01bff1fd257d805f216e21`  
		Last Modified: Fri, 11 Dec 2026 07:26:41 GMT  
		Size: 244.9 KB (244893 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aaf4a8b5322d47e7aeb91aade801bb3d316b2f6bba9a96a0736a6e6b9b23ddc3`  
		Last Modified: Sat, 12 Dec 2026 13:30:00 GMT  
		Size: 12.3 MB (12332313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a727c115ac8ab0db7a722e49e73f4e2396e0cde164493716f6db62dd017f96b3`  
		Last Modified: Sat, 12 Dec 2026 13:29:58 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98edc65240cc85814a75d4975d9a6032c63ee3f470463f5612afb3040ced6d69`  
		Last Modified: Sat, 12 Dec 2026 13:29:58 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1` - unknown; unknown

```console
$ docker pull registry@sha256:b30001dabee0a7b0a493b4ff320d7718dcdd1667b20b61e9ab88eb34f8430937
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **258.5 KB (258513 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e33f3704143d4e75acbb8ba88023f4cb788c5cdd8450638ed15365965566c2b6`

```dockerfile
```

-	Layers:
	-	`sha256:c7a8f9dd430e3bbb73b0b3ba5f3d364fca9f6cd8c99bbf47c4a40a7326ae0d25`  
		Last Modified: Sat, 12 Dec 2026 13:29:58 GMT  
		Size: 244.1 KB (244142 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e0c437013706830cd6b295418dcfb69f5d180de9df07bce9a6feb0264eef2050`  
		Last Modified: Sat, 12 Dec 2026 13:29:58 GMT  
		Size: 14.4 KB (14371 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3.1` - linux; s390x

```console
$ docker pull registry@sha256:13096651463caa642058d8fabb18f1588f350ea526da141e0ccac09ed196a528
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.6 MB (16596921 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:32c1f6f44676a248822f7681724c0feb236456df72ff57d3d996e1f84099b762`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:58:13 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 16 Dec 2026 03:58:14 GMT
RUN set -eux; 	version='3.1.4'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='e8bca42afb26203cab3c82dff2fafdc043d8d7e58e01171fa1726162a4f7d24e' ;; 		aarch64) arch='arm64';   sha256='5354f954868bf14072f9720d284fa52329ac281339ef427ba844d416935f1bc6' ;; 		armhf)   arch='armv6';   sha256='aa5a20f84d30a1262a1d8e7e055dcbaba5ad6563e1938e959ac30711f49fc3fa' ;; 		armv7)   arch='armv7';   sha256='b05aada64e6a5491e37bb8fb8346c7536a6a16d9ae40d39f7d249d43117c2317' ;; 		ppc64le) arch='ppc64le'; sha256='8025505cd5951afda9c001d633902c394692a2fbaa48a3b31abc5dec6915af37' ;; 		s390x)   arch='s390x';   sha256='3fed8bc3fd31493a1ede56708fc94f128dc89713a2642c1a9b2ffdb375159448' ;; 		riscv64) arch='riscv64'; sha256='e7ee8c9290af051b73cde5ba01969d5a3d35f48fc3cb3a3bbdd76c1bb0f23f31' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Wed, 16 Dec 2026 03:58:15 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Wed, 16 Dec 2026 03:58:15 GMT
ENV OTEL_TRACES_EXPORTER=none
# Wed, 16 Dec 2026 03:58:15 GMT
VOLUME [/var/lib/registry]
# Wed, 16 Dec 2026 03:58:15 GMT
EXPOSE map[5000/tcp:{}]
# Wed, 16 Dec 2026 03:58:15 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 03:58:15 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 03:58:15 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:04f9689cd56bde4eb2cd5c36659083817946d3b51e6cb3e164b10eeacd3c4b96`  
		Last Modified: Wed, 16 Dec 2026 03:58:28 GMT  
		Size: 245.6 KB (245570 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1315e7de30a0e73405f5fc3c3bdc6bec31f8340dedd4ed357bdfaefdae89baae`  
		Last Modified: Wed, 16 Dec 2026 03:58:28 GMT  
		Size: 12.6 MB (12617695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6418753f724afbb47694da8bc51668108ddc3d611c5a223afea3d33cdac6fa57`  
		Last Modified: Wed, 16 Dec 2026 03:58:28 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3162716a94410a78f851c0b733520856a02a618f77b8ede4b8a44c70eb2b98f1`  
		Last Modified: Wed, 16 Dec 2026 03:58:28 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1` - unknown; unknown

```console
$ docker pull registry@sha256:6c151fdd26b28e03a98cac6db233af9595be7446b732b86510e0b4920670a51c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **379.6 KB (379594 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f02ec977aa32a63e3c94138e56babd2522fc508a3cf6ef263e03a79944541c64`

```dockerfile
```

-	Layers:
	-	`sha256:1b7621af7d5f48d5eccd918873aee8648fa3dc9b5fc8a1bf804f22d8a04bf4fa`  
		Last Modified: Wed, 16 Dec 2026 03:58:28 GMT  
		Size: 365.3 KB (365269 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d657b406030b2fdab2b03a5456ec3d00b044cb9534e01b762fa375b413f5b6aa`  
		Last Modified: Wed, 16 Dec 2026 03:58:28 GMT  
		Size: 14.3 KB (14325 bytes)  
		MIME: application/vnd.in-toto+json

## `registry:3.1.4`

```console
$ docker pull registry@sha256:f7f2ef46e524502a084096c8ed6dbc8c01e5728d5997642d9563bb4a8fc3338d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 14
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
	-	linux; riscv64
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `registry:3.1.4` - linux; amd64

```console
$ docker pull registry@sha256:d0fc43ca211844e3b8a41aed0c6c5c98306d4766d550d105e75b76b4a3a7c684
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.2 MB (17160308 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9615db73ee6455f5a796924870ca1b8c867d57756e0c82691be132d2b1f6574e`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:23:57 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 16 Dec 2026 02:23:57 GMT
RUN set -eux; 	version='3.1.4'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='e8bca42afb26203cab3c82dff2fafdc043d8d7e58e01171fa1726162a4f7d24e' ;; 		aarch64) arch='arm64';   sha256='5354f954868bf14072f9720d284fa52329ac281339ef427ba844d416935f1bc6' ;; 		armhf)   arch='armv6';   sha256='aa5a20f84d30a1262a1d8e7e055dcbaba5ad6563e1938e959ac30711f49fc3fa' ;; 		armv7)   arch='armv7';   sha256='b05aada64e6a5491e37bb8fb8346c7536a6a16d9ae40d39f7d249d43117c2317' ;; 		ppc64le) arch='ppc64le'; sha256='8025505cd5951afda9c001d633902c394692a2fbaa48a3b31abc5dec6915af37' ;; 		s390x)   arch='s390x';   sha256='3fed8bc3fd31493a1ede56708fc94f128dc89713a2642c1a9b2ffdb375159448' ;; 		riscv64) arch='riscv64'; sha256='e7ee8c9290af051b73cde5ba01969d5a3d35f48fc3cb3a3bbdd76c1bb0f23f31' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Wed, 16 Dec 2026 02:23:57 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Wed, 16 Dec 2026 02:23:58 GMT
ENV OTEL_TRACES_EXPORTER=none
# Wed, 16 Dec 2026 02:23:58 GMT
VOLUME [/var/lib/registry]
# Wed, 16 Dec 2026 02:23:58 GMT
EXPOSE map[5000/tcp:{}]
# Wed, 16 Dec 2026 02:23:58 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:23:58 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 02:23:58 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4af416520b6a5b613ef975e7395c2a23fc65b68f0181e122b0449f7337534c4`  
		Last Modified: Wed, 16 Dec 2026 02:24:05 GMT  
		Size: 244.5 KB (244469 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9bf56d94e40a0ae65fbd095e7a8fc20ed5de564d39d2513398ac9005539fe3a3`  
		Last Modified: Wed, 16 Dec 2026 02:24:05 GMT  
		Size: 13.0 MB (13041413 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2966b2662943a078e81dcbce00fa1c697fb855cabf12f54e19f3d4eec2de9473`  
		Last Modified: Wed, 16 Dec 2026 02:24:05 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0173da0e7a316d55c9f19a4df08cfc253c2a568296d5caceacd5c78b12ec9b2`  
		Last Modified: Wed, 16 Dec 2026 02:24:05 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1.4` - unknown; unknown

```console
$ docker pull registry@sha256:63c59a65a83abfa918c00a8541a9fb19afa2d27f829ab6dbf21e96631704321e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **379.5 KB (379471 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:150921f5a8a57f939299767b61eca2ac67860f35086497fb44c22cc1f7ed64d1`

```dockerfile
```

-	Layers:
	-	`sha256:d2541d557120b109bfda3b8c6db84998ef0cf8939b6ec9e5b365e421796567bc`  
		Last Modified: Wed, 16 Dec 2026 02:24:05 GMT  
		Size: 365.1 KB (365146 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1978774db88a52fd047ac6c7382bc6cd141bb19be89b68230f60a836f2253028`  
		Last Modified: Wed, 16 Dec 2026 02:24:05 GMT  
		Size: 14.3 KB (14325 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3.1.4` - linux; arm variant v6

```console
$ docker pull registry@sha256:fbce4860e8cdde99e96efc4d5b1b6e0c51a19606ae1a00c4db991bf4a258e66b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.2 MB (16205452 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7cfba4eefde57231ee1d2cbb1248f69d12d25c16fa4337c7cd22e0bc46ef924a`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 17:45:34 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 09 Dec 2026 17:45:36 GMT
RUN set -eux; 	version='3.1.4'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='e8bca42afb26203cab3c82dff2fafdc043d8d7e58e01171fa1726162a4f7d24e' ;; 		aarch64) arch='arm64';   sha256='5354f954868bf14072f9720d284fa52329ac281339ef427ba844d416935f1bc6' ;; 		armhf)   arch='armv6';   sha256='aa5a20f84d30a1262a1d8e7e055dcbaba5ad6563e1938e959ac30711f49fc3fa' ;; 		armv7)   arch='armv7';   sha256='b05aada64e6a5491e37bb8fb8346c7536a6a16d9ae40d39f7d249d43117c2317' ;; 		ppc64le) arch='ppc64le'; sha256='8025505cd5951afda9c001d633902c394692a2fbaa48a3b31abc5dec6915af37' ;; 		s390x)   arch='s390x';   sha256='3fed8bc3fd31493a1ede56708fc94f128dc89713a2642c1a9b2ffdb375159448' ;; 		riscv64) arch='riscv64'; sha256='e7ee8c9290af051b73cde5ba01969d5a3d35f48fc3cb3a3bbdd76c1bb0f23f31' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Wed, 09 Dec 2026 17:45:36 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Wed, 09 Dec 2026 17:45:37 GMT
ENV OTEL_TRACES_EXPORTER=none
# Wed, 09 Dec 2026 17:45:37 GMT
VOLUME [/var/lib/registry]
# Wed, 09 Dec 2026 17:45:37 GMT
EXPOSE map[5000/tcp:{}]
# Wed, 09 Dec 2026 17:45:37 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 09 Dec 2026 17:45:37 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 09 Dec 2026 17:45:37 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23804d62e974a597b5890a19940b9bcc3ecd71a5a6670d8f55f72b64e47a42d9`  
		Last Modified: Wed, 09 Dec 2026 17:45:42 GMT  
		Size: 245.6 KB (245587 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d985379951882720a3f3f94a6eeb52bbcd03a3a8b1c51f921af9b6edcb52270`  
		Last Modified: Wed, 09 Dec 2026 17:45:42 GMT  
		Size: 12.4 MB (12381050 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97f588a5d858fa5b711d2700a8c7d8c24a87147ef7c88e872beb133534650ce6`  
		Last Modified: Wed, 09 Dec 2026 17:45:42 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e0fb25d148956edefa141a98549366f3e0ea29c271b6cf48fff893f925a7549e`  
		Last Modified: Wed, 09 Dec 2026 17:45:42 GMT  
		Size: 214.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1.4` - unknown; unknown

```console
$ docker pull registry@sha256:5dff77dd150b4515c4818345561cab874026852cc0129baf8ee70b75474dd570
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.2 KB (14203 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1c3ac0a208c1ac47c890f2f710b0f55d510883445d69af67d1911380f36f6236`

```dockerfile
```

-	Layers:
	-	`sha256:12c9b8c4aa2205e3783a307ceefb231e52ead42fbe70072006beb6c66cd08893`  
		Last Modified: Wed, 09 Dec 2026 17:45:42 GMT  
		Size: 14.2 KB (14203 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3.1.4` - linux; arm variant v7

```console
$ docker pull registry@sha256:b4f214f5e54da4e94cf7208bb57a742ab39619a3f391a19264f28c969af6e20e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.9 MB (15899302 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ca0f7f3d00e9a492f58e3edec959259cd592c3799090c16b8976e2f67c61af16`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 17:45:58 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 09 Dec 2026 17:46:00 GMT
RUN set -eux; 	version='3.1.4'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='e8bca42afb26203cab3c82dff2fafdc043d8d7e58e01171fa1726162a4f7d24e' ;; 		aarch64) arch='arm64';   sha256='5354f954868bf14072f9720d284fa52329ac281339ef427ba844d416935f1bc6' ;; 		armhf)   arch='armv6';   sha256='aa5a20f84d30a1262a1d8e7e055dcbaba5ad6563e1938e959ac30711f49fc3fa' ;; 		armv7)   arch='armv7';   sha256='b05aada64e6a5491e37bb8fb8346c7536a6a16d9ae40d39f7d249d43117c2317' ;; 		ppc64le) arch='ppc64le'; sha256='8025505cd5951afda9c001d633902c394692a2fbaa48a3b31abc5dec6915af37' ;; 		s390x)   arch='s390x';   sha256='3fed8bc3fd31493a1ede56708fc94f128dc89713a2642c1a9b2ffdb375159448' ;; 		riscv64) arch='riscv64'; sha256='e7ee8c9290af051b73cde5ba01969d5a3d35f48fc3cb3a3bbdd76c1bb0f23f31' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Wed, 09 Dec 2026 17:46:00 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Wed, 09 Dec 2026 17:46:00 GMT
ENV OTEL_TRACES_EXPORTER=none
# Wed, 09 Dec 2026 17:46:00 GMT
VOLUME [/var/lib/registry]
# Wed, 09 Dec 2026 17:46:00 GMT
EXPOSE map[5000/tcp:{}]
# Wed, 09 Dec 2026 17:46:00 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 09 Dec 2026 17:46:00 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 09 Dec 2026 17:46:00 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d59a05cfeb3fc7a82dc25c80eb2f538635498c4bf184e9c566b47d64613588e6`  
		Last Modified: Wed, 09 Dec 2026 17:46:09 GMT  
		Size: 244.5 KB (244522 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f55a3f0b42856415bc82ba83a43e1141255881c3ed9001e16a2e7e05e9f06805`  
		Last Modified: Wed, 09 Dec 2026 17:46:09 GMT  
		Size: 12.4 MB (12368653 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d3bada9c7118db931cdbc3f5eca7781d8582db8efb4384cc021ef4871a1c996`  
		Last Modified: Wed, 09 Dec 2026 17:46:08 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3a0302f0f136143593a1d918e622b1f29298e303eaa2ba8a847ba5fefa2d4f6`  
		Last Modified: Wed, 09 Dec 2026 17:46:09 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1.4` - unknown; unknown

```console
$ docker pull registry@sha256:00d048dc36dc07a57c1350435531cc54c64c35949a7e470c4729478a6d8a558e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **258.6 KB (258565 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f35568122a00915110348a79956c23b1262167aa887fc5aea20ce710e12d101d`

```dockerfile
```

-	Layers:
	-	`sha256:b14ba5e3b75b53047d86cab8b885c92f60650b9890929448fa1dcfdfb708514a`  
		Last Modified: Wed, 09 Dec 2026 17:46:09 GMT  
		Size: 244.1 KB (244149 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:65a70ab6bbb7712580319e9f86308afee5c64eeb39f0cee03505bbb1905b80b0`  
		Last Modified: Wed, 09 Dec 2026 17:46:08 GMT  
		Size: 14.4 KB (14416 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3.1.4` - linux; arm64 variant v8

```console
$ docker pull registry@sha256:12671794dcd871ebe9a56e4d9f7082b617ed0ca79cb68f825b1158761d30da86
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.2 MB (16244967 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:31fa26cacd4e7ee4e4632c36a379f6c6cf5eadb8d79bdfe555e720e1fbd4dbf3`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:25:12 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 16 Dec 2026 02:25:13 GMT
RUN set -eux; 	version='3.1.4'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='e8bca42afb26203cab3c82dff2fafdc043d8d7e58e01171fa1726162a4f7d24e' ;; 		aarch64) arch='arm64';   sha256='5354f954868bf14072f9720d284fa52329ac281339ef427ba844d416935f1bc6' ;; 		armhf)   arch='armv6';   sha256='aa5a20f84d30a1262a1d8e7e055dcbaba5ad6563e1938e959ac30711f49fc3fa' ;; 		armv7)   arch='armv7';   sha256='b05aada64e6a5491e37bb8fb8346c7536a6a16d9ae40d39f7d249d43117c2317' ;; 		ppc64le) arch='ppc64le'; sha256='8025505cd5951afda9c001d633902c394692a2fbaa48a3b31abc5dec6915af37' ;; 		s390x)   arch='s390x';   sha256='3fed8bc3fd31493a1ede56708fc94f128dc89713a2642c1a9b2ffdb375159448' ;; 		riscv64) arch='riscv64'; sha256='e7ee8c9290af051b73cde5ba01969d5a3d35f48fc3cb3a3bbdd76c1bb0f23f31' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Wed, 16 Dec 2026 02:25:13 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Wed, 16 Dec 2026 02:25:13 GMT
ENV OTEL_TRACES_EXPORTER=none
# Wed, 16 Dec 2026 02:25:13 GMT
VOLUME [/var/lib/registry]
# Wed, 16 Dec 2026 02:25:13 GMT
EXPOSE map[5000/tcp:{}]
# Wed, 16 Dec 2026 02:25:13 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:25:13 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 02:25:13 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab41a2fbb50ac5049b8a89374343abeaef73c9f6ec7a84a87d8052014552ff09`  
		Last Modified: Wed, 16 Dec 2026 02:25:20 GMT  
		Size: 247.0 KB (246958 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a8dbb74678558a2c6eb706d81bbaa164a96e1209238771f6222fa53fe900fcc`  
		Last Modified: Wed, 16 Dec 2026 02:25:21 GMT  
		Size: 11.8 MB (11788190 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:912d260b4e0526335e316f20ca3f69d7686aaf1bfd8f18331dc8d9374b6b766d`  
		Last Modified: Wed, 16 Dec 2026 02:25:20 GMT  
		Size: 395.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fb8d111971f264e0a2e3ef53b539c059d288ca7040df9cf1655b3e81e76a41a`  
		Last Modified: Wed, 16 Dec 2026 02:25:20 GMT  
		Size: 212.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1.4` - unknown; unknown

```console
$ docker pull registry@sha256:ec6d08c98fe3cb9fa944a7c6d2b43189f75f36a37c442642f5c7b35bac63a99b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **379.0 KB (379018 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:10733eef901fe45f94479a4857c57e322097ed23fa17f3cba8252a92020d3860`

```dockerfile
```

-	Layers:
	-	`sha256:1b3ec64c4431c4b5b08caeaa082b651fbb98c3d650e05aab8cc2cd9cc92ccff9`  
		Last Modified: Wed, 16 Dec 2026 02:25:20 GMT  
		Size: 364.6 KB (364575 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:25bb6c772862e269ab86e646a7c09022fdfe6ba8067bffdefd17f09e02513b0b`  
		Last Modified: Wed, 16 Dec 2026 02:25:20 GMT  
		Size: 14.4 KB (14443 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3.1.4` - linux; ppc64le

```console
$ docker pull registry@sha256:4ebc5777a776a5433403cd198d09b458fa1116af675e590a87232ea03c663a60
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.9 MB (15858360 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9138278393fda783066eaa6d7224cd68dcc4f230b3473d72073412a2c958bbbe`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Fri, 04 Dec 2026 01:46:28 GMT
ADD alpine-minirootfs-3.25.0-ppc64le.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:46:28 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:30:42 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 09 Dec 2026 17:46:16 GMT
RUN set -eux; 	version='3.1.4'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='e8bca42afb26203cab3c82dff2fafdc043d8d7e58e01171fa1726162a4f7d24e' ;; 		aarch64) arch='arm64';   sha256='5354f954868bf14072f9720d284fa52329ac281339ef427ba844d416935f1bc6' ;; 		armhf)   arch='armv6';   sha256='aa5a20f84d30a1262a1d8e7e055dcbaba5ad6563e1938e959ac30711f49fc3fa' ;; 		armv7)   arch='armv7';   sha256='b05aada64e6a5491e37bb8fb8346c7536a6a16d9ae40d39f7d249d43117c2317' ;; 		ppc64le) arch='ppc64le'; sha256='8025505cd5951afda9c001d633902c394692a2fbaa48a3b31abc5dec6915af37' ;; 		s390x)   arch='s390x';   sha256='3fed8bc3fd31493a1ede56708fc94f128dc89713a2642c1a9b2ffdb375159448' ;; 		riscv64) arch='riscv64'; sha256='e7ee8c9290af051b73cde5ba01969d5a3d35f48fc3cb3a3bbdd76c1bb0f23f31' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Wed, 09 Dec 2026 17:46:16 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Wed, 09 Dec 2026 17:46:16 GMT
ENV OTEL_TRACES_EXPORTER=none
# Wed, 09 Dec 2026 17:46:16 GMT
VOLUME [/var/lib/registry]
# Wed, 09 Dec 2026 17:46:16 GMT
EXPOSE map[5000/tcp:{}]
# Wed, 09 Dec 2026 17:46:16 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 09 Dec 2026 17:46:16 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 09 Dec 2026 17:46:16 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:27566861a3922d00c54c643ab0ecde690b5e51cfc5481300eed1d56fdbc4a6d9`  
		Last Modified: Fri, 04 Dec 2026 01:46:40 GMT  
		Size: 3.8 MB (3837217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5674abfe7def01239d68359c6b03e14f84502290df85b8257cd788d05b9ace2f`  
		Last Modified: Tue, 08 Dec 2026 18:31:15 GMT  
		Size: 247.4 KB (247367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e693773da06f76f1b12d42d3e72d9560504467cf92d63637e18e54a39ea0873`  
		Last Modified: Wed, 09 Dec 2026 17:46:33 GMT  
		Size: 11.8 MB (11773168 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:787ba68fe2045e04174e69212465d0f3159dc791f10181a5eda126c35e12f99c`  
		Last Modified: Wed, 09 Dec 2026 17:46:32 GMT  
		Size: 395.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7aecebbe0e93ec9bc25e5c6bbe51adc389660e2df57969ff1eb8a1580bb24bd`  
		Last Modified: Wed, 09 Dec 2026 17:46:32 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1.4` - unknown; unknown

```console
$ docker pull registry@sha256:591acf5edf0e766f1c39357f4396a34609e23151f2a3d8e43b5ccd84d3d681c1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **258.5 KB (258517 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a0f41ad9265c3c162236e71b22a1b5db4ae83ee3dd8d824d2fd73e2cdad1a41a`

```dockerfile
```

-	Layers:
	-	`sha256:893b8557c7ff41f9364edbe646bcc0a31bb5dfefafd72f91f74ff651f30e0a66`  
		Last Modified: Wed, 09 Dec 2026 17:46:32 GMT  
		Size: 244.1 KB (244146 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:37339752449bfa7c5a60e398eda7642ec1425f8aceb0040b8cb038769e021af9`  
		Last Modified: Wed, 09 Dec 2026 17:46:32 GMT  
		Size: 14.4 KB (14371 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3.1.4` - linux; riscv64

```console
$ docker pull registry@sha256:4b993d11826e2d8f1144ac4619d7b705cc66e631ce475ca475745bd6efc80f83
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.2 MB (16173803 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b65ff0d7c6f7888299c12be808e9d365842b128ef0ae8e399568f750ed71c2f2`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Fri, 04 Dec 2026 03:17:46 GMT
ADD alpine-minirootfs-3.25.0-riscv64.tar.gz / # buildkit
# Fri, 04 Dec 2026 03:17:46 GMT
CMD ["/bin/sh"]
# Fri, 11 Dec 2026 07:24:11 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Sat, 12 Dec 2026 13:28:57 GMT
RUN set -eux; 	version='3.1.4'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='e8bca42afb26203cab3c82dff2fafdc043d8d7e58e01171fa1726162a4f7d24e' ;; 		aarch64) arch='arm64';   sha256='5354f954868bf14072f9720d284fa52329ac281339ef427ba844d416935f1bc6' ;; 		armhf)   arch='armv6';   sha256='aa5a20f84d30a1262a1d8e7e055dcbaba5ad6563e1938e959ac30711f49fc3fa' ;; 		armv7)   arch='armv7';   sha256='b05aada64e6a5491e37bb8fb8346c7536a6a16d9ae40d39f7d249d43117c2317' ;; 		ppc64le) arch='ppc64le'; sha256='8025505cd5951afda9c001d633902c394692a2fbaa48a3b31abc5dec6915af37' ;; 		s390x)   arch='s390x';   sha256='3fed8bc3fd31493a1ede56708fc94f128dc89713a2642c1a9b2ffdb375159448' ;; 		riscv64) arch='riscv64'; sha256='e7ee8c9290af051b73cde5ba01969d5a3d35f48fc3cb3a3bbdd76c1bb0f23f31' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Sat, 12 Dec 2026 13:28:57 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Sat, 12 Dec 2026 13:28:57 GMT
ENV OTEL_TRACES_EXPORTER=none
# Sat, 12 Dec 2026 13:28:57 GMT
VOLUME [/var/lib/registry]
# Sat, 12 Dec 2026 13:28:57 GMT
EXPOSE map[5000/tcp:{}]
# Sat, 12 Dec 2026 13:28:57 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 12 Dec 2026 13:28:57 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 12 Dec 2026 13:28:57 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:0d1701ffbb80f163afe2631dd823ed5785e7db0144464aaf85b3838326ae8d5b`  
		Last Modified: Fri, 04 Dec 2026 03:18:21 GMT  
		Size: 3.6 MB (3595988 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cf3b60b82fc07f5f3182d3eb498b6ebf54ecd93db01bff1fd257d805f216e21`  
		Last Modified: Fri, 11 Dec 2026 07:26:41 GMT  
		Size: 244.9 KB (244893 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aaf4a8b5322d47e7aeb91aade801bb3d316b2f6bba9a96a0736a6e6b9b23ddc3`  
		Last Modified: Sat, 12 Dec 2026 13:30:00 GMT  
		Size: 12.3 MB (12332313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a727c115ac8ab0db7a722e49e73f4e2396e0cde164493716f6db62dd017f96b3`  
		Last Modified: Sat, 12 Dec 2026 13:29:58 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98edc65240cc85814a75d4975d9a6032c63ee3f470463f5612afb3040ced6d69`  
		Last Modified: Sat, 12 Dec 2026 13:29:58 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1.4` - unknown; unknown

```console
$ docker pull registry@sha256:b30001dabee0a7b0a493b4ff320d7718dcdd1667b20b61e9ab88eb34f8430937
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **258.5 KB (258513 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e33f3704143d4e75acbb8ba88023f4cb788c5cdd8450638ed15365965566c2b6`

```dockerfile
```

-	Layers:
	-	`sha256:c7a8f9dd430e3bbb73b0b3ba5f3d364fca9f6cd8c99bbf47c4a40a7326ae0d25`  
		Last Modified: Sat, 12 Dec 2026 13:29:58 GMT  
		Size: 244.1 KB (244142 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e0c437013706830cd6b295418dcfb69f5d180de9df07bce9a6feb0264eef2050`  
		Last Modified: Sat, 12 Dec 2026 13:29:58 GMT  
		Size: 14.4 KB (14371 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3.1.4` - linux; s390x

```console
$ docker pull registry@sha256:13096651463caa642058d8fabb18f1588f350ea526da141e0ccac09ed196a528
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.6 MB (16596921 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:32c1f6f44676a248822f7681724c0feb236456df72ff57d3d996e1f84099b762`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:58:13 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 16 Dec 2026 03:58:14 GMT
RUN set -eux; 	version='3.1.4'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='e8bca42afb26203cab3c82dff2fafdc043d8d7e58e01171fa1726162a4f7d24e' ;; 		aarch64) arch='arm64';   sha256='5354f954868bf14072f9720d284fa52329ac281339ef427ba844d416935f1bc6' ;; 		armhf)   arch='armv6';   sha256='aa5a20f84d30a1262a1d8e7e055dcbaba5ad6563e1938e959ac30711f49fc3fa' ;; 		armv7)   arch='armv7';   sha256='b05aada64e6a5491e37bb8fb8346c7536a6a16d9ae40d39f7d249d43117c2317' ;; 		ppc64le) arch='ppc64le'; sha256='8025505cd5951afda9c001d633902c394692a2fbaa48a3b31abc5dec6915af37' ;; 		s390x)   arch='s390x';   sha256='3fed8bc3fd31493a1ede56708fc94f128dc89713a2642c1a9b2ffdb375159448' ;; 		riscv64) arch='riscv64'; sha256='e7ee8c9290af051b73cde5ba01969d5a3d35f48fc3cb3a3bbdd76c1bb0f23f31' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Wed, 16 Dec 2026 03:58:15 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Wed, 16 Dec 2026 03:58:15 GMT
ENV OTEL_TRACES_EXPORTER=none
# Wed, 16 Dec 2026 03:58:15 GMT
VOLUME [/var/lib/registry]
# Wed, 16 Dec 2026 03:58:15 GMT
EXPOSE map[5000/tcp:{}]
# Wed, 16 Dec 2026 03:58:15 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 03:58:15 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 03:58:15 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:04f9689cd56bde4eb2cd5c36659083817946d3b51e6cb3e164b10eeacd3c4b96`  
		Last Modified: Wed, 16 Dec 2026 03:58:28 GMT  
		Size: 245.6 KB (245570 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1315e7de30a0e73405f5fc3c3bdc6bec31f8340dedd4ed357bdfaefdae89baae`  
		Last Modified: Wed, 16 Dec 2026 03:58:28 GMT  
		Size: 12.6 MB (12617695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6418753f724afbb47694da8bc51668108ddc3d611c5a223afea3d33cdac6fa57`  
		Last Modified: Wed, 16 Dec 2026 03:58:28 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3162716a94410a78f851c0b733520856a02a618f77b8ede4b8a44c70eb2b98f1`  
		Last Modified: Wed, 16 Dec 2026 03:58:28 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1.4` - unknown; unknown

```console
$ docker pull registry@sha256:6c151fdd26b28e03a98cac6db233af9595be7446b732b86510e0b4920670a51c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **379.6 KB (379594 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f02ec977aa32a63e3c94138e56babd2522fc508a3cf6ef263e03a79944541c64`

```dockerfile
```

-	Layers:
	-	`sha256:1b7621af7d5f48d5eccd918873aee8648fa3dc9b5fc8a1bf804f22d8a04bf4fa`  
		Last Modified: Wed, 16 Dec 2026 03:58:28 GMT  
		Size: 365.3 KB (365269 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d657b406030b2fdab2b03a5456ec3d00b044cb9534e01b762fa375b413f5b6aa`  
		Last Modified: Wed, 16 Dec 2026 03:58:28 GMT  
		Size: 14.3 KB (14325 bytes)  
		MIME: application/vnd.in-toto+json

## `registry:latest`

```console
$ docker pull registry@sha256:f7f2ef46e524502a084096c8ed6dbc8c01e5728d5997642d9563bb4a8fc3338d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 14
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
	-	linux; riscv64
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `registry:latest` - linux; amd64

```console
$ docker pull registry@sha256:d0fc43ca211844e3b8a41aed0c6c5c98306d4766d550d105e75b76b4a3a7c684
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.2 MB (17160308 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9615db73ee6455f5a796924870ca1b8c867d57756e0c82691be132d2b1f6574e`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:23:57 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 16 Dec 2026 02:23:57 GMT
RUN set -eux; 	version='3.1.4'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='e8bca42afb26203cab3c82dff2fafdc043d8d7e58e01171fa1726162a4f7d24e' ;; 		aarch64) arch='arm64';   sha256='5354f954868bf14072f9720d284fa52329ac281339ef427ba844d416935f1bc6' ;; 		armhf)   arch='armv6';   sha256='aa5a20f84d30a1262a1d8e7e055dcbaba5ad6563e1938e959ac30711f49fc3fa' ;; 		armv7)   arch='armv7';   sha256='b05aada64e6a5491e37bb8fb8346c7536a6a16d9ae40d39f7d249d43117c2317' ;; 		ppc64le) arch='ppc64le'; sha256='8025505cd5951afda9c001d633902c394692a2fbaa48a3b31abc5dec6915af37' ;; 		s390x)   arch='s390x';   sha256='3fed8bc3fd31493a1ede56708fc94f128dc89713a2642c1a9b2ffdb375159448' ;; 		riscv64) arch='riscv64'; sha256='e7ee8c9290af051b73cde5ba01969d5a3d35f48fc3cb3a3bbdd76c1bb0f23f31' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Wed, 16 Dec 2026 02:23:57 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Wed, 16 Dec 2026 02:23:58 GMT
ENV OTEL_TRACES_EXPORTER=none
# Wed, 16 Dec 2026 02:23:58 GMT
VOLUME [/var/lib/registry]
# Wed, 16 Dec 2026 02:23:58 GMT
EXPOSE map[5000/tcp:{}]
# Wed, 16 Dec 2026 02:23:58 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:23:58 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 02:23:58 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4af416520b6a5b613ef975e7395c2a23fc65b68f0181e122b0449f7337534c4`  
		Last Modified: Wed, 16 Dec 2026 02:24:05 GMT  
		Size: 244.5 KB (244469 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9bf56d94e40a0ae65fbd095e7a8fc20ed5de564d39d2513398ac9005539fe3a3`  
		Last Modified: Wed, 16 Dec 2026 02:24:05 GMT  
		Size: 13.0 MB (13041413 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2966b2662943a078e81dcbce00fa1c697fb855cabf12f54e19f3d4eec2de9473`  
		Last Modified: Wed, 16 Dec 2026 02:24:05 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0173da0e7a316d55c9f19a4df08cfc253c2a568296d5caceacd5c78b12ec9b2`  
		Last Modified: Wed, 16 Dec 2026 02:24:05 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:latest` - unknown; unknown

```console
$ docker pull registry@sha256:63c59a65a83abfa918c00a8541a9fb19afa2d27f829ab6dbf21e96631704321e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **379.5 KB (379471 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:150921f5a8a57f939299767b61eca2ac67860f35086497fb44c22cc1f7ed64d1`

```dockerfile
```

-	Layers:
	-	`sha256:d2541d557120b109bfda3b8c6db84998ef0cf8939b6ec9e5b365e421796567bc`  
		Last Modified: Wed, 16 Dec 2026 02:24:05 GMT  
		Size: 365.1 KB (365146 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1978774db88a52fd047ac6c7382bc6cd141bb19be89b68230f60a836f2253028`  
		Last Modified: Wed, 16 Dec 2026 02:24:05 GMT  
		Size: 14.3 KB (14325 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:latest` - linux; arm variant v6

```console
$ docker pull registry@sha256:fbce4860e8cdde99e96efc4d5b1b6e0c51a19606ae1a00c4db991bf4a258e66b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.2 MB (16205452 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7cfba4eefde57231ee1d2cbb1248f69d12d25c16fa4337c7cd22e0bc46ef924a`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 17:45:34 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 09 Dec 2026 17:45:36 GMT
RUN set -eux; 	version='3.1.4'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='e8bca42afb26203cab3c82dff2fafdc043d8d7e58e01171fa1726162a4f7d24e' ;; 		aarch64) arch='arm64';   sha256='5354f954868bf14072f9720d284fa52329ac281339ef427ba844d416935f1bc6' ;; 		armhf)   arch='armv6';   sha256='aa5a20f84d30a1262a1d8e7e055dcbaba5ad6563e1938e959ac30711f49fc3fa' ;; 		armv7)   arch='armv7';   sha256='b05aada64e6a5491e37bb8fb8346c7536a6a16d9ae40d39f7d249d43117c2317' ;; 		ppc64le) arch='ppc64le'; sha256='8025505cd5951afda9c001d633902c394692a2fbaa48a3b31abc5dec6915af37' ;; 		s390x)   arch='s390x';   sha256='3fed8bc3fd31493a1ede56708fc94f128dc89713a2642c1a9b2ffdb375159448' ;; 		riscv64) arch='riscv64'; sha256='e7ee8c9290af051b73cde5ba01969d5a3d35f48fc3cb3a3bbdd76c1bb0f23f31' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Wed, 09 Dec 2026 17:45:36 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Wed, 09 Dec 2026 17:45:37 GMT
ENV OTEL_TRACES_EXPORTER=none
# Wed, 09 Dec 2026 17:45:37 GMT
VOLUME [/var/lib/registry]
# Wed, 09 Dec 2026 17:45:37 GMT
EXPOSE map[5000/tcp:{}]
# Wed, 09 Dec 2026 17:45:37 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 09 Dec 2026 17:45:37 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 09 Dec 2026 17:45:37 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23804d62e974a597b5890a19940b9bcc3ecd71a5a6670d8f55f72b64e47a42d9`  
		Last Modified: Wed, 09 Dec 2026 17:45:42 GMT  
		Size: 245.6 KB (245587 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d985379951882720a3f3f94a6eeb52bbcd03a3a8b1c51f921af9b6edcb52270`  
		Last Modified: Wed, 09 Dec 2026 17:45:42 GMT  
		Size: 12.4 MB (12381050 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97f588a5d858fa5b711d2700a8c7d8c24a87147ef7c88e872beb133534650ce6`  
		Last Modified: Wed, 09 Dec 2026 17:45:42 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e0fb25d148956edefa141a98549366f3e0ea29c271b6cf48fff893f925a7549e`  
		Last Modified: Wed, 09 Dec 2026 17:45:42 GMT  
		Size: 214.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:latest` - unknown; unknown

```console
$ docker pull registry@sha256:5dff77dd150b4515c4818345561cab874026852cc0129baf8ee70b75474dd570
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.2 KB (14203 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1c3ac0a208c1ac47c890f2f710b0f55d510883445d69af67d1911380f36f6236`

```dockerfile
```

-	Layers:
	-	`sha256:12c9b8c4aa2205e3783a307ceefb231e52ead42fbe70072006beb6c66cd08893`  
		Last Modified: Wed, 09 Dec 2026 17:45:42 GMT  
		Size: 14.2 KB (14203 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:latest` - linux; arm variant v7

```console
$ docker pull registry@sha256:b4f214f5e54da4e94cf7208bb57a742ab39619a3f391a19264f28c969af6e20e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.9 MB (15899302 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ca0f7f3d00e9a492f58e3edec959259cd592c3799090c16b8976e2f67c61af16`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 17:45:58 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 09 Dec 2026 17:46:00 GMT
RUN set -eux; 	version='3.1.4'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='e8bca42afb26203cab3c82dff2fafdc043d8d7e58e01171fa1726162a4f7d24e' ;; 		aarch64) arch='arm64';   sha256='5354f954868bf14072f9720d284fa52329ac281339ef427ba844d416935f1bc6' ;; 		armhf)   arch='armv6';   sha256='aa5a20f84d30a1262a1d8e7e055dcbaba5ad6563e1938e959ac30711f49fc3fa' ;; 		armv7)   arch='armv7';   sha256='b05aada64e6a5491e37bb8fb8346c7536a6a16d9ae40d39f7d249d43117c2317' ;; 		ppc64le) arch='ppc64le'; sha256='8025505cd5951afda9c001d633902c394692a2fbaa48a3b31abc5dec6915af37' ;; 		s390x)   arch='s390x';   sha256='3fed8bc3fd31493a1ede56708fc94f128dc89713a2642c1a9b2ffdb375159448' ;; 		riscv64) arch='riscv64'; sha256='e7ee8c9290af051b73cde5ba01969d5a3d35f48fc3cb3a3bbdd76c1bb0f23f31' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Wed, 09 Dec 2026 17:46:00 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Wed, 09 Dec 2026 17:46:00 GMT
ENV OTEL_TRACES_EXPORTER=none
# Wed, 09 Dec 2026 17:46:00 GMT
VOLUME [/var/lib/registry]
# Wed, 09 Dec 2026 17:46:00 GMT
EXPOSE map[5000/tcp:{}]
# Wed, 09 Dec 2026 17:46:00 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 09 Dec 2026 17:46:00 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 09 Dec 2026 17:46:00 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d59a05cfeb3fc7a82dc25c80eb2f538635498c4bf184e9c566b47d64613588e6`  
		Last Modified: Wed, 09 Dec 2026 17:46:09 GMT  
		Size: 244.5 KB (244522 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f55a3f0b42856415bc82ba83a43e1141255881c3ed9001e16a2e7e05e9f06805`  
		Last Modified: Wed, 09 Dec 2026 17:46:09 GMT  
		Size: 12.4 MB (12368653 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d3bada9c7118db931cdbc3f5eca7781d8582db8efb4384cc021ef4871a1c996`  
		Last Modified: Wed, 09 Dec 2026 17:46:08 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3a0302f0f136143593a1d918e622b1f29298e303eaa2ba8a847ba5fefa2d4f6`  
		Last Modified: Wed, 09 Dec 2026 17:46:09 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:latest` - unknown; unknown

```console
$ docker pull registry@sha256:00d048dc36dc07a57c1350435531cc54c64c35949a7e470c4729478a6d8a558e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **258.6 KB (258565 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f35568122a00915110348a79956c23b1262167aa887fc5aea20ce710e12d101d`

```dockerfile
```

-	Layers:
	-	`sha256:b14ba5e3b75b53047d86cab8b885c92f60650b9890929448fa1dcfdfb708514a`  
		Last Modified: Wed, 09 Dec 2026 17:46:09 GMT  
		Size: 244.1 KB (244149 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:65a70ab6bbb7712580319e9f86308afee5c64eeb39f0cee03505bbb1905b80b0`  
		Last Modified: Wed, 09 Dec 2026 17:46:08 GMT  
		Size: 14.4 KB (14416 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:latest` - linux; arm64 variant v8

```console
$ docker pull registry@sha256:12671794dcd871ebe9a56e4d9f7082b617ed0ca79cb68f825b1158761d30da86
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.2 MB (16244967 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:31fa26cacd4e7ee4e4632c36a379f6c6cf5eadb8d79bdfe555e720e1fbd4dbf3`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:25:12 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 16 Dec 2026 02:25:13 GMT
RUN set -eux; 	version='3.1.4'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='e8bca42afb26203cab3c82dff2fafdc043d8d7e58e01171fa1726162a4f7d24e' ;; 		aarch64) arch='arm64';   sha256='5354f954868bf14072f9720d284fa52329ac281339ef427ba844d416935f1bc6' ;; 		armhf)   arch='armv6';   sha256='aa5a20f84d30a1262a1d8e7e055dcbaba5ad6563e1938e959ac30711f49fc3fa' ;; 		armv7)   arch='armv7';   sha256='b05aada64e6a5491e37bb8fb8346c7536a6a16d9ae40d39f7d249d43117c2317' ;; 		ppc64le) arch='ppc64le'; sha256='8025505cd5951afda9c001d633902c394692a2fbaa48a3b31abc5dec6915af37' ;; 		s390x)   arch='s390x';   sha256='3fed8bc3fd31493a1ede56708fc94f128dc89713a2642c1a9b2ffdb375159448' ;; 		riscv64) arch='riscv64'; sha256='e7ee8c9290af051b73cde5ba01969d5a3d35f48fc3cb3a3bbdd76c1bb0f23f31' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Wed, 16 Dec 2026 02:25:13 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Wed, 16 Dec 2026 02:25:13 GMT
ENV OTEL_TRACES_EXPORTER=none
# Wed, 16 Dec 2026 02:25:13 GMT
VOLUME [/var/lib/registry]
# Wed, 16 Dec 2026 02:25:13 GMT
EXPOSE map[5000/tcp:{}]
# Wed, 16 Dec 2026 02:25:13 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:25:13 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 02:25:13 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab41a2fbb50ac5049b8a89374343abeaef73c9f6ec7a84a87d8052014552ff09`  
		Last Modified: Wed, 16 Dec 2026 02:25:20 GMT  
		Size: 247.0 KB (246958 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a8dbb74678558a2c6eb706d81bbaa164a96e1209238771f6222fa53fe900fcc`  
		Last Modified: Wed, 16 Dec 2026 02:25:21 GMT  
		Size: 11.8 MB (11788190 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:912d260b4e0526335e316f20ca3f69d7686aaf1bfd8f18331dc8d9374b6b766d`  
		Last Modified: Wed, 16 Dec 2026 02:25:20 GMT  
		Size: 395.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fb8d111971f264e0a2e3ef53b539c059d288ca7040df9cf1655b3e81e76a41a`  
		Last Modified: Wed, 16 Dec 2026 02:25:20 GMT  
		Size: 212.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:latest` - unknown; unknown

```console
$ docker pull registry@sha256:ec6d08c98fe3cb9fa944a7c6d2b43189f75f36a37c442642f5c7b35bac63a99b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **379.0 KB (379018 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:10733eef901fe45f94479a4857c57e322097ed23fa17f3cba8252a92020d3860`

```dockerfile
```

-	Layers:
	-	`sha256:1b3ec64c4431c4b5b08caeaa082b651fbb98c3d650e05aab8cc2cd9cc92ccff9`  
		Last Modified: Wed, 16 Dec 2026 02:25:20 GMT  
		Size: 364.6 KB (364575 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:25bb6c772862e269ab86e646a7c09022fdfe6ba8067bffdefd17f09e02513b0b`  
		Last Modified: Wed, 16 Dec 2026 02:25:20 GMT  
		Size: 14.4 KB (14443 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:latest` - linux; ppc64le

```console
$ docker pull registry@sha256:4ebc5777a776a5433403cd198d09b458fa1116af675e590a87232ea03c663a60
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.9 MB (15858360 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9138278393fda783066eaa6d7224cd68dcc4f230b3473d72073412a2c958bbbe`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Fri, 04 Dec 2026 01:46:28 GMT
ADD alpine-minirootfs-3.25.0-ppc64le.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:46:28 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:30:42 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 09 Dec 2026 17:46:16 GMT
RUN set -eux; 	version='3.1.4'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='e8bca42afb26203cab3c82dff2fafdc043d8d7e58e01171fa1726162a4f7d24e' ;; 		aarch64) arch='arm64';   sha256='5354f954868bf14072f9720d284fa52329ac281339ef427ba844d416935f1bc6' ;; 		armhf)   arch='armv6';   sha256='aa5a20f84d30a1262a1d8e7e055dcbaba5ad6563e1938e959ac30711f49fc3fa' ;; 		armv7)   arch='armv7';   sha256='b05aada64e6a5491e37bb8fb8346c7536a6a16d9ae40d39f7d249d43117c2317' ;; 		ppc64le) arch='ppc64le'; sha256='8025505cd5951afda9c001d633902c394692a2fbaa48a3b31abc5dec6915af37' ;; 		s390x)   arch='s390x';   sha256='3fed8bc3fd31493a1ede56708fc94f128dc89713a2642c1a9b2ffdb375159448' ;; 		riscv64) arch='riscv64'; sha256='e7ee8c9290af051b73cde5ba01969d5a3d35f48fc3cb3a3bbdd76c1bb0f23f31' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Wed, 09 Dec 2026 17:46:16 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Wed, 09 Dec 2026 17:46:16 GMT
ENV OTEL_TRACES_EXPORTER=none
# Wed, 09 Dec 2026 17:46:16 GMT
VOLUME [/var/lib/registry]
# Wed, 09 Dec 2026 17:46:16 GMT
EXPOSE map[5000/tcp:{}]
# Wed, 09 Dec 2026 17:46:16 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 09 Dec 2026 17:46:16 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 09 Dec 2026 17:46:16 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:27566861a3922d00c54c643ab0ecde690b5e51cfc5481300eed1d56fdbc4a6d9`  
		Last Modified: Fri, 04 Dec 2026 01:46:40 GMT  
		Size: 3.8 MB (3837217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5674abfe7def01239d68359c6b03e14f84502290df85b8257cd788d05b9ace2f`  
		Last Modified: Tue, 08 Dec 2026 18:31:15 GMT  
		Size: 247.4 KB (247367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e693773da06f76f1b12d42d3e72d9560504467cf92d63637e18e54a39ea0873`  
		Last Modified: Wed, 09 Dec 2026 17:46:33 GMT  
		Size: 11.8 MB (11773168 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:787ba68fe2045e04174e69212465d0f3159dc791f10181a5eda126c35e12f99c`  
		Last Modified: Wed, 09 Dec 2026 17:46:32 GMT  
		Size: 395.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7aecebbe0e93ec9bc25e5c6bbe51adc389660e2df57969ff1eb8a1580bb24bd`  
		Last Modified: Wed, 09 Dec 2026 17:46:32 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:latest` - unknown; unknown

```console
$ docker pull registry@sha256:591acf5edf0e766f1c39357f4396a34609e23151f2a3d8e43b5ccd84d3d681c1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **258.5 KB (258517 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a0f41ad9265c3c162236e71b22a1b5db4ae83ee3dd8d824d2fd73e2cdad1a41a`

```dockerfile
```

-	Layers:
	-	`sha256:893b8557c7ff41f9364edbe646bcc0a31bb5dfefafd72f91f74ff651f30e0a66`  
		Last Modified: Wed, 09 Dec 2026 17:46:32 GMT  
		Size: 244.1 KB (244146 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:37339752449bfa7c5a60e398eda7642ec1425f8aceb0040b8cb038769e021af9`  
		Last Modified: Wed, 09 Dec 2026 17:46:32 GMT  
		Size: 14.4 KB (14371 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:latest` - linux; riscv64

```console
$ docker pull registry@sha256:4b993d11826e2d8f1144ac4619d7b705cc66e631ce475ca475745bd6efc80f83
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.2 MB (16173803 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b65ff0d7c6f7888299c12be808e9d365842b128ef0ae8e399568f750ed71c2f2`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Fri, 04 Dec 2026 03:17:46 GMT
ADD alpine-minirootfs-3.25.0-riscv64.tar.gz / # buildkit
# Fri, 04 Dec 2026 03:17:46 GMT
CMD ["/bin/sh"]
# Fri, 11 Dec 2026 07:24:11 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Sat, 12 Dec 2026 13:28:57 GMT
RUN set -eux; 	version='3.1.4'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='e8bca42afb26203cab3c82dff2fafdc043d8d7e58e01171fa1726162a4f7d24e' ;; 		aarch64) arch='arm64';   sha256='5354f954868bf14072f9720d284fa52329ac281339ef427ba844d416935f1bc6' ;; 		armhf)   arch='armv6';   sha256='aa5a20f84d30a1262a1d8e7e055dcbaba5ad6563e1938e959ac30711f49fc3fa' ;; 		armv7)   arch='armv7';   sha256='b05aada64e6a5491e37bb8fb8346c7536a6a16d9ae40d39f7d249d43117c2317' ;; 		ppc64le) arch='ppc64le'; sha256='8025505cd5951afda9c001d633902c394692a2fbaa48a3b31abc5dec6915af37' ;; 		s390x)   arch='s390x';   sha256='3fed8bc3fd31493a1ede56708fc94f128dc89713a2642c1a9b2ffdb375159448' ;; 		riscv64) arch='riscv64'; sha256='e7ee8c9290af051b73cde5ba01969d5a3d35f48fc3cb3a3bbdd76c1bb0f23f31' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Sat, 12 Dec 2026 13:28:57 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Sat, 12 Dec 2026 13:28:57 GMT
ENV OTEL_TRACES_EXPORTER=none
# Sat, 12 Dec 2026 13:28:57 GMT
VOLUME [/var/lib/registry]
# Sat, 12 Dec 2026 13:28:57 GMT
EXPOSE map[5000/tcp:{}]
# Sat, 12 Dec 2026 13:28:57 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 12 Dec 2026 13:28:57 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 12 Dec 2026 13:28:57 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:0d1701ffbb80f163afe2631dd823ed5785e7db0144464aaf85b3838326ae8d5b`  
		Last Modified: Fri, 04 Dec 2026 03:18:21 GMT  
		Size: 3.6 MB (3595988 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cf3b60b82fc07f5f3182d3eb498b6ebf54ecd93db01bff1fd257d805f216e21`  
		Last Modified: Fri, 11 Dec 2026 07:26:41 GMT  
		Size: 244.9 KB (244893 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aaf4a8b5322d47e7aeb91aade801bb3d316b2f6bba9a96a0736a6e6b9b23ddc3`  
		Last Modified: Sat, 12 Dec 2026 13:30:00 GMT  
		Size: 12.3 MB (12332313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a727c115ac8ab0db7a722e49e73f4e2396e0cde164493716f6db62dd017f96b3`  
		Last Modified: Sat, 12 Dec 2026 13:29:58 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98edc65240cc85814a75d4975d9a6032c63ee3f470463f5612afb3040ced6d69`  
		Last Modified: Sat, 12 Dec 2026 13:29:58 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:latest` - unknown; unknown

```console
$ docker pull registry@sha256:b30001dabee0a7b0a493b4ff320d7718dcdd1667b20b61e9ab88eb34f8430937
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **258.5 KB (258513 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e33f3704143d4e75acbb8ba88023f4cb788c5cdd8450638ed15365965566c2b6`

```dockerfile
```

-	Layers:
	-	`sha256:c7a8f9dd430e3bbb73b0b3ba5f3d364fca9f6cd8c99bbf47c4a40a7326ae0d25`  
		Last Modified: Sat, 12 Dec 2026 13:29:58 GMT  
		Size: 244.1 KB (244142 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e0c437013706830cd6b295418dcfb69f5d180de9df07bce9a6feb0264eef2050`  
		Last Modified: Sat, 12 Dec 2026 13:29:58 GMT  
		Size: 14.4 KB (14371 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:latest` - linux; s390x

```console
$ docker pull registry@sha256:13096651463caa642058d8fabb18f1588f350ea526da141e0ccac09ed196a528
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.6 MB (16596921 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:32c1f6f44676a248822f7681724c0feb236456df72ff57d3d996e1f84099b762`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:58:13 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 16 Dec 2026 03:58:14 GMT
RUN set -eux; 	version='3.1.4'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='e8bca42afb26203cab3c82dff2fafdc043d8d7e58e01171fa1726162a4f7d24e' ;; 		aarch64) arch='arm64';   sha256='5354f954868bf14072f9720d284fa52329ac281339ef427ba844d416935f1bc6' ;; 		armhf)   arch='armv6';   sha256='aa5a20f84d30a1262a1d8e7e055dcbaba5ad6563e1938e959ac30711f49fc3fa' ;; 		armv7)   arch='armv7';   sha256='b05aada64e6a5491e37bb8fb8346c7536a6a16d9ae40d39f7d249d43117c2317' ;; 		ppc64le) arch='ppc64le'; sha256='8025505cd5951afda9c001d633902c394692a2fbaa48a3b31abc5dec6915af37' ;; 		s390x)   arch='s390x';   sha256='3fed8bc3fd31493a1ede56708fc94f128dc89713a2642c1a9b2ffdb375159448' ;; 		riscv64) arch='riscv64'; sha256='e7ee8c9290af051b73cde5ba01969d5a3d35f48fc3cb3a3bbdd76c1bb0f23f31' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Wed, 16 Dec 2026 03:58:15 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Wed, 16 Dec 2026 03:58:15 GMT
ENV OTEL_TRACES_EXPORTER=none
# Wed, 16 Dec 2026 03:58:15 GMT
VOLUME [/var/lib/registry]
# Wed, 16 Dec 2026 03:58:15 GMT
EXPOSE map[5000/tcp:{}]
# Wed, 16 Dec 2026 03:58:15 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 03:58:15 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 03:58:15 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:04f9689cd56bde4eb2cd5c36659083817946d3b51e6cb3e164b10eeacd3c4b96`  
		Last Modified: Wed, 16 Dec 2026 03:58:28 GMT  
		Size: 245.6 KB (245570 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1315e7de30a0e73405f5fc3c3bdc6bec31f8340dedd4ed357bdfaefdae89baae`  
		Last Modified: Wed, 16 Dec 2026 03:58:28 GMT  
		Size: 12.6 MB (12617695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6418753f724afbb47694da8bc51668108ddc3d611c5a223afea3d33cdac6fa57`  
		Last Modified: Wed, 16 Dec 2026 03:58:28 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3162716a94410a78f851c0b733520856a02a618f77b8ede4b8a44c70eb2b98f1`  
		Last Modified: Wed, 16 Dec 2026 03:58:28 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:latest` - unknown; unknown

```console
$ docker pull registry@sha256:6c151fdd26b28e03a98cac6db233af9595be7446b732b86510e0b4920670a51c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **379.6 KB (379594 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f02ec977aa32a63e3c94138e56babd2522fc508a3cf6ef263e03a79944541c64`

```dockerfile
```

-	Layers:
	-	`sha256:1b7621af7d5f48d5eccd918873aee8648fa3dc9b5fc8a1bf804f22d8a04bf4fa`  
		Last Modified: Wed, 16 Dec 2026 03:58:28 GMT  
		Size: 365.3 KB (365269 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d657b406030b2fdab2b03a5456ec3d00b044cb9534e01b762fa375b413f5b6aa`  
		Last Modified: Wed, 16 Dec 2026 03:58:28 GMT  
		Size: 14.3 KB (14325 bytes)  
		MIME: application/vnd.in-toto+json
