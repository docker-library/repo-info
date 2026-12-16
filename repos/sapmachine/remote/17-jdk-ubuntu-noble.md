## `sapmachine:17-jdk-ubuntu-noble`

```console
$ docker pull sapmachine@sha256:8fd80a82488691a31364a13a622d4a53d5b8685adbdd2ab05782ce25d2a0c58a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `sapmachine:17-jdk-ubuntu-noble` - linux; amd64

```console
$ docker pull sapmachine@sha256:fe9ce12168f54ab6b406b031d4d8af5a4b17ccc39e646336cf6b2af2f56899e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **235.1 MB (235053176 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:36851c37ac311b3883ce571fa28af7e13c79e0964c195888bcf852c49532ed87`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:02:21 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-17-jdk=17.0.21.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:02:21 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-17
# Wed, 16 Dec 2026 03:02:21 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44582e75451d789d1b246bd466fde4ba2f801191aa5124b119ea15e815d6317b`  
		Last Modified: Wed, 16 Dec 2026 03:03:09 GMT  
		Size: 205.3 MB (205257351 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:17-jdk-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:6ee532c1914be7af0bffa3366d85c75d038e5c838129d4680be46e87573db187
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2633758 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c2692417c5fd01880a15b405aa24b1c7fc4e7296c4ad079e3b0d681810f7a777`

```dockerfile
```

-	Layers:
	-	`sha256:edb93132aa36f6833ee8fa41e903cc578fce7e33a2f30292df5f61bef819a9f7`  
		Last Modified: Wed, 16 Dec 2026 03:03:04 GMT  
		Size: 2.6 MB (2620414 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:54e115cea6417fce21af69f82e8f5ead4e46d643b24704fcf47a670ce89a522a`  
		Last Modified: Wed, 16 Dec 2026 03:03:04 GMT  
		Size: 13.3 KB (13344 bytes)  
		MIME: application/vnd.in-toto+json
