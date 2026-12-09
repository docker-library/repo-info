<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `registry`

-	[`registry:3`](#registry3)
-	[`registry:3.1`](#registry31)
-	[`registry:3.1.4`](#registry314)
-	[`registry:latest`](#registrylatest)

## `registry:3`

```console
$ docker pull registry@sha256:66d78699d82f4e3d727920a71d4eea2fca96629a9179a92e3e5374c93283fdf5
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
$ docker pull registry@sha256:d7dbad838027a9f30bac9bf39cb9be62e47b2a90173fd103e81235bc63861309
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.2 MB (17156559 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b6b23895501d36711d710a4dc50f39b200fc039eae5840979af2962daf0744f6`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 17:46:54 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 09 Dec 2026 17:46:55 GMT
RUN set -eux; 	version='3.1.4'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='e8bca42afb26203cab3c82dff2fafdc043d8d7e58e01171fa1726162a4f7d24e' ;; 		aarch64) arch='arm64';   sha256='5354f954868bf14072f9720d284fa52329ac281339ef427ba844d416935f1bc6' ;; 		armhf)   arch='armv6';   sha256='aa5a20f84d30a1262a1d8e7e055dcbaba5ad6563e1938e959ac30711f49fc3fa' ;; 		armv7)   arch='armv7';   sha256='b05aada64e6a5491e37bb8fb8346c7536a6a16d9ae40d39f7d249d43117c2317' ;; 		ppc64le) arch='ppc64le'; sha256='8025505cd5951afda9c001d633902c394692a2fbaa48a3b31abc5dec6915af37' ;; 		s390x)   arch='s390x';   sha256='3fed8bc3fd31493a1ede56708fc94f128dc89713a2642c1a9b2ffdb375159448' ;; 		riscv64) arch='riscv64'; sha256='e7ee8c9290af051b73cde5ba01969d5a3d35f48fc3cb3a3bbdd76c1bb0f23f31' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Wed, 09 Dec 2026 17:46:55 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Wed, 09 Dec 2026 17:46:55 GMT
ENV OTEL_TRACES_EXPORTER=none
# Wed, 09 Dec 2026 17:46:55 GMT
VOLUME [/var/lib/registry]
# Wed, 09 Dec 2026 17:46:55 GMT
EXPOSE map[5000/tcp:{}]
# Wed, 09 Dec 2026 17:46:55 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 09 Dec 2026 17:46:55 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 09 Dec 2026 17:46:55 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd8c6cdfd192b2c1c081843039c1b836bb5a6ae0d83cb22bbfed97984dd6f299`  
		Last Modified: Wed, 09 Dec 2026 17:47:03 GMT  
		Size: 244.5 KB (244458 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7852332e856912d43bf5e6d2cfae77cb492ef6417b5b17de5d36efa6721877ed`  
		Last Modified: Wed, 09 Dec 2026 17:47:03 GMT  
		Size: 13.0 MB (13041409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:413fb9372d29144c99cd0cabc162be311835abae5a1b1a7972722ca31c5080a3`  
		Last Modified: Wed, 09 Dec 2026 17:47:03 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa25839de1897ccd8ffe7596bf4d8b1babbd838e4902ec88b2ad7dfe2505081a`  
		Last Modified: Wed, 09 Dec 2026 17:47:03 GMT  
		Size: 212.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3` - unknown; unknown

```console
$ docker pull registry@sha256:71537144f0a0bcbb5bc22e8f9bad88da599d06fd97241568e75ec9035423d005
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.1 KB (259088 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2e6fb493bdfedb3ee53ce5322c2ba143d154c4135030e0496b39c921eeb84dc0`

```dockerfile
```

-	Layers:
	-	`sha256:da4142363dff23f3cf3b6365974b7b93e568765daded3c9e7bcfe1dc30ab90f5`  
		Last Modified: Wed, 09 Dec 2026 17:47:03 GMT  
		Size: 244.8 KB (244763 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2f3135331dcf7da69a4dd4e7bdab6ffb22b58eca3b3ee02ae2f672e65e0576ff`  
		Last Modified: Wed, 09 Dec 2026 17:47:03 GMT  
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
$ docker pull registry@sha256:3d70947127ac21e2ab8f3f14d99ad7517c09892b72ef6fcf27c3794d3735b3e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.2 MB (16241095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:34422856b241a28832fd4df47fab44a9a38f6c4b996c21381236bbef8213fd1e`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 17:45:23 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 09 Dec 2026 17:45:24 GMT
RUN set -eux; 	version='3.1.4'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='e8bca42afb26203cab3c82dff2fafdc043d8d7e58e01171fa1726162a4f7d24e' ;; 		aarch64) arch='arm64';   sha256='5354f954868bf14072f9720d284fa52329ac281339ef427ba844d416935f1bc6' ;; 		armhf)   arch='armv6';   sha256='aa5a20f84d30a1262a1d8e7e055dcbaba5ad6563e1938e959ac30711f49fc3fa' ;; 		armv7)   arch='armv7';   sha256='b05aada64e6a5491e37bb8fb8346c7536a6a16d9ae40d39f7d249d43117c2317' ;; 		ppc64le) arch='ppc64le'; sha256='8025505cd5951afda9c001d633902c394692a2fbaa48a3b31abc5dec6915af37' ;; 		s390x)   arch='s390x';   sha256='3fed8bc3fd31493a1ede56708fc94f128dc89713a2642c1a9b2ffdb375159448' ;; 		riscv64) arch='riscv64'; sha256='e7ee8c9290af051b73cde5ba01969d5a3d35f48fc3cb3a3bbdd76c1bb0f23f31' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Wed, 09 Dec 2026 17:45:24 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Wed, 09 Dec 2026 17:45:24 GMT
ENV OTEL_TRACES_EXPORTER=none
# Wed, 09 Dec 2026 17:45:24 GMT
VOLUME [/var/lib/registry]
# Wed, 09 Dec 2026 17:45:24 GMT
EXPOSE map[5000/tcp:{}]
# Wed, 09 Dec 2026 17:45:24 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 09 Dec 2026 17:45:24 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 09 Dec 2026 17:45:24 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35d3d93aa9d4c9d6971b49449b2d02f4accb8777a0a5cbf6c136cc08dd463b39`  
		Last Modified: Wed, 09 Dec 2026 17:45:34 GMT  
		Size: 247.0 KB (246965 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0276b311ca1ed8f4553163c767649e29bc775f85fae0924f4b6d1f78b5547686`  
		Last Modified: Wed, 09 Dec 2026 17:45:34 GMT  
		Size: 11.8 MB (11788199 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8369348df78a70726c32e58ba7f13440e03ae709ada980ff86c52e28df60185`  
		Last Modified: Wed, 09 Dec 2026 17:45:34 GMT  
		Size: 398.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d1c3366f55617ee556dd4f229f11480b9d48ff233ef7a34c1bf16444c47c4cd`  
		Last Modified: Wed, 09 Dec 2026 17:45:34 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3` - unknown; unknown

```console
$ docker pull registry@sha256:d42ac0a5c58ab2a56718b3bd3af9648fa0f2e49725710c8f8acbab81be0fec4a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **258.6 KB (258613 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:de20c3b17b60c422ee78a1b2efdbb8017b0c992dd42189e9dc2faddf8a1f5ab5`

```dockerfile
```

-	Layers:
	-	`sha256:cfaa9eead4d751cd9f3388ff9119667be25277dc8df0cfc157befbb308d40d3c`  
		Last Modified: Wed, 09 Dec 2026 17:45:34 GMT  
		Size: 244.2 KB (244169 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:71413339e16709daa54cb8ed43a9ea2dde5abf10b036ca231c878eede3c25187`  
		Last Modified: Wed, 09 Dec 2026 17:45:34 GMT  
		Size: 14.4 KB (14444 bytes)  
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
$ docker pull registry@sha256:4e25d096446758f13033418f7b476476762be27c8315871c29012db3ca7bd292
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.0 MB (16034622 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:690e2bc62ef130c9a2e0ea2a5866b02ab2b183d0ea89590b1b0f0b3c0bcc7fb6`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Sun, 08 Nov 2026 12:33:46 GMT
ADD alpine-minirootfs-3.24.4-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:33:46 GMT
CMD ["/bin/sh"]
# Sat, 28 Nov 2026 16:26:37 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Fri, 04 Dec 2026 03:20:28 GMT
RUN set -eux; 	version='3.1.3'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='f5aab6783c3cadcb8b9631a21455d7fd5c51cc19beccdac810231c39cc6c12be' ;; 		aarch64) arch='arm64';   sha256='4dedb612b0efc4f73aad69fe767fd9c912a91e7f40c0dd92e71ecc2c11963f32' ;; 		armhf)   arch='armv6';   sha256='64105cb543ac376b37877805fcd7c37eaeba16f135bdefa0195441d2a56a80fc' ;; 		armv7)   arch='armv7';   sha256='6bdd266783e4f00d0002d605ad6f3f82f3db337ff7bc3008ccb701e9ec964c1a' ;; 		ppc64le) arch='ppc64le'; sha256='24796bf0f01abe74998a812ea794dcb703bf6ac27de4fdee00a5906ddb93924c' ;; 		s390x)   arch='s390x';   sha256='4c6a0abbadb9445e935a35e3b129ba5c500f228eafe62d2dc881d1d64656efc5' ;; 		riscv64) arch='riscv64'; sha256='38619c12b1f15c9d52318a76b430521b802e142f250e8152d92a59a0a95f0ade' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Fri, 04 Dec 2026 03:20:28 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Fri, 04 Dec 2026 03:20:28 GMT
ENV OTEL_TRACES_EXPORTER=none
# Fri, 04 Dec 2026 03:20:28 GMT
VOLUME [/var/lib/registry]
# Fri, 04 Dec 2026 03:20:28 GMT
EXPOSE map[5000/tcp:{}]
# Fri, 04 Dec 2026 03:20:28 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 03:20:28 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Fri, 04 Dec 2026 03:20:28 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:248497acdc975d47d1d576f068cfa311688b2fc870a859b6631b3538b043c70e`  
		Last Modified: Sun, 08 Nov 2026 12:34:20 GMT  
		Size: 3.6 MB (3580610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b149d2f5a4780506f794ad23d3979776f833fb442fa1696eceb5443d5181ec46`  
		Last Modified: Sat, 28 Nov 2026 16:30:20 GMT  
		Size: 244.9 KB (244879 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3044046f0541824e1e7999d2857f7fd799164975f2fbd4cf21c3573c8b9c96e`  
		Last Modified: Fri, 04 Dec 2026 03:21:35 GMT  
		Size: 12.2 MB (12208523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9eaed9dec1e5b430ade952fb7826242efdee41d0f65a73f42ed2ede5ec1f91e`  
		Last Modified: Fri, 04 Dec 2026 03:21:33 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e29234cc464a0e5044e5007f9f08519aef512a7203f3121310db70b04e06c303`  
		Last Modified: Fri, 04 Dec 2026 03:21:34 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3` - unknown; unknown

```console
$ docker pull registry@sha256:25696add12b73355f2d726ad2f534224600c2b667e35d4c926764ba3c9d3d588
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 KB (259372 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ccdd89df14d686ecbf6d294f8cb4bd613b4d53414364b704296041d8189f4210`

```dockerfile
```

-	Layers:
	-	`sha256:7c0a8d75c3cf6e83a89a1004d4c0ce5142c0d0e5d41341eeefde310aec37319e`  
		Last Modified: Fri, 04 Dec 2026 03:21:34 GMT  
		Size: 245.0 KB (245001 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f23e33cab29bf1d4ad05df73cddc2e10ca2c5d99c05827f450fd3be426abd8bd`  
		Last Modified: Fri, 04 Dec 2026 03:21:33 GMT  
		Size: 14.4 KB (14371 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3` - linux; s390x

```console
$ docker pull registry@sha256:c904fe7d801a36b9e6dbf5e7438f57dcaa9d85b5395744a0f28942d7a536f48e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.6 MB (16593280 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0539b8b514cf3bd3f9c6a97afa8fdc43a629213cf4df6c345062adec76437740`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Fri, 04 Dec 2026 02:02:01 GMT
ADD alpine-minirootfs-3.25.0-s390x.tar.gz / # buildkit
# Fri, 04 Dec 2026 02:02:01 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:17:11 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 09 Dec 2026 17:46:44 GMT
RUN set -eux; 	version='3.1.4'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='e8bca42afb26203cab3c82dff2fafdc043d8d7e58e01171fa1726162a4f7d24e' ;; 		aarch64) arch='arm64';   sha256='5354f954868bf14072f9720d284fa52329ac281339ef427ba844d416935f1bc6' ;; 		armhf)   arch='armv6';   sha256='aa5a20f84d30a1262a1d8e7e055dcbaba5ad6563e1938e959ac30711f49fc3fa' ;; 		armv7)   arch='armv7';   sha256='b05aada64e6a5491e37bb8fb8346c7536a6a16d9ae40d39f7d249d43117c2317' ;; 		ppc64le) arch='ppc64le'; sha256='8025505cd5951afda9c001d633902c394692a2fbaa48a3b31abc5dec6915af37' ;; 		s390x)   arch='s390x';   sha256='3fed8bc3fd31493a1ede56708fc94f128dc89713a2642c1a9b2ffdb375159448' ;; 		riscv64) arch='riscv64'; sha256='e7ee8c9290af051b73cde5ba01969d5a3d35f48fc3cb3a3bbdd76c1bb0f23f31' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Wed, 09 Dec 2026 17:46:45 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Wed, 09 Dec 2026 17:46:45 GMT
ENV OTEL_TRACES_EXPORTER=none
# Wed, 09 Dec 2026 17:46:45 GMT
VOLUME [/var/lib/registry]
# Wed, 09 Dec 2026 17:46:45 GMT
EXPOSE map[5000/tcp:{}]
# Wed, 09 Dec 2026 17:46:45 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 09 Dec 2026 17:46:45 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 09 Dec 2026 17:46:45 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:678dd8ae712dc370f8fc08deb563042dd55cacf36703086c9c76cd928e23b4f2`  
		Last Modified: Fri, 04 Dec 2026 02:02:55 GMT  
		Size: 3.7 MB (3729409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11f8379c47f5905e419837c803f89dff72ad107fcec6ab73f6e64b6fe196183c`  
		Last Modified: Tue, 08 Dec 2026 18:17:42 GMT  
		Size: 245.6 KB (245576 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5869f548540f720421e40ecda0aa8350a4974485295800244356b8eb0a779c3c`  
		Last Modified: Wed, 09 Dec 2026 17:47:06 GMT  
		Size: 12.6 MB (12617688 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35365dc980a78ac7fc054e50f601cfc2ee0a9ab446e8a5146446f15d990551e5`  
		Last Modified: Wed, 09 Dec 2026 17:47:06 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8dc30432629662bb429ec44a1ac54029af644e5337388a8e333691174692ffbc`  
		Last Modified: Wed, 09 Dec 2026 17:47:06 GMT  
		Size: 211.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3` - unknown; unknown

```console
$ docker pull registry@sha256:4e9aa303427977959dd8c5c774f7f2c156cf420e3d6a4354774e0c438de6a3a6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.2 KB (259200 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0ac2ac11341835abbcca8599ca11be2e246f989065446b4664b64735c6180d70`

```dockerfile
```

-	Layers:
	-	`sha256:6871fcb65a4b70151573edec33844e703f202747dde3d885c3f122950f1613b2`  
		Last Modified: Wed, 09 Dec 2026 17:47:06 GMT  
		Size: 244.9 KB (244876 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:32bb9ada1ecb2c30e679b448704515b30547d8988aec0f20ff73b295d32f0ffe`  
		Last Modified: Wed, 09 Dec 2026 17:47:06 GMT  
		Size: 14.3 KB (14324 bytes)  
		MIME: application/vnd.in-toto+json

## `registry:3.1`

```console
$ docker pull registry@sha256:66d78699d82f4e3d727920a71d4eea2fca96629a9179a92e3e5374c93283fdf5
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
$ docker pull registry@sha256:d7dbad838027a9f30bac9bf39cb9be62e47b2a90173fd103e81235bc63861309
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.2 MB (17156559 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b6b23895501d36711d710a4dc50f39b200fc039eae5840979af2962daf0744f6`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 17:46:54 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 09 Dec 2026 17:46:55 GMT
RUN set -eux; 	version='3.1.4'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='e8bca42afb26203cab3c82dff2fafdc043d8d7e58e01171fa1726162a4f7d24e' ;; 		aarch64) arch='arm64';   sha256='5354f954868bf14072f9720d284fa52329ac281339ef427ba844d416935f1bc6' ;; 		armhf)   arch='armv6';   sha256='aa5a20f84d30a1262a1d8e7e055dcbaba5ad6563e1938e959ac30711f49fc3fa' ;; 		armv7)   arch='armv7';   sha256='b05aada64e6a5491e37bb8fb8346c7536a6a16d9ae40d39f7d249d43117c2317' ;; 		ppc64le) arch='ppc64le'; sha256='8025505cd5951afda9c001d633902c394692a2fbaa48a3b31abc5dec6915af37' ;; 		s390x)   arch='s390x';   sha256='3fed8bc3fd31493a1ede56708fc94f128dc89713a2642c1a9b2ffdb375159448' ;; 		riscv64) arch='riscv64'; sha256='e7ee8c9290af051b73cde5ba01969d5a3d35f48fc3cb3a3bbdd76c1bb0f23f31' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Wed, 09 Dec 2026 17:46:55 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Wed, 09 Dec 2026 17:46:55 GMT
ENV OTEL_TRACES_EXPORTER=none
# Wed, 09 Dec 2026 17:46:55 GMT
VOLUME [/var/lib/registry]
# Wed, 09 Dec 2026 17:46:55 GMT
EXPOSE map[5000/tcp:{}]
# Wed, 09 Dec 2026 17:46:55 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 09 Dec 2026 17:46:55 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 09 Dec 2026 17:46:55 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd8c6cdfd192b2c1c081843039c1b836bb5a6ae0d83cb22bbfed97984dd6f299`  
		Last Modified: Wed, 09 Dec 2026 17:47:03 GMT  
		Size: 244.5 KB (244458 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7852332e856912d43bf5e6d2cfae77cb492ef6417b5b17de5d36efa6721877ed`  
		Last Modified: Wed, 09 Dec 2026 17:47:03 GMT  
		Size: 13.0 MB (13041409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:413fb9372d29144c99cd0cabc162be311835abae5a1b1a7972722ca31c5080a3`  
		Last Modified: Wed, 09 Dec 2026 17:47:03 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa25839de1897ccd8ffe7596bf4d8b1babbd838e4902ec88b2ad7dfe2505081a`  
		Last Modified: Wed, 09 Dec 2026 17:47:03 GMT  
		Size: 212.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1` - unknown; unknown

```console
$ docker pull registry@sha256:71537144f0a0bcbb5bc22e8f9bad88da599d06fd97241568e75ec9035423d005
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.1 KB (259088 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2e6fb493bdfedb3ee53ce5322c2ba143d154c4135030e0496b39c921eeb84dc0`

```dockerfile
```

-	Layers:
	-	`sha256:da4142363dff23f3cf3b6365974b7b93e568765daded3c9e7bcfe1dc30ab90f5`  
		Last Modified: Wed, 09 Dec 2026 17:47:03 GMT  
		Size: 244.8 KB (244763 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2f3135331dcf7da69a4dd4e7bdab6ffb22b58eca3b3ee02ae2f672e65e0576ff`  
		Last Modified: Wed, 09 Dec 2026 17:47:03 GMT  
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
$ docker pull registry@sha256:3d70947127ac21e2ab8f3f14d99ad7517c09892b72ef6fcf27c3794d3735b3e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.2 MB (16241095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:34422856b241a28832fd4df47fab44a9a38f6c4b996c21381236bbef8213fd1e`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 17:45:23 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 09 Dec 2026 17:45:24 GMT
RUN set -eux; 	version='3.1.4'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='e8bca42afb26203cab3c82dff2fafdc043d8d7e58e01171fa1726162a4f7d24e' ;; 		aarch64) arch='arm64';   sha256='5354f954868bf14072f9720d284fa52329ac281339ef427ba844d416935f1bc6' ;; 		armhf)   arch='armv6';   sha256='aa5a20f84d30a1262a1d8e7e055dcbaba5ad6563e1938e959ac30711f49fc3fa' ;; 		armv7)   arch='armv7';   sha256='b05aada64e6a5491e37bb8fb8346c7536a6a16d9ae40d39f7d249d43117c2317' ;; 		ppc64le) arch='ppc64le'; sha256='8025505cd5951afda9c001d633902c394692a2fbaa48a3b31abc5dec6915af37' ;; 		s390x)   arch='s390x';   sha256='3fed8bc3fd31493a1ede56708fc94f128dc89713a2642c1a9b2ffdb375159448' ;; 		riscv64) arch='riscv64'; sha256='e7ee8c9290af051b73cde5ba01969d5a3d35f48fc3cb3a3bbdd76c1bb0f23f31' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Wed, 09 Dec 2026 17:45:24 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Wed, 09 Dec 2026 17:45:24 GMT
ENV OTEL_TRACES_EXPORTER=none
# Wed, 09 Dec 2026 17:45:24 GMT
VOLUME [/var/lib/registry]
# Wed, 09 Dec 2026 17:45:24 GMT
EXPOSE map[5000/tcp:{}]
# Wed, 09 Dec 2026 17:45:24 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 09 Dec 2026 17:45:24 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 09 Dec 2026 17:45:24 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35d3d93aa9d4c9d6971b49449b2d02f4accb8777a0a5cbf6c136cc08dd463b39`  
		Last Modified: Wed, 09 Dec 2026 17:45:34 GMT  
		Size: 247.0 KB (246965 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0276b311ca1ed8f4553163c767649e29bc775f85fae0924f4b6d1f78b5547686`  
		Last Modified: Wed, 09 Dec 2026 17:45:34 GMT  
		Size: 11.8 MB (11788199 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8369348df78a70726c32e58ba7f13440e03ae709ada980ff86c52e28df60185`  
		Last Modified: Wed, 09 Dec 2026 17:45:34 GMT  
		Size: 398.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d1c3366f55617ee556dd4f229f11480b9d48ff233ef7a34c1bf16444c47c4cd`  
		Last Modified: Wed, 09 Dec 2026 17:45:34 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1` - unknown; unknown

```console
$ docker pull registry@sha256:d42ac0a5c58ab2a56718b3bd3af9648fa0f2e49725710c8f8acbab81be0fec4a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **258.6 KB (258613 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:de20c3b17b60c422ee78a1b2efdbb8017b0c992dd42189e9dc2faddf8a1f5ab5`

```dockerfile
```

-	Layers:
	-	`sha256:cfaa9eead4d751cd9f3388ff9119667be25277dc8df0cfc157befbb308d40d3c`  
		Last Modified: Wed, 09 Dec 2026 17:45:34 GMT  
		Size: 244.2 KB (244169 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:71413339e16709daa54cb8ed43a9ea2dde5abf10b036ca231c878eede3c25187`  
		Last Modified: Wed, 09 Dec 2026 17:45:34 GMT  
		Size: 14.4 KB (14444 bytes)  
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
$ docker pull registry@sha256:4e25d096446758f13033418f7b476476762be27c8315871c29012db3ca7bd292
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.0 MB (16034622 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:690e2bc62ef130c9a2e0ea2a5866b02ab2b183d0ea89590b1b0f0b3c0bcc7fb6`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Sun, 08 Nov 2026 12:33:46 GMT
ADD alpine-minirootfs-3.24.4-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:33:46 GMT
CMD ["/bin/sh"]
# Sat, 28 Nov 2026 16:26:37 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Fri, 04 Dec 2026 03:20:28 GMT
RUN set -eux; 	version='3.1.3'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='f5aab6783c3cadcb8b9631a21455d7fd5c51cc19beccdac810231c39cc6c12be' ;; 		aarch64) arch='arm64';   sha256='4dedb612b0efc4f73aad69fe767fd9c912a91e7f40c0dd92e71ecc2c11963f32' ;; 		armhf)   arch='armv6';   sha256='64105cb543ac376b37877805fcd7c37eaeba16f135bdefa0195441d2a56a80fc' ;; 		armv7)   arch='armv7';   sha256='6bdd266783e4f00d0002d605ad6f3f82f3db337ff7bc3008ccb701e9ec964c1a' ;; 		ppc64le) arch='ppc64le'; sha256='24796bf0f01abe74998a812ea794dcb703bf6ac27de4fdee00a5906ddb93924c' ;; 		s390x)   arch='s390x';   sha256='4c6a0abbadb9445e935a35e3b129ba5c500f228eafe62d2dc881d1d64656efc5' ;; 		riscv64) arch='riscv64'; sha256='38619c12b1f15c9d52318a76b430521b802e142f250e8152d92a59a0a95f0ade' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Fri, 04 Dec 2026 03:20:28 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Fri, 04 Dec 2026 03:20:28 GMT
ENV OTEL_TRACES_EXPORTER=none
# Fri, 04 Dec 2026 03:20:28 GMT
VOLUME [/var/lib/registry]
# Fri, 04 Dec 2026 03:20:28 GMT
EXPOSE map[5000/tcp:{}]
# Fri, 04 Dec 2026 03:20:28 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 03:20:28 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Fri, 04 Dec 2026 03:20:28 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:248497acdc975d47d1d576f068cfa311688b2fc870a859b6631b3538b043c70e`  
		Last Modified: Sun, 08 Nov 2026 12:34:20 GMT  
		Size: 3.6 MB (3580610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b149d2f5a4780506f794ad23d3979776f833fb442fa1696eceb5443d5181ec46`  
		Last Modified: Sat, 28 Nov 2026 16:30:20 GMT  
		Size: 244.9 KB (244879 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3044046f0541824e1e7999d2857f7fd799164975f2fbd4cf21c3573c8b9c96e`  
		Last Modified: Fri, 04 Dec 2026 03:21:35 GMT  
		Size: 12.2 MB (12208523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9eaed9dec1e5b430ade952fb7826242efdee41d0f65a73f42ed2ede5ec1f91e`  
		Last Modified: Fri, 04 Dec 2026 03:21:33 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e29234cc464a0e5044e5007f9f08519aef512a7203f3121310db70b04e06c303`  
		Last Modified: Fri, 04 Dec 2026 03:21:34 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1` - unknown; unknown

```console
$ docker pull registry@sha256:25696add12b73355f2d726ad2f534224600c2b667e35d4c926764ba3c9d3d588
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 KB (259372 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ccdd89df14d686ecbf6d294f8cb4bd613b4d53414364b704296041d8189f4210`

```dockerfile
```

-	Layers:
	-	`sha256:7c0a8d75c3cf6e83a89a1004d4c0ce5142c0d0e5d41341eeefde310aec37319e`  
		Last Modified: Fri, 04 Dec 2026 03:21:34 GMT  
		Size: 245.0 KB (245001 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f23e33cab29bf1d4ad05df73cddc2e10ca2c5d99c05827f450fd3be426abd8bd`  
		Last Modified: Fri, 04 Dec 2026 03:21:33 GMT  
		Size: 14.4 KB (14371 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3.1` - linux; s390x

```console
$ docker pull registry@sha256:c904fe7d801a36b9e6dbf5e7438f57dcaa9d85b5395744a0f28942d7a536f48e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.6 MB (16593280 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0539b8b514cf3bd3f9c6a97afa8fdc43a629213cf4df6c345062adec76437740`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Fri, 04 Dec 2026 02:02:01 GMT
ADD alpine-minirootfs-3.25.0-s390x.tar.gz / # buildkit
# Fri, 04 Dec 2026 02:02:01 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:17:11 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 09 Dec 2026 17:46:44 GMT
RUN set -eux; 	version='3.1.4'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='e8bca42afb26203cab3c82dff2fafdc043d8d7e58e01171fa1726162a4f7d24e' ;; 		aarch64) arch='arm64';   sha256='5354f954868bf14072f9720d284fa52329ac281339ef427ba844d416935f1bc6' ;; 		armhf)   arch='armv6';   sha256='aa5a20f84d30a1262a1d8e7e055dcbaba5ad6563e1938e959ac30711f49fc3fa' ;; 		armv7)   arch='armv7';   sha256='b05aada64e6a5491e37bb8fb8346c7536a6a16d9ae40d39f7d249d43117c2317' ;; 		ppc64le) arch='ppc64le'; sha256='8025505cd5951afda9c001d633902c394692a2fbaa48a3b31abc5dec6915af37' ;; 		s390x)   arch='s390x';   sha256='3fed8bc3fd31493a1ede56708fc94f128dc89713a2642c1a9b2ffdb375159448' ;; 		riscv64) arch='riscv64'; sha256='e7ee8c9290af051b73cde5ba01969d5a3d35f48fc3cb3a3bbdd76c1bb0f23f31' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Wed, 09 Dec 2026 17:46:45 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Wed, 09 Dec 2026 17:46:45 GMT
ENV OTEL_TRACES_EXPORTER=none
# Wed, 09 Dec 2026 17:46:45 GMT
VOLUME [/var/lib/registry]
# Wed, 09 Dec 2026 17:46:45 GMT
EXPOSE map[5000/tcp:{}]
# Wed, 09 Dec 2026 17:46:45 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 09 Dec 2026 17:46:45 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 09 Dec 2026 17:46:45 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:678dd8ae712dc370f8fc08deb563042dd55cacf36703086c9c76cd928e23b4f2`  
		Last Modified: Fri, 04 Dec 2026 02:02:55 GMT  
		Size: 3.7 MB (3729409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11f8379c47f5905e419837c803f89dff72ad107fcec6ab73f6e64b6fe196183c`  
		Last Modified: Tue, 08 Dec 2026 18:17:42 GMT  
		Size: 245.6 KB (245576 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5869f548540f720421e40ecda0aa8350a4974485295800244356b8eb0a779c3c`  
		Last Modified: Wed, 09 Dec 2026 17:47:06 GMT  
		Size: 12.6 MB (12617688 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35365dc980a78ac7fc054e50f601cfc2ee0a9ab446e8a5146446f15d990551e5`  
		Last Modified: Wed, 09 Dec 2026 17:47:06 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8dc30432629662bb429ec44a1ac54029af644e5337388a8e333691174692ffbc`  
		Last Modified: Wed, 09 Dec 2026 17:47:06 GMT  
		Size: 211.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1` - unknown; unknown

```console
$ docker pull registry@sha256:4e9aa303427977959dd8c5c774f7f2c156cf420e3d6a4354774e0c438de6a3a6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.2 KB (259200 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0ac2ac11341835abbcca8599ca11be2e246f989065446b4664b64735c6180d70`

```dockerfile
```

-	Layers:
	-	`sha256:6871fcb65a4b70151573edec33844e703f202747dde3d885c3f122950f1613b2`  
		Last Modified: Wed, 09 Dec 2026 17:47:06 GMT  
		Size: 244.9 KB (244876 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:32bb9ada1ecb2c30e679b448704515b30547d8988aec0f20ff73b295d32f0ffe`  
		Last Modified: Wed, 09 Dec 2026 17:47:06 GMT  
		Size: 14.3 KB (14324 bytes)  
		MIME: application/vnd.in-toto+json

## `registry:3.1.4`

```console
$ docker pull registry@sha256:638d463b27fba27db23aede408d3460dbf887a5062d5035d05cfeea5505df1e7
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

### `registry:3.1.4` - linux; amd64

```console
$ docker pull registry@sha256:d7dbad838027a9f30bac9bf39cb9be62e47b2a90173fd103e81235bc63861309
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.2 MB (17156559 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b6b23895501d36711d710a4dc50f39b200fc039eae5840979af2962daf0744f6`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 17:46:54 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 09 Dec 2026 17:46:55 GMT
RUN set -eux; 	version='3.1.4'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='e8bca42afb26203cab3c82dff2fafdc043d8d7e58e01171fa1726162a4f7d24e' ;; 		aarch64) arch='arm64';   sha256='5354f954868bf14072f9720d284fa52329ac281339ef427ba844d416935f1bc6' ;; 		armhf)   arch='armv6';   sha256='aa5a20f84d30a1262a1d8e7e055dcbaba5ad6563e1938e959ac30711f49fc3fa' ;; 		armv7)   arch='armv7';   sha256='b05aada64e6a5491e37bb8fb8346c7536a6a16d9ae40d39f7d249d43117c2317' ;; 		ppc64le) arch='ppc64le'; sha256='8025505cd5951afda9c001d633902c394692a2fbaa48a3b31abc5dec6915af37' ;; 		s390x)   arch='s390x';   sha256='3fed8bc3fd31493a1ede56708fc94f128dc89713a2642c1a9b2ffdb375159448' ;; 		riscv64) arch='riscv64'; sha256='e7ee8c9290af051b73cde5ba01969d5a3d35f48fc3cb3a3bbdd76c1bb0f23f31' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Wed, 09 Dec 2026 17:46:55 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Wed, 09 Dec 2026 17:46:55 GMT
ENV OTEL_TRACES_EXPORTER=none
# Wed, 09 Dec 2026 17:46:55 GMT
VOLUME [/var/lib/registry]
# Wed, 09 Dec 2026 17:46:55 GMT
EXPOSE map[5000/tcp:{}]
# Wed, 09 Dec 2026 17:46:55 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 09 Dec 2026 17:46:55 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 09 Dec 2026 17:46:55 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd8c6cdfd192b2c1c081843039c1b836bb5a6ae0d83cb22bbfed97984dd6f299`  
		Last Modified: Wed, 09 Dec 2026 17:47:03 GMT  
		Size: 244.5 KB (244458 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7852332e856912d43bf5e6d2cfae77cb492ef6417b5b17de5d36efa6721877ed`  
		Last Modified: Wed, 09 Dec 2026 17:47:03 GMT  
		Size: 13.0 MB (13041409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:413fb9372d29144c99cd0cabc162be311835abae5a1b1a7972722ca31c5080a3`  
		Last Modified: Wed, 09 Dec 2026 17:47:03 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa25839de1897ccd8ffe7596bf4d8b1babbd838e4902ec88b2ad7dfe2505081a`  
		Last Modified: Wed, 09 Dec 2026 17:47:03 GMT  
		Size: 212.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1.4` - unknown; unknown

```console
$ docker pull registry@sha256:71537144f0a0bcbb5bc22e8f9bad88da599d06fd97241568e75ec9035423d005
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.1 KB (259088 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2e6fb493bdfedb3ee53ce5322c2ba143d154c4135030e0496b39c921eeb84dc0`

```dockerfile
```

-	Layers:
	-	`sha256:da4142363dff23f3cf3b6365974b7b93e568765daded3c9e7bcfe1dc30ab90f5`  
		Last Modified: Wed, 09 Dec 2026 17:47:03 GMT  
		Size: 244.8 KB (244763 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2f3135331dcf7da69a4dd4e7bdab6ffb22b58eca3b3ee02ae2f672e65e0576ff`  
		Last Modified: Wed, 09 Dec 2026 17:47:03 GMT  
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
$ docker pull registry@sha256:3d70947127ac21e2ab8f3f14d99ad7517c09892b72ef6fcf27c3794d3735b3e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.2 MB (16241095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:34422856b241a28832fd4df47fab44a9a38f6c4b996c21381236bbef8213fd1e`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 17:45:23 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 09 Dec 2026 17:45:24 GMT
RUN set -eux; 	version='3.1.4'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='e8bca42afb26203cab3c82dff2fafdc043d8d7e58e01171fa1726162a4f7d24e' ;; 		aarch64) arch='arm64';   sha256='5354f954868bf14072f9720d284fa52329ac281339ef427ba844d416935f1bc6' ;; 		armhf)   arch='armv6';   sha256='aa5a20f84d30a1262a1d8e7e055dcbaba5ad6563e1938e959ac30711f49fc3fa' ;; 		armv7)   arch='armv7';   sha256='b05aada64e6a5491e37bb8fb8346c7536a6a16d9ae40d39f7d249d43117c2317' ;; 		ppc64le) arch='ppc64le'; sha256='8025505cd5951afda9c001d633902c394692a2fbaa48a3b31abc5dec6915af37' ;; 		s390x)   arch='s390x';   sha256='3fed8bc3fd31493a1ede56708fc94f128dc89713a2642c1a9b2ffdb375159448' ;; 		riscv64) arch='riscv64'; sha256='e7ee8c9290af051b73cde5ba01969d5a3d35f48fc3cb3a3bbdd76c1bb0f23f31' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Wed, 09 Dec 2026 17:45:24 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Wed, 09 Dec 2026 17:45:24 GMT
ENV OTEL_TRACES_EXPORTER=none
# Wed, 09 Dec 2026 17:45:24 GMT
VOLUME [/var/lib/registry]
# Wed, 09 Dec 2026 17:45:24 GMT
EXPOSE map[5000/tcp:{}]
# Wed, 09 Dec 2026 17:45:24 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 09 Dec 2026 17:45:24 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 09 Dec 2026 17:45:24 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35d3d93aa9d4c9d6971b49449b2d02f4accb8777a0a5cbf6c136cc08dd463b39`  
		Last Modified: Wed, 09 Dec 2026 17:45:34 GMT  
		Size: 247.0 KB (246965 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0276b311ca1ed8f4553163c767649e29bc775f85fae0924f4b6d1f78b5547686`  
		Last Modified: Wed, 09 Dec 2026 17:45:34 GMT  
		Size: 11.8 MB (11788199 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8369348df78a70726c32e58ba7f13440e03ae709ada980ff86c52e28df60185`  
		Last Modified: Wed, 09 Dec 2026 17:45:34 GMT  
		Size: 398.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d1c3366f55617ee556dd4f229f11480b9d48ff233ef7a34c1bf16444c47c4cd`  
		Last Modified: Wed, 09 Dec 2026 17:45:34 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1.4` - unknown; unknown

```console
$ docker pull registry@sha256:d42ac0a5c58ab2a56718b3bd3af9648fa0f2e49725710c8f8acbab81be0fec4a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **258.6 KB (258613 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:de20c3b17b60c422ee78a1b2efdbb8017b0c992dd42189e9dc2faddf8a1f5ab5`

```dockerfile
```

-	Layers:
	-	`sha256:cfaa9eead4d751cd9f3388ff9119667be25277dc8df0cfc157befbb308d40d3c`  
		Last Modified: Wed, 09 Dec 2026 17:45:34 GMT  
		Size: 244.2 KB (244169 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:71413339e16709daa54cb8ed43a9ea2dde5abf10b036ca231c878eede3c25187`  
		Last Modified: Wed, 09 Dec 2026 17:45:34 GMT  
		Size: 14.4 KB (14444 bytes)  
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

### `registry:3.1.4` - linux; s390x

```console
$ docker pull registry@sha256:c904fe7d801a36b9e6dbf5e7438f57dcaa9d85b5395744a0f28942d7a536f48e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.6 MB (16593280 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0539b8b514cf3bd3f9c6a97afa8fdc43a629213cf4df6c345062adec76437740`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Fri, 04 Dec 2026 02:02:01 GMT
ADD alpine-minirootfs-3.25.0-s390x.tar.gz / # buildkit
# Fri, 04 Dec 2026 02:02:01 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:17:11 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 09 Dec 2026 17:46:44 GMT
RUN set -eux; 	version='3.1.4'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='e8bca42afb26203cab3c82dff2fafdc043d8d7e58e01171fa1726162a4f7d24e' ;; 		aarch64) arch='arm64';   sha256='5354f954868bf14072f9720d284fa52329ac281339ef427ba844d416935f1bc6' ;; 		armhf)   arch='armv6';   sha256='aa5a20f84d30a1262a1d8e7e055dcbaba5ad6563e1938e959ac30711f49fc3fa' ;; 		armv7)   arch='armv7';   sha256='b05aada64e6a5491e37bb8fb8346c7536a6a16d9ae40d39f7d249d43117c2317' ;; 		ppc64le) arch='ppc64le'; sha256='8025505cd5951afda9c001d633902c394692a2fbaa48a3b31abc5dec6915af37' ;; 		s390x)   arch='s390x';   sha256='3fed8bc3fd31493a1ede56708fc94f128dc89713a2642c1a9b2ffdb375159448' ;; 		riscv64) arch='riscv64'; sha256='e7ee8c9290af051b73cde5ba01969d5a3d35f48fc3cb3a3bbdd76c1bb0f23f31' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Wed, 09 Dec 2026 17:46:45 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Wed, 09 Dec 2026 17:46:45 GMT
ENV OTEL_TRACES_EXPORTER=none
# Wed, 09 Dec 2026 17:46:45 GMT
VOLUME [/var/lib/registry]
# Wed, 09 Dec 2026 17:46:45 GMT
EXPOSE map[5000/tcp:{}]
# Wed, 09 Dec 2026 17:46:45 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 09 Dec 2026 17:46:45 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 09 Dec 2026 17:46:45 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:678dd8ae712dc370f8fc08deb563042dd55cacf36703086c9c76cd928e23b4f2`  
		Last Modified: Fri, 04 Dec 2026 02:02:55 GMT  
		Size: 3.7 MB (3729409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11f8379c47f5905e419837c803f89dff72ad107fcec6ab73f6e64b6fe196183c`  
		Last Modified: Tue, 08 Dec 2026 18:17:42 GMT  
		Size: 245.6 KB (245576 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5869f548540f720421e40ecda0aa8350a4974485295800244356b8eb0a779c3c`  
		Last Modified: Wed, 09 Dec 2026 17:47:06 GMT  
		Size: 12.6 MB (12617688 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35365dc980a78ac7fc054e50f601cfc2ee0a9ab446e8a5146446f15d990551e5`  
		Last Modified: Wed, 09 Dec 2026 17:47:06 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8dc30432629662bb429ec44a1ac54029af644e5337388a8e333691174692ffbc`  
		Last Modified: Wed, 09 Dec 2026 17:47:06 GMT  
		Size: 211.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1.4` - unknown; unknown

```console
$ docker pull registry@sha256:4e9aa303427977959dd8c5c774f7f2c156cf420e3d6a4354774e0c438de6a3a6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.2 KB (259200 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0ac2ac11341835abbcca8599ca11be2e246f989065446b4664b64735c6180d70`

```dockerfile
```

-	Layers:
	-	`sha256:6871fcb65a4b70151573edec33844e703f202747dde3d885c3f122950f1613b2`  
		Last Modified: Wed, 09 Dec 2026 17:47:06 GMT  
		Size: 244.9 KB (244876 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:32bb9ada1ecb2c30e679b448704515b30547d8988aec0f20ff73b295d32f0ffe`  
		Last Modified: Wed, 09 Dec 2026 17:47:06 GMT  
		Size: 14.3 KB (14324 bytes)  
		MIME: application/vnd.in-toto+json

## `registry:latest`

```console
$ docker pull registry@sha256:66d78699d82f4e3d727920a71d4eea2fca96629a9179a92e3e5374c93283fdf5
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
$ docker pull registry@sha256:d7dbad838027a9f30bac9bf39cb9be62e47b2a90173fd103e81235bc63861309
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.2 MB (17156559 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b6b23895501d36711d710a4dc50f39b200fc039eae5840979af2962daf0744f6`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 17:46:54 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 09 Dec 2026 17:46:55 GMT
RUN set -eux; 	version='3.1.4'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='e8bca42afb26203cab3c82dff2fafdc043d8d7e58e01171fa1726162a4f7d24e' ;; 		aarch64) arch='arm64';   sha256='5354f954868bf14072f9720d284fa52329ac281339ef427ba844d416935f1bc6' ;; 		armhf)   arch='armv6';   sha256='aa5a20f84d30a1262a1d8e7e055dcbaba5ad6563e1938e959ac30711f49fc3fa' ;; 		armv7)   arch='armv7';   sha256='b05aada64e6a5491e37bb8fb8346c7536a6a16d9ae40d39f7d249d43117c2317' ;; 		ppc64le) arch='ppc64le'; sha256='8025505cd5951afda9c001d633902c394692a2fbaa48a3b31abc5dec6915af37' ;; 		s390x)   arch='s390x';   sha256='3fed8bc3fd31493a1ede56708fc94f128dc89713a2642c1a9b2ffdb375159448' ;; 		riscv64) arch='riscv64'; sha256='e7ee8c9290af051b73cde5ba01969d5a3d35f48fc3cb3a3bbdd76c1bb0f23f31' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Wed, 09 Dec 2026 17:46:55 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Wed, 09 Dec 2026 17:46:55 GMT
ENV OTEL_TRACES_EXPORTER=none
# Wed, 09 Dec 2026 17:46:55 GMT
VOLUME [/var/lib/registry]
# Wed, 09 Dec 2026 17:46:55 GMT
EXPOSE map[5000/tcp:{}]
# Wed, 09 Dec 2026 17:46:55 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 09 Dec 2026 17:46:55 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 09 Dec 2026 17:46:55 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd8c6cdfd192b2c1c081843039c1b836bb5a6ae0d83cb22bbfed97984dd6f299`  
		Last Modified: Wed, 09 Dec 2026 17:47:03 GMT  
		Size: 244.5 KB (244458 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7852332e856912d43bf5e6d2cfae77cb492ef6417b5b17de5d36efa6721877ed`  
		Last Modified: Wed, 09 Dec 2026 17:47:03 GMT  
		Size: 13.0 MB (13041409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:413fb9372d29144c99cd0cabc162be311835abae5a1b1a7972722ca31c5080a3`  
		Last Modified: Wed, 09 Dec 2026 17:47:03 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa25839de1897ccd8ffe7596bf4d8b1babbd838e4902ec88b2ad7dfe2505081a`  
		Last Modified: Wed, 09 Dec 2026 17:47:03 GMT  
		Size: 212.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:latest` - unknown; unknown

```console
$ docker pull registry@sha256:71537144f0a0bcbb5bc22e8f9bad88da599d06fd97241568e75ec9035423d005
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.1 KB (259088 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2e6fb493bdfedb3ee53ce5322c2ba143d154c4135030e0496b39c921eeb84dc0`

```dockerfile
```

-	Layers:
	-	`sha256:da4142363dff23f3cf3b6365974b7b93e568765daded3c9e7bcfe1dc30ab90f5`  
		Last Modified: Wed, 09 Dec 2026 17:47:03 GMT  
		Size: 244.8 KB (244763 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2f3135331dcf7da69a4dd4e7bdab6ffb22b58eca3b3ee02ae2f672e65e0576ff`  
		Last Modified: Wed, 09 Dec 2026 17:47:03 GMT  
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
$ docker pull registry@sha256:3d70947127ac21e2ab8f3f14d99ad7517c09892b72ef6fcf27c3794d3735b3e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.2 MB (16241095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:34422856b241a28832fd4df47fab44a9a38f6c4b996c21381236bbef8213fd1e`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 17:45:23 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 09 Dec 2026 17:45:24 GMT
RUN set -eux; 	version='3.1.4'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='e8bca42afb26203cab3c82dff2fafdc043d8d7e58e01171fa1726162a4f7d24e' ;; 		aarch64) arch='arm64';   sha256='5354f954868bf14072f9720d284fa52329ac281339ef427ba844d416935f1bc6' ;; 		armhf)   arch='armv6';   sha256='aa5a20f84d30a1262a1d8e7e055dcbaba5ad6563e1938e959ac30711f49fc3fa' ;; 		armv7)   arch='armv7';   sha256='b05aada64e6a5491e37bb8fb8346c7536a6a16d9ae40d39f7d249d43117c2317' ;; 		ppc64le) arch='ppc64le'; sha256='8025505cd5951afda9c001d633902c394692a2fbaa48a3b31abc5dec6915af37' ;; 		s390x)   arch='s390x';   sha256='3fed8bc3fd31493a1ede56708fc94f128dc89713a2642c1a9b2ffdb375159448' ;; 		riscv64) arch='riscv64'; sha256='e7ee8c9290af051b73cde5ba01969d5a3d35f48fc3cb3a3bbdd76c1bb0f23f31' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Wed, 09 Dec 2026 17:45:24 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Wed, 09 Dec 2026 17:45:24 GMT
ENV OTEL_TRACES_EXPORTER=none
# Wed, 09 Dec 2026 17:45:24 GMT
VOLUME [/var/lib/registry]
# Wed, 09 Dec 2026 17:45:24 GMT
EXPOSE map[5000/tcp:{}]
# Wed, 09 Dec 2026 17:45:24 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 09 Dec 2026 17:45:24 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 09 Dec 2026 17:45:24 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35d3d93aa9d4c9d6971b49449b2d02f4accb8777a0a5cbf6c136cc08dd463b39`  
		Last Modified: Wed, 09 Dec 2026 17:45:34 GMT  
		Size: 247.0 KB (246965 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0276b311ca1ed8f4553163c767649e29bc775f85fae0924f4b6d1f78b5547686`  
		Last Modified: Wed, 09 Dec 2026 17:45:34 GMT  
		Size: 11.8 MB (11788199 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8369348df78a70726c32e58ba7f13440e03ae709ada980ff86c52e28df60185`  
		Last Modified: Wed, 09 Dec 2026 17:45:34 GMT  
		Size: 398.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d1c3366f55617ee556dd4f229f11480b9d48ff233ef7a34c1bf16444c47c4cd`  
		Last Modified: Wed, 09 Dec 2026 17:45:34 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:latest` - unknown; unknown

```console
$ docker pull registry@sha256:d42ac0a5c58ab2a56718b3bd3af9648fa0f2e49725710c8f8acbab81be0fec4a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **258.6 KB (258613 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:de20c3b17b60c422ee78a1b2efdbb8017b0c992dd42189e9dc2faddf8a1f5ab5`

```dockerfile
```

-	Layers:
	-	`sha256:cfaa9eead4d751cd9f3388ff9119667be25277dc8df0cfc157befbb308d40d3c`  
		Last Modified: Wed, 09 Dec 2026 17:45:34 GMT  
		Size: 244.2 KB (244169 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:71413339e16709daa54cb8ed43a9ea2dde5abf10b036ca231c878eede3c25187`  
		Last Modified: Wed, 09 Dec 2026 17:45:34 GMT  
		Size: 14.4 KB (14444 bytes)  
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
$ docker pull registry@sha256:4e25d096446758f13033418f7b476476762be27c8315871c29012db3ca7bd292
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.0 MB (16034622 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:690e2bc62ef130c9a2e0ea2a5866b02ab2b183d0ea89590b1b0f0b3c0bcc7fb6`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Sun, 08 Nov 2026 12:33:46 GMT
ADD alpine-minirootfs-3.24.4-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:33:46 GMT
CMD ["/bin/sh"]
# Sat, 28 Nov 2026 16:26:37 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Fri, 04 Dec 2026 03:20:28 GMT
RUN set -eux; 	version='3.1.3'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='f5aab6783c3cadcb8b9631a21455d7fd5c51cc19beccdac810231c39cc6c12be' ;; 		aarch64) arch='arm64';   sha256='4dedb612b0efc4f73aad69fe767fd9c912a91e7f40c0dd92e71ecc2c11963f32' ;; 		armhf)   arch='armv6';   sha256='64105cb543ac376b37877805fcd7c37eaeba16f135bdefa0195441d2a56a80fc' ;; 		armv7)   arch='armv7';   sha256='6bdd266783e4f00d0002d605ad6f3f82f3db337ff7bc3008ccb701e9ec964c1a' ;; 		ppc64le) arch='ppc64le'; sha256='24796bf0f01abe74998a812ea794dcb703bf6ac27de4fdee00a5906ddb93924c' ;; 		s390x)   arch='s390x';   sha256='4c6a0abbadb9445e935a35e3b129ba5c500f228eafe62d2dc881d1d64656efc5' ;; 		riscv64) arch='riscv64'; sha256='38619c12b1f15c9d52318a76b430521b802e142f250e8152d92a59a0a95f0ade' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Fri, 04 Dec 2026 03:20:28 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Fri, 04 Dec 2026 03:20:28 GMT
ENV OTEL_TRACES_EXPORTER=none
# Fri, 04 Dec 2026 03:20:28 GMT
VOLUME [/var/lib/registry]
# Fri, 04 Dec 2026 03:20:28 GMT
EXPOSE map[5000/tcp:{}]
# Fri, 04 Dec 2026 03:20:28 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 03:20:28 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Fri, 04 Dec 2026 03:20:28 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:248497acdc975d47d1d576f068cfa311688b2fc870a859b6631b3538b043c70e`  
		Last Modified: Sun, 08 Nov 2026 12:34:20 GMT  
		Size: 3.6 MB (3580610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b149d2f5a4780506f794ad23d3979776f833fb442fa1696eceb5443d5181ec46`  
		Last Modified: Sat, 28 Nov 2026 16:30:20 GMT  
		Size: 244.9 KB (244879 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3044046f0541824e1e7999d2857f7fd799164975f2fbd4cf21c3573c8b9c96e`  
		Last Modified: Fri, 04 Dec 2026 03:21:35 GMT  
		Size: 12.2 MB (12208523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9eaed9dec1e5b430ade952fb7826242efdee41d0f65a73f42ed2ede5ec1f91e`  
		Last Modified: Fri, 04 Dec 2026 03:21:33 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e29234cc464a0e5044e5007f9f08519aef512a7203f3121310db70b04e06c303`  
		Last Modified: Fri, 04 Dec 2026 03:21:34 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:latest` - unknown; unknown

```console
$ docker pull registry@sha256:25696add12b73355f2d726ad2f534224600c2b667e35d4c926764ba3c9d3d588
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 KB (259372 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ccdd89df14d686ecbf6d294f8cb4bd613b4d53414364b704296041d8189f4210`

```dockerfile
```

-	Layers:
	-	`sha256:7c0a8d75c3cf6e83a89a1004d4c0ce5142c0d0e5d41341eeefde310aec37319e`  
		Last Modified: Fri, 04 Dec 2026 03:21:34 GMT  
		Size: 245.0 KB (245001 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f23e33cab29bf1d4ad05df73cddc2e10ca2c5d99c05827f450fd3be426abd8bd`  
		Last Modified: Fri, 04 Dec 2026 03:21:33 GMT  
		Size: 14.4 KB (14371 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:latest` - linux; s390x

```console
$ docker pull registry@sha256:c904fe7d801a36b9e6dbf5e7438f57dcaa9d85b5395744a0f28942d7a536f48e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.6 MB (16593280 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0539b8b514cf3bd3f9c6a97afa8fdc43a629213cf4df6c345062adec76437740`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Fri, 04 Dec 2026 02:02:01 GMT
ADD alpine-minirootfs-3.25.0-s390x.tar.gz / # buildkit
# Fri, 04 Dec 2026 02:02:01 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:17:11 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 09 Dec 2026 17:46:44 GMT
RUN set -eux; 	version='3.1.4'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='e8bca42afb26203cab3c82dff2fafdc043d8d7e58e01171fa1726162a4f7d24e' ;; 		aarch64) arch='arm64';   sha256='5354f954868bf14072f9720d284fa52329ac281339ef427ba844d416935f1bc6' ;; 		armhf)   arch='armv6';   sha256='aa5a20f84d30a1262a1d8e7e055dcbaba5ad6563e1938e959ac30711f49fc3fa' ;; 		armv7)   arch='armv7';   sha256='b05aada64e6a5491e37bb8fb8346c7536a6a16d9ae40d39f7d249d43117c2317' ;; 		ppc64le) arch='ppc64le'; sha256='8025505cd5951afda9c001d633902c394692a2fbaa48a3b31abc5dec6915af37' ;; 		s390x)   arch='s390x';   sha256='3fed8bc3fd31493a1ede56708fc94f128dc89713a2642c1a9b2ffdb375159448' ;; 		riscv64) arch='riscv64'; sha256='e7ee8c9290af051b73cde5ba01969d5a3d35f48fc3cb3a3bbdd76c1bb0f23f31' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Wed, 09 Dec 2026 17:46:45 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Wed, 09 Dec 2026 17:46:45 GMT
ENV OTEL_TRACES_EXPORTER=none
# Wed, 09 Dec 2026 17:46:45 GMT
VOLUME [/var/lib/registry]
# Wed, 09 Dec 2026 17:46:45 GMT
EXPOSE map[5000/tcp:{}]
# Wed, 09 Dec 2026 17:46:45 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 09 Dec 2026 17:46:45 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 09 Dec 2026 17:46:45 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:678dd8ae712dc370f8fc08deb563042dd55cacf36703086c9c76cd928e23b4f2`  
		Last Modified: Fri, 04 Dec 2026 02:02:55 GMT  
		Size: 3.7 MB (3729409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11f8379c47f5905e419837c803f89dff72ad107fcec6ab73f6e64b6fe196183c`  
		Last Modified: Tue, 08 Dec 2026 18:17:42 GMT  
		Size: 245.6 KB (245576 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5869f548540f720421e40ecda0aa8350a4974485295800244356b8eb0a779c3c`  
		Last Modified: Wed, 09 Dec 2026 17:47:06 GMT  
		Size: 12.6 MB (12617688 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35365dc980a78ac7fc054e50f601cfc2ee0a9ab446e8a5146446f15d990551e5`  
		Last Modified: Wed, 09 Dec 2026 17:47:06 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8dc30432629662bb429ec44a1ac54029af644e5337388a8e333691174692ffbc`  
		Last Modified: Wed, 09 Dec 2026 17:47:06 GMT  
		Size: 211.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:latest` - unknown; unknown

```console
$ docker pull registry@sha256:4e9aa303427977959dd8c5c774f7f2c156cf420e3d6a4354774e0c438de6a3a6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.2 KB (259200 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0ac2ac11341835abbcca8599ca11be2e246f989065446b4664b64735c6180d70`

```dockerfile
```

-	Layers:
	-	`sha256:6871fcb65a4b70151573edec33844e703f202747dde3d885c3f122950f1613b2`  
		Last Modified: Wed, 09 Dec 2026 17:47:06 GMT  
		Size: 244.9 KB (244876 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:32bb9ada1ecb2c30e679b448704515b30547d8988aec0f20ff73b295d32f0ffe`  
		Last Modified: Wed, 09 Dec 2026 17:47:06 GMT  
		Size: 14.3 KB (14324 bytes)  
		MIME: application/vnd.in-toto+json
