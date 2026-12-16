## `sapmachine:17-jre-headless-ubuntu-22.04`

```console
$ docker pull sapmachine@sha256:9863afa10d6fd4443cbb807b65f34d34f25ab2c5aa791a06670e02d55401024a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `sapmachine:17-jre-headless-ubuntu-22.04` - linux; amd64

```console
$ docker pull sapmachine@sha256:c703ba8eb8fceeee6881d9028f9c83e16bc7eb20d0de18fa7ef765f05b5f7181
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **85.9 MB (85854842 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2fed658cdeb5900424f99724de2f99cc684aeba581039d973370091ac268b491`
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
# Wed, 16 Dec 2026 03:02:34 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-17-jre-headless=17.0.21.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:02:34 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-17
# Wed, 16 Dec 2026 03:02:34 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cc4a300233529f2aa62e33f752513aff4b4b7bb56e349d7cbf898b9c0cd46b1`  
		Last Modified: Wed, 16 Dec 2026 03:03:16 GMT  
		Size: 56.0 MB (55977634 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:17-jre-headless-ubuntu-22.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:ca0af32abe090e5ef5a80a069400b3fd407e4fca13f8f8387c1e789c6e03c5a4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2320872 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2d5e24e40ad05f533e2e1997cf037457bbf9cb0d68074f48aa9fb3ce3f76f41c`

```dockerfile
```

-	Layers:
	-	`sha256:bdca36137c3d956506deb655ab7c8e5df9e293a964d75722c7348351d74c46a1`  
		Last Modified: Wed, 16 Dec 2026 03:03:15 GMT  
		Size: 2.3 MB (2311273 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8c386578e161a8ec4adb6f51ded8eaa8f5d851774cca1e9086c0ecf7056e3713`  
		Last Modified: Wed, 16 Dec 2026 03:03:14 GMT  
		Size: 9.6 KB (9599 bytes)  
		MIME: application/vnd.in-toto+json
