## `sapmachine:21-jre-headless-ubuntu-noble`

```console
$ docker pull sapmachine@sha256:a569c7543265a3a45ab27acf6068b8d24bfa9ee302810e14cce4366b94db6a20
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:21-jre-headless-ubuntu-noble` - linux; amd64

```console
$ docker pull sapmachine@sha256:f48c2d9bee322fcdc921987ec75d915023ff3c9d2039a3bb525a20e1504726b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **94.6 MB (94623725 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:33f5a0d045786afd07f29df12b8fa70e09452d37a94dfea6f7f9a25baf14d9da`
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
# Wed, 02 Dec 2026 05:23:09 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jre-headless=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:23:09 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 02 Dec 2026 05:23:09 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3d6a18af8b46902cf1d8d38a7ef49c3aed891768f3b71d384a21f63fc19c226`  
		Last Modified: Wed, 02 Dec 2026 05:23:23 GMT  
		Size: 64.8 MB (64829904 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jre-headless-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:4e8614d5d14f4dba709ad255f8a083adbe7cec02edce59d661f573c1622bc537
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2286975 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5975d6c227919207c1d6d15ed1f64038e70072d08b9c44b95d08ead421f263d1`

```dockerfile
```

-	Layers:
	-	`sha256:f0a7595dcd7e76cce9c782c764da4bc6220b731b4d7de1a35fc7bc43f14097a7`  
		Last Modified: Wed, 02 Dec 2026 05:23:22 GMT  
		Size: 2.3 MB (2275990 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0052c34efd4649fda80100aac9b841f0d52170089bc1c9b3a7a87a7ea04e2104`  
		Last Modified: Wed, 02 Dec 2026 05:23:22 GMT  
		Size: 11.0 KB (10985 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:21-jre-headless-ubuntu-noble` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:187f4281ca6c53cba19e848f54e36139619559052f1f3b2111ae52e055de1a9e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **92.8 MB (92837084 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ca3bee894f270dfc417f8ee8561feb62bc7c2a0317d3b25d1b30d62b17049b16`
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
# Wed, 02 Dec 2026 05:23:11 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jre-headless=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:23:11 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 02 Dec 2026 05:23:11 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:951c8fd9e163893f64571b745928463fbd796106de31e45fafebea44f9969a11`  
		Last Modified: Wed, 02 Dec 2026 05:23:26 GMT  
		Size: 63.9 MB (63872705 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jre-headless-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:54a41059268923305b855e09dcb800a3f7f6c4f8854d9457c2cfaec184d009f8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2287634 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:616f98530902fc964b70b975fe0a2b1d01d783221c3ef6bcd1769b1d3aee6df1`

```dockerfile
```

-	Layers:
	-	`sha256:4cafdc99adc105d7d1d5b96a741cf9a642ef8b41ecf32a1040ed2162e65f72ac`  
		Last Modified: Wed, 02 Dec 2026 05:23:24 GMT  
		Size: 2.3 MB (2276497 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4b487fe8b414f86ab2f2cfdf44b57449ee1b8b85b25b4f898c9b04ed62092b84`  
		Last Modified: Wed, 02 Dec 2026 05:23:24 GMT  
		Size: 11.1 KB (11137 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:21-jre-headless-ubuntu-noble` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:2da2958d40e57ef6b233e127a7c1694599a9d8e3a25aa6d5ab0fdc141a05c5e5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **99.1 MB (99062312 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1871937cbd6859f88a37941b2ba27cc0cc59d03b1d0e57a59f83d9fffcdff158`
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
# Wed, 02 Dec 2026 06:32:52 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jre-headless=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:32:52 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 02 Dec 2026 06:32:52 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a41f0ffe6b10c7e8cde5b63869fa90cd9625163c7d10b4b9b83183e4eb3f0693`  
		Last Modified: Wed, 02 Dec 2026 06:33:22 GMT  
		Size: 64.7 MB (64652527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jre-headless-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:99f984a628f20c1bcf2361cf163fcb52e2902ac2f9074d3a28815088505363d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2286460 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:011e4b53dd112ae46246de9b4e8cb0212259d479600a00b20a97b82e3ffd1cf3`

```dockerfile
```

-	Layers:
	-	`sha256:0f56c89ab19c953972e7a7108d5520221c54b8e4fb9914144d3e19e8b69be7a3`  
		Last Modified: Wed, 02 Dec 2026 06:33:20 GMT  
		Size: 2.3 MB (2275407 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:733ed4149bdd923da066550ae65bcbe738d3df6a35fcde3b9fd31799c9487695`  
		Last Modified: Wed, 02 Dec 2026 06:33:20 GMT  
		Size: 11.1 KB (11053 bytes)  
		MIME: application/vnd.in-toto+json
