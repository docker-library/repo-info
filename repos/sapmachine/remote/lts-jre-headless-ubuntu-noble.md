## `sapmachine:lts-jre-headless-ubuntu-noble`

```console
$ docker pull sapmachine@sha256:be915a46a1d2d9052f3f03374c87a01e362f3ba46445bba91a9ef4ac2b934f73
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:lts-jre-headless-ubuntu-noble` - linux; amd64

```console
$ docker pull sapmachine@sha256:16aac15d8cb2c58e56f9815ed079de8bfdacdccf68e45721964ecafeb138a002
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **91.6 MB (91647133 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:983ac17fce1f310476ba9348749817aba7d7bedcf6a907fad3b4d23d547f301a`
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
# Wed, 02 Dec 2026 05:23:04 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jre-headless=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:23:04 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 02 Dec 2026 05:23:04 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3517bf9d5d628fedf4643b7cb77fd62b7faf2184add7a904a518f4f173bb523b`  
		Last Modified: Wed, 02 Dec 2026 05:23:18 GMT  
		Size: 61.9 MB (61853312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jre-headless-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:713798d9ed8681b6e4f096b81fb598caded737bd0a5f901272ce817127e520fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2293538 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7e4db566bd3680787676969abff1743d6234f2bb2a7ba1e47b00ee9745041153`

```dockerfile
```

-	Layers:
	-	`sha256:1746373b8d6ddb1af980b61fec7a07e8cad50bc949d038b62511e740d80c6790`  
		Last Modified: Wed, 02 Dec 2026 05:23:16 GMT  
		Size: 2.3 MB (2281518 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ff9637c90eab1dbe4f0f55f32ac7a49898924501e3cd0345284b236d3c28bfd9`  
		Last Modified: Wed, 02 Dec 2026 05:23:16 GMT  
		Size: 12.0 KB (12020 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:lts-jre-headless-ubuntu-noble` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:83b3c41d46be06f28c3824545228b359bf706d6faaa299d246060a208c6bc10e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **89.6 MB (89607625 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3667b00d867f1eafff83cd0f2a230aba42eecfec3cb32b04166ae15017d199dd`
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
# Wed, 02 Dec 2026 05:23:04 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jre-headless=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:23:04 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 02 Dec 2026 05:23:04 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be60d1365a6afc1457fa05e14be1bf86d6223160225300cbc5a53bbca40c37c3`  
		Last Modified: Wed, 02 Dec 2026 05:23:17 GMT  
		Size: 60.6 MB (60643246 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jre-headless-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:9a517bb8cebb1bacb483573001fcc9b74222fa4f0bdb4b91f3459fd21b4b68f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2294263 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f64d610b8ad95ee9ffcb3af2d8f16a61809145df8aba5ad53d98bd1bf0ddfaac`

```dockerfile
```

-	Layers:
	-	`sha256:96c171e5032cd9e0b91d69df02cae0eee7b82c5ec83e8bd894d0c86fe1d9ba6a`  
		Last Modified: Wed, 02 Dec 2026 05:23:16 GMT  
		Size: 2.3 MB (2282058 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1c1fe14c5b1c8fb27b6028ad943fccdc7bc3751ca8c8153b83c92e195d086377`  
		Last Modified: Wed, 02 Dec 2026 05:23:16 GMT  
		Size: 12.2 KB (12205 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:lts-jre-headless-ubuntu-noble` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:88b7087bd5cf4f687a572b3c943a3bedda7a7d23703e5f1c12574d395408c088
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **94.7 MB (94709065 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5c2e6961e10985ff905d371d632e7fe261c04a3a1ed26d1a001417e427dd946d`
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
# Wed, 02 Dec 2026 06:29:30 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jre-headless=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:29:30 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 02 Dec 2026 06:29:30 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0345ad2f3287cde92f8c0892d38f16d204ea441f6f6cd3b6430064bbc900f06`  
		Last Modified: Wed, 02 Dec 2026 06:30:03 GMT  
		Size: 60.3 MB (60299280 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jre-headless-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:f3eb6d13bffc62321656fd3f54f2645f7a862ce17a9cf60a4a1617e594358ce4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2292429 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:32cfb153b5a4cb4bb343c2bc5a747ea72082ece0e49acc2574b9517023f0c4a3`

```dockerfile
```

-	Layers:
	-	`sha256:a0d190646cb8510df2ff0d38ae87189df3d5fc1fa5cbe0c8d46f76a064f3c4b8`  
		Last Modified: Wed, 02 Dec 2026 06:30:02 GMT  
		Size: 2.3 MB (2280323 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9fafedf1daf5da19083e6e7a4a65ff4d76f3473c7defca72252365e961a0d0f3`  
		Last Modified: Wed, 02 Dec 2026 06:30:01 GMT  
		Size: 12.1 KB (12106 bytes)  
		MIME: application/vnd.in-toto+json
