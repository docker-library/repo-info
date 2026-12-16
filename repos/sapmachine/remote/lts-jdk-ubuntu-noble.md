## `sapmachine:lts-jdk-ubuntu-noble`

```console
$ docker pull sapmachine@sha256:f3c7f6a9fa98565b60cbd737de1b2d60b026acfe58fefb4bd00cc312d390ad25
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:lts-jdk-ubuntu-noble` - linux; amd64

```console
$ docker pull sapmachine@sha256:083551b9e4dcdc27b25cd5e5c5ea9fd5a98e6e400ce9961a8f58a129cfa9a160
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **168.6 MB (168628308 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cdc52d17943f564343e1932904fbd13213f0638573230bc410995000027c15da`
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
# Wed, 16 Dec 2026 02:59:51 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jdk=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:59:51 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 16 Dec 2026 02:59:51 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:666ca8719cb8009ae3e4a0ec0bd25656fbafbf3c89beb7684f11d9b61f042f4a`  
		Last Modified: Wed, 16 Dec 2026 03:00:37 GMT  
		Size: 138.8 MB (138832483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jdk-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:90cca42af276bc5dd1660a68ecf80372fc18ab5d888d1a1542c5f29103ce8fa7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2584166 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ebc9fe3632c9bf074e0f550e22b2bb68a866deacdaec5f84fe497ccdc7d9833`

```dockerfile
```

-	Layers:
	-	`sha256:78af45d06aaa0be9c70fab8498956591d121ed851b379afb2ed7d20fe6945e94`  
		Last Modified: Wed, 16 Dec 2026 03:00:33 GMT  
		Size: 2.6 MB (2568552 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dd8ea8e0edbf67056c96448d136472ae42f207fcecb1219f114d623ad370bd4c`  
		Last Modified: Wed, 16 Dec 2026 03:00:33 GMT  
		Size: 15.6 KB (15614 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:lts-jdk-ubuntu-noble` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:ef2ab7e675b442d653f721c74117dcaf3a34a699a54c24f5487ca1e731992355
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **166.8 MB (166780986 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7b75b31a249e532c3b3e56c2004a6519feff38b91d958317a0dfd4d7aed14aa9`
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
# Wed, 16 Dec 2026 03:12:41 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jdk=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:12:41 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 16 Dec 2026 03:12:41 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8d31b4ec6185091571f3b388cb441083c5be6d8b203c15a7dba56f50e26b46c`  
		Last Modified: Wed, 16 Dec 2026 03:13:29 GMT  
		Size: 137.8 MB (137813270 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jdk-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:c1bcd69db7a1683f9a10e72ff6bcc739e1db8e4d8d0a4b4ee3a2621801094729
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2585191 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7a3ae204eedfda29e623691f3f149319273f156ddf7dad175846d225043d075c`

```dockerfile
```

-	Layers:
	-	`sha256:6f4bf356b03b66514bae5de82dd9c33d20997d197bec6b987d66d0dd6e64af0f`  
		Last Modified: Wed, 16 Dec 2026 03:13:26 GMT  
		Size: 2.6 MB (2569245 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:feb61e5b507bb747b53c834440e5d417a1f0a6972ea60dcf4aa7b03f5b74642e`  
		Last Modified: Wed, 16 Dec 2026 03:13:26 GMT  
		Size: 15.9 KB (15946 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:lts-jdk-ubuntu-noble` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:95b16663d98d01d1237e8934da10b04cdb900d1b5bca8043d4ba06374741705f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **171.1 MB (171101270 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:41d4b854cbc7940ecee7e24de976fa148e74f11ff46659c1962a1a184743225a`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 14 Dec 2026 21:29:58 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:29:58 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:29:58 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:30:02 GMT
ADD file:1a076e2544e1837892fbd5041fd01422247d88e9d21fdc317453fa0aa494c7b4 in / 
# Mon, 14 Dec 2026 21:30:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 06:46:59 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jdk=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:46:59 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 16 Dec 2026 06:46:59 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:f70b2dfb8fb4efabcf564cd21a1fcac1661ab65f2513ab91ecbf9c7b59327c97`  
		Last Modified: Mon, 14 Dec 2026 22:16:17 GMT  
		Size: 34.4 MB (34410773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d9528e8ce97431c4f59ddd6b1ebed43ac02a211458e6e009b4491f2abf0ca185`  
		Last Modified: Wed, 16 Dec 2026 06:48:28 GMT  
		Size: 136.7 MB (136690497 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jdk-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:b6af71bfda5ec67d837ccb790b327883930109028c7abe234d84fb4577ba1789
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2582868 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6b657ff8be11f3c3b5132c2371ccdfa983375648a0a0762c24d12f2526c78ac9`

```dockerfile
```

-	Layers:
	-	`sha256:a68b06d49db96ed71dba5b1c458c98fd31167fc0ad4239c9bfa3dcbbcb180da7`  
		Last Modified: Wed, 16 Dec 2026 06:48:24 GMT  
		Size: 2.6 MB (2567096 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f3e1bc31556482508f230f5215575f34173a81e1ab469947cd5de13a4bd62f13`  
		Last Modified: Wed, 16 Dec 2026 06:48:24 GMT  
		Size: 15.8 KB (15772 bytes)  
		MIME: application/vnd.in-toto+json
