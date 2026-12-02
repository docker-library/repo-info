## `sapmachine:21-jre-ubuntu-24.04`

```console
$ docker pull sapmachine@sha256:b962ae1509ecfff62bd65871107c5e0dca58e9609bbb9053de13f45f5002b7a1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:21-jre-ubuntu-24.04` - linux; amd64

```console
$ docker pull sapmachine@sha256:d07b072238b6735157b0f157e428f2e48a97a8f5c5f4b34b8f992e9b9901ecdc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **96.2 MB (96192294 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9ce70f53741116e66c1afab0ead59e7bd4b9d8e3826be20b90fe8a2dfadbe83`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:23:28 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jre=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:23:28 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 02 Dec 2026 05:23:28 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1769a8d45aef5953a856b8146613a09b26661ec15c3bfabae49cf5b0bc3261f5`  
		Last Modified: Wed, 02 Dec 2026 05:23:42 GMT  
		Size: 66.4 MB (66398473 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jre-ubuntu-24.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:9c1ecd8f2430d37ab8721c6486296a92746376aff165488a02b9bda72e6b0ef2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2533914 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:27f87c34b061f0d7d6e049e39d91e347cf80206f9c1eeeeed8319ce2cd4ba374`

```dockerfile
```

-	Layers:
	-	`sha256:d7fda2ce8b8f9d6f29acf34c3c60a6bc611222cc569983ed3f8de0b044e73ee2`  
		Last Modified: Wed, 02 Dec 2026 05:23:40 GMT  
		Size: 2.5 MB (2523112 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:11d73f5fa37932ce151ad3121d7295d75f037e5e6258a2ad0cb8fb6f9fc0223e`  
		Last Modified: Wed, 02 Dec 2026 05:23:40 GMT  
		Size: 10.8 KB (10802 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:21-jre-ubuntu-24.04` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:dd5224371b16a4dd558e6a7b12c3449c1be5ed08dbcb267bf6185bdcb953d34a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **94.4 MB (94408200 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a611c3cf63207f5a68bf0f62bef09b0f706ba2dff41d61708c61ebb9a7c76f2a`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:23:31 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jre=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:23:31 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 02 Dec 2026 05:23:31 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3feeda11322adf332994210670254f29de2d7403e5194f5ac3712a8e97b7f740`  
		Last Modified: Wed, 02 Dec 2026 05:23:46 GMT  
		Size: 65.4 MB (65443821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jre-ubuntu-24.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:8b12da792e4b1ab00619e3dbe98f4054c4cce72883aa10744b0d08cf21090487
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2534582 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:89da6308818808700d269ffd7c5080751f3cb855168cfcc40dfcab77dc603919`

```dockerfile
```

-	Layers:
	-	`sha256:68d855f3dae6908395c639da434e6dca10a2ccad1a7da0b42401f986ccd79625`  
		Last Modified: Wed, 02 Dec 2026 05:23:44 GMT  
		Size: 2.5 MB (2523628 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a4c4418740e1a42e27302c38d1ed71adff5774c9321e83a01301eeab50a56b44`  
		Last Modified: Wed, 02 Dec 2026 05:23:43 GMT  
		Size: 11.0 KB (10954 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:21-jre-ubuntu-24.04` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:23e0b72852e8fc8c4b028c264c50d94533941dc47073d9e418351c63adcc4b2c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **100.9 MB (100880543 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9b1e666b505987d2517c07ac492cb6e5b4a1381776c3b0228293703fe706a852`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 10:51:47 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:51:47 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:51:47 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:51:50 GMT
ADD file:919222065eeb9f17fc6f294aa5c8def031d5da8933592cf8349e405ab619f174 in / 
# Mon, 23 Nov 2026 10:51:51 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 06:32:58 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jre=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:32:58 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 02 Dec 2026 06:32:58 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2af637f8e42f3f36507ffa84d9b77cc54376f9e9f5b26d84e34f84475ab7311c`  
		Last Modified: Wed, 02 Dec 2026 06:33:27 GMT  
		Size: 66.5 MB (66470758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jre-ubuntu-24.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:33cf18de1b196cde683a363f183ab074b1bd3d49c1fa1de0b8eff8921c7f3d66
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2533480 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a7dd31d8427f054def29a14110083cf372778ee8af8988a1155ee9938ccc578a`

```dockerfile
```

-	Layers:
	-	`sha256:55ed3f27bc8789d801b96647a69b89637270cbaf38cdb22469e2ec8c6e60fefb`  
		Last Modified: Wed, 02 Dec 2026 06:33:25 GMT  
		Size: 2.5 MB (2522610 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:02b54a2e265c03b167761d9896c883c323635503dc98067a3637153af3742dc6`  
		Last Modified: Wed, 02 Dec 2026 06:33:25 GMT  
		Size: 10.9 KB (10870 bytes)  
		MIME: application/vnd.in-toto+json
