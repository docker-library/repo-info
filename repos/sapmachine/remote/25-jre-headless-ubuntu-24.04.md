## `sapmachine:25-jre-headless-ubuntu-24.04`

```console
$ docker pull sapmachine@sha256:2da63e83d645ca9c818852623b61c4209ef7d0da99a725dce42f52e4c66b7853
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:25-jre-headless-ubuntu-24.04` - linux; amd64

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

### `sapmachine:25-jre-headless-ubuntu-24.04` - unknown; unknown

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

### `sapmachine:25-jre-headless-ubuntu-24.04` - linux; arm64 variant v8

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

### `sapmachine:25-jre-headless-ubuntu-24.04` - unknown; unknown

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

### `sapmachine:25-jre-headless-ubuntu-24.04` - linux; ppc64le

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

### `sapmachine:25-jre-headless-ubuntu-24.04` - unknown; unknown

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
