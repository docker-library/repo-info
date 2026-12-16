## `sapmachine:21-jdk-headless-ubuntu-noble`

```console
$ docker pull sapmachine@sha256:5d03946ec5ce9c7e62e8cb5c583c8afc9a4bb05472b9a06f60ba5f73f325a25f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:21-jdk-headless-ubuntu-noble` - linux; amd64

```console
$ docker pull sapmachine@sha256:20e548827c3e364d5d24f6540dfd207b03c6cc9d727c5b890d50ab2f22a63a1f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **250.7 MB (250748820 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f4fb042319a70e6401b56d44baac8a96f7ff1087363d36d23cdd602d3780eac`
-	Default Command: `["jshell"]`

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
# Wed, 02 Dec 2026 05:23:40 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jdk-headless=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:23:40 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 02 Dec 2026 05:23:40 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:16e948654417886044cd57a76934f6ef0fa7ffc69c6d98c380d3ca89555c89be`  
		Last Modified: Wed, 02 Dec 2026 05:24:01 GMT  
		Size: 221.0 MB (220954999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jdk-headless-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:5d2bd46644824485b3664012b5e0eb20e84aee510ceb5b02dc38b611bba34e55
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2370501 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:be881c9349c57a2993d649451bb2687812e02e4695b368ec30663a5e9c26f8cc`

```dockerfile
```

-	Layers:
	-	`sha256:43fb8fa71950f4caf40415c18585cdfe43753db7392a78cc82dff0510e226fac`  
		Last Modified: Wed, 02 Dec 2026 05:23:57 GMT  
		Size: 2.4 MB (2359511 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:087c64a720bbbd2ed5b5ed75f81962e4df21897ed73bee401b2546bca4be339d`  
		Last Modified: Wed, 02 Dec 2026 05:23:57 GMT  
		Size: 11.0 KB (10990 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:21-jdk-headless-ubuntu-noble` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:76dd178a7ce6be5e669826fb0f4bd63fdc58eefd83337161b331227bbf1a7c15
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **245.7 MB (245713574 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:250781347924fb597958e27f504820195a40b9839ac9c06ede3748843be5b05c`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:14:26 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jdk-headless=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:14:26 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 16 Dec 2026 03:14:26 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae2d69373979f80a83a7a2359c53a74b5c350c7c34f5bd89a259483b32f5e24f`  
		Last Modified: Wed, 16 Dec 2026 03:15:14 GMT  
		Size: 216.7 MB (216745858 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jdk-headless-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:14dff578d721144034c4f3d1676f8fe78df2a1a29a4e35c72f2ba1a10954caea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2383567 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:92ae06a163351869ee031f1c2423182c6805e2b66f8eeeb448c0c25e81132c9e`

```dockerfile
```

-	Layers:
	-	`sha256:ab5c2cab86cce82360dad70fb5bc9c247842dd70be3d5da074522e4ce7b4dd30`  
		Last Modified: Wed, 16 Dec 2026 03:15:10 GMT  
		Size: 2.4 MB (2372425 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:019fb7ae7268c14ec9362dc927b9bd798116e2456e775ca6e30377efe631a77c`  
		Last Modified: Wed, 16 Dec 2026 03:15:09 GMT  
		Size: 11.1 KB (11142 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:21-jdk-headless-ubuntu-noble` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:9244b1f7ffe44ecd1eb3b9c51d11ce6ddbb5e959b189b079c0620b5221538f51
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **255.3 MB (255252195 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:95522f3558227286f4f0c7ef5eb6ade7747f6ef0ad2c3170a22e8e532a8e32df`
-	Default Command: `["jshell"]`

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
# Wed, 02 Dec 2026 06:34:27 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jdk-headless=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:34:27 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 02 Dec 2026 06:34:27 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e97fe791140aaff1f261ad1201cff1a885e51d48fb02f898a67124bdec5a425`  
		Last Modified: Wed, 02 Dec 2026 06:35:20 GMT  
		Size: 220.8 MB (220842410 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jdk-headless-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:c59b8edaa91400f84b84b379f81b5761f6e1a7f7911200a8fd2620c0d3aa092c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2368040 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3491d51550224557fdc3222dfd1f218cc49374392be837cd59a6ea00756dcc6f`

```dockerfile
```

-	Layers:
	-	`sha256:ed64e69ad80263301be5a3cef28341883626f32602b8643a7eb80d3d4603e11c`  
		Last Modified: Wed, 02 Dec 2026 06:35:15 GMT  
		Size: 2.4 MB (2356982 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6a9d35b1a64a1267cea01e5a49ee4d0c5165dcac6bbcfa003e1675e581dde228`  
		Last Modified: Wed, 02 Dec 2026 06:35:15 GMT  
		Size: 11.1 KB (11058 bytes)  
		MIME: application/vnd.in-toto+json
