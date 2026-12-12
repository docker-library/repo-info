<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `registry`

-	[`registry:3`](#registry3)
-	[`registry:3.1`](#registry31)
-	[`registry:3.1.4`](#registry314)
-	[`registry:latest`](#registrylatest)

## `registry:3`

```console
$ docker pull registry@sha256:478f5cb50b0be69cec368703677c25cfc92f69b47dc35ad0d79f797f461f00d2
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
$ docker pull registry@sha256:478f5cb50b0be69cec368703677c25cfc92f69b47dc35ad0d79f797f461f00d2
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
$ docker pull registry@sha256:478f5cb50b0be69cec368703677c25cfc92f69b47dc35ad0d79f797f461f00d2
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
$ docker pull registry@sha256:478f5cb50b0be69cec368703677c25cfc92f69b47dc35ad0d79f797f461f00d2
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
