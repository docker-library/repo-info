## `sapmachine:27-jdk-ubuntu-24.04`

```console
$ docker pull sapmachine@sha256:aef0211cb530b4a0e8d552cc75ea033a8a2ec08265dad0f29541c9306d6166a5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:27-jdk-ubuntu-24.04` - linux; amd64

```console
$ docker pull sapmachine@sha256:ba212bd0f92158593856a18f454b0e2a70d326fb50df02b80e5df39be246e7bc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **171.9 MB (171893709 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c6c550f0674ffe798bb1e6b6d20e155851e6ba0ca6f61c399d7afda7f85d2f0`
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
# Wed, 02 Dec 2026 05:22:57 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jdk=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:57 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 02 Dec 2026 05:22:57 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f439394e1eb17e7b3ac31db69e946d776e0f99eed5006fbae7338a6327fb20fd`  
		Last Modified: Wed, 02 Dec 2026 05:23:14 GMT  
		Size: 142.1 MB (142099888 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jdk-ubuntu-24.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:7caffdc0fa9737baee4f1407bb57b4dbd0539c7ffee70b294e1865f3e59e97d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2568651 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ec0a5ab486c6bc92bd9187f40e8112840b93ba6f26f7ede163f804881e95e830`

```dockerfile
```

-	Layers:
	-	`sha256:334b3af07e790167bb7824b8782947940ba57a057532dd0a40373de98786d600`  
		Last Modified: Wed, 02 Dec 2026 05:23:11 GMT  
		Size: 2.6 MB (2552779 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b615d23c4d6a9a4930c2582de9364d960721f750c39757aa42b38e136e90ab42`  
		Last Modified: Wed, 02 Dec 2026 05:23:11 GMT  
		Size: 15.9 KB (15872 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:27-jdk-ubuntu-24.04` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:262124d541ed33fbb51a968343cf01c957dce909a0a986df029bdd2de35043ed
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **167.8 MB (167755841 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c97cae157b3fcd11edc8d4a1db93c9c0940e39167d53cc726ac2f3c673567609`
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
# Wed, 16 Dec 2026 03:10:25 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jdk=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:10:25 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 16 Dec 2026 03:10:25 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00d4dcda055fd4dc03932ec7a846fc1d0828c41a8d432cffeefafec7f142e392`  
		Last Modified: Wed, 16 Dec 2026 03:11:13 GMT  
		Size: 138.8 MB (138788125 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jdk-ubuntu-24.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:f1e15ee382cbd2712fdb3aba574afd5925abd638bf6a6efe9a873645d11e17f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2582559 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0a119c5fffe77f61674e2ce4dbcb730bd3a8a94740d8270a608966d858ad84ca`

```dockerfile
```

-	Layers:
	-	`sha256:72248d1878aefae4f3daeb70a5b552a2d90cde13adaf72b96f8b95eb24ecc349`  
		Last Modified: Wed, 16 Dec 2026 03:11:10 GMT  
		Size: 2.6 MB (2566344 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3c6532e97861ca30e6e7ff6728db7154c66186fa6f3f69f5bc415744899dd7dc`  
		Last Modified: Wed, 16 Dec 2026 03:11:10 GMT  
		Size: 16.2 KB (16215 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:27-jdk-ubuntu-24.04` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:bc32b9487c40d77e96fcf44a36b69af8671725791e636a8090d13baedcd02b34
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **176.1 MB (176053543 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:853fafee6826d419f6135d9cb99a9f04da209c33686db97eb1f875c9c4d90e4f`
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
# Wed, 02 Dec 2026 06:27:46 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jdk=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:27:46 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 02 Dec 2026 06:27:46 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7423bb2d4bde2a21dc619139c59223bf89c42d97e1773008cc4bc93712405d03`  
		Last Modified: Wed, 02 Dec 2026 06:28:28 GMT  
		Size: 141.6 MB (141643758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jdk-ubuntu-24.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:3915e007fdd1771290208d12fc13419491ad637cb329b71a742c38c0b8d13669
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2567779 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:23a66fb410ac1cffa7666e2155a86abfd25e9d7a46194a77ef82df639f1f7b40`

```dockerfile
```

-	Layers:
	-	`sha256:40860003a276bfb87fdfdedca6839db652fd518fcc6ebb639c4c68c90068ce81`  
		Last Modified: Wed, 02 Dec 2026 06:28:25 GMT  
		Size: 2.6 MB (2551743 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ad098c175ce947843be9fa7372ca796f672343370573b1dd4beba22ea6bfde01`  
		Last Modified: Wed, 02 Dec 2026 06:28:25 GMT  
		Size: 16.0 KB (16036 bytes)  
		MIME: application/vnd.in-toto+json
