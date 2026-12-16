## `sapmachine:lts-jre-headless-ubuntu-noble`

```console
$ docker pull sapmachine@sha256:6d2f20b8be391131f382fcf030c4ec403d4ecf280f2fbdeda8122bd15b33e926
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
$ docker pull sapmachine@sha256:cdfc041fa972469629b4b644ea3e6a679d1f8bee27fd661ae6fd6c347934bf4e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **89.2 MB (89240964 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0a124ca38495396ba3a7913a958dd759995595542e69aa19cec6ba1c19f6ac48`
-	Default Command: `["bash"]`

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
# Wed, 16 Dec 2026 02:59:26 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jre-headless=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:59:26 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 16 Dec 2026 02:59:26 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64fd77b7f7e605108b1f1c13d0666e45e60f413b87c261f64b20fedc2e64a61f`  
		Last Modified: Wed, 16 Dec 2026 03:00:15 GMT  
		Size: 59.4 MB (59445139 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jre-headless-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:4dd83ef465d6e04299baf3df80365a16159bb1e0facb19996b7ec6993a326828
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2305944 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9cdc1660acb7831a260be20409ea84b9932c555e78c9be4832fc5bc24fcb4a4`

```dockerfile
```

-	Layers:
	-	`sha256:5e25828ebee8ffd38dc574b36eb11e2ac65d3f1ba9dfda6d91e063bb2a7f4dcb`  
		Last Modified: Wed, 16 Dec 2026 03:00:10 GMT  
		Size: 2.3 MB (2293925 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:91e694566783e7387dd4c5295510d45fe47f2d32b624363a9a23c46b3231c5de`  
		Last Modified: Wed, 16 Dec 2026 03:00:10 GMT  
		Size: 12.0 KB (12019 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:lts-jre-headless-ubuntu-noble` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:698b35ca096276ae4efb2985a76bf50e54bc6a6531175665028dd66de0b01fbb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **87.3 MB (87349401 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:52893434f2367d1d8f6411f8a94f948022e971cd8cfe712fad9e0f723f2334b6`
-	Default Command: `["bash"]`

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
# Wed, 16 Dec 2026 03:11:40 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jre-headless=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:11:40 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 16 Dec 2026 03:11:40 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:499ec34203a473c9a1ca8f31c75eee8d06ab74f48a13f274338d0dec93304f12`  
		Last Modified: Wed, 16 Dec 2026 03:12:21 GMT  
		Size: 58.4 MB (58381685 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jre-headless-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:58d11239de36250d91b25a4f5e7500085078cd5ef8ee696f9abc44b8dd983452
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2306673 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:69c81468c88687bc185f7d7f7edae0762294697c5df4f2616b50855d106f77a9`

```dockerfile
```

-	Layers:
	-	`sha256:68e0dc77d47dfac83cf19c0fd332c45f5bd05b5ffd3284d7cae173f886a432e7`  
		Last Modified: Wed, 16 Dec 2026 03:12:19 GMT  
		Size: 2.3 MB (2294465 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3239369b1bc14418330642b15ce713440b77e1f7901c1ff82bb782a637e975de`  
		Last Modified: Wed, 16 Dec 2026 03:12:19 GMT  
		Size: 12.2 KB (12208 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:lts-jre-headless-ubuntu-noble` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:b1004e1ff32582d5f9311c03eb1019cc179038269035c7bca4521a1665c1fcc2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **92.0 MB (92016425 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a3e978e1a08d4f1e9ccbd825c351ec8330e420ef6bf69ad89c176572f2bb1287`
-	Default Command: `["bash"]`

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
# Wed, 16 Dec 2026 06:42:37 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jre-headless=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:42:37 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 16 Dec 2026 06:42:37 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:f70b2dfb8fb4efabcf564cd21a1fcac1661ab65f2513ab91ecbf9c7b59327c97`  
		Last Modified: Mon, 14 Dec 2026 22:16:17 GMT  
		Size: 34.4 MB (34410773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:319208f6f9d08c2862dbfae650ecaa42f12026d2ba372c197139164483bcdb5b`  
		Last Modified: Wed, 16 Dec 2026 06:43:38 GMT  
		Size: 57.6 MB (57605652 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jre-headless-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:ea6fdcc4d2d0476fe7903b101c9f1e585c2a4e443bd65f11e483bb5bfbaf29ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2304422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b6c873e95b74d38f331035815f9f3b3efdbd1a0773fb5d49f69d3bcd055354ce`

```dockerfile
```

-	Layers:
	-	`sha256:05e74f681cf00ee908daab33ae4278031b96521b0bf820fcdc6cf208fcef6e28`  
		Last Modified: Wed, 16 Dec 2026 06:43:37 GMT  
		Size: 2.3 MB (2292316 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:713171aeeecc760e151a66d69bb486ee98a10f1162f6ada10291be0f6f3218f1`  
		Last Modified: Wed, 16 Dec 2026 06:43:36 GMT  
		Size: 12.1 KB (12106 bytes)  
		MIME: application/vnd.in-toto+json
