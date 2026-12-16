## `sapmachine:17-jre-ubuntu-22.04`

```console
$ docker pull sapmachine@sha256:91afe40541d0c19fd8ef4a87dd80203f2df16914e7aac743b46e4e91e019d2f5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `sapmachine:17-jre-ubuntu-22.04` - linux; amd64

```console
$ docker pull sapmachine@sha256:f87d9949abc64fa7d61c584d7a34c714da24dbf4eee8e5fd3618071a04603556
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **87.5 MB (87489850 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1ad45b2c66955e23081d2a671262a5c6a302b2167389b2cf81eecad89f3c500b`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:02:43 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-17-jre=17.0.21.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:02:43 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-17
# Wed, 16 Dec 2026 03:02:43 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a7971e04e54c474a7c7bc7a3ca10c5c9ad7889619bb58e5781bb3ac701fd40f`  
		Last Modified: Wed, 16 Dec 2026 03:03:27 GMT  
		Size: 57.6 MB (57612642 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:17-jre-ubuntu-22.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:c46b5c89d7c23fd8ee2e173bd642f01cced9dab4642283f998b5eaeeff6df5ff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2573024 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9cf1cc6bbf3363a15c3a579f541993f2cd8513b2bcffacaedc0a261401d1a469`

```dockerfile
```

-	Layers:
	-	`sha256:e8267f492028f3146e8b2151e853fdda0ea58eaea14605ba9b66b14c71c27a0b`  
		Last Modified: Wed, 16 Dec 2026 03:03:26 GMT  
		Size: 2.6 MB (2563536 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ff3f498121c9181655d17302ca5e1258d5be70f3793e34c84925f34b8748930a`  
		Last Modified: Wed, 16 Dec 2026 03:03:26 GMT  
		Size: 9.5 KB (9488 bytes)  
		MIME: application/vnd.in-toto+json
