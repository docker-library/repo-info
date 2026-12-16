## `sapmachine:17-jdk-ubuntu-jammy`

```console
$ docker pull sapmachine@sha256:bd6b5764e0da95bc5b0a3e30d9a9c625731d8f1e2f31b3e0187f1a591980208e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `sapmachine:17-jdk-ubuntu-jammy` - linux; amd64

```console
$ docker pull sapmachine@sha256:2c76b302b9f3273f3e0cd594e4e038c7b1ed446e639552d926e7d36b6540664d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **234.7 MB (234749032 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7f2cca49e10e09369724c329024fb8613a4231dd850a12b6ace2ee9b5cee98d2`
-	Default Command: `["jshell"]`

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
# Wed, 16 Dec 2026 03:03:01 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-17-jdk=17.0.21.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:03:01 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-17
# Wed, 16 Dec 2026 03:03:01 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2f60bde835fbdcf89d2f7e32340c668792a97018c96003ac400b0c1dea10333`  
		Last Modified: Wed, 16 Dec 2026 03:03:56 GMT  
		Size: 204.9 MB (204871824 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:17-jdk-ubuntu-jammy` - unknown; unknown

```console
$ docker pull sapmachine@sha256:f5be41f45a66019630f8452cf5593c4e44049154a390438fab87940f514e7433
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 MB (2658585 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:146728f772d6cf0a1993e5b53739e037ceeb0606cd2524ee9b20a70ee1e76c91`

```dockerfile
```

-	Layers:
	-	`sha256:ad582071247b5980341c0a314c7ee2027a6aaaa94ffec66da77a4436a5a11fdd`  
		Last Modified: Wed, 16 Dec 2026 03:03:51 GMT  
		Size: 2.6 MB (2647768 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ddd716c33577641fc87814049a92881864f0a61cc2c5c47f9317b4c7f97c685b`  
		Last Modified: Wed, 16 Dec 2026 03:03:51 GMT  
		Size: 10.8 KB (10817 bytes)  
		MIME: application/vnd.in-toto+json
