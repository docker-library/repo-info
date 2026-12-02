## `sapmachine:27-jdk-ubuntu-24.04`

```console
$ docker pull sapmachine@sha256:6ef42819625571c59016fa53d5f9063ade5733e8821c9a3587f764b290f67e4d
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
$ docker pull sapmachine@sha256:87a276b1feb7ede200a1967d174c84f87d1bea7bfa9f17e97b0a2c738cb62601
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **170.0 MB (170007837 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e21203f3f389cff4b03b1be0f23aea8a6cf4ee21eb8e90557e0246a5583add6f`
-	Default Command: `["jshell"]`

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
# Wed, 02 Dec 2026 05:22:59 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jdk=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:59 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 02 Dec 2026 05:22:59 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d08dc21a1fd3b34837ee88d2158aba0005df8111a7f5897843c9101f599fd13`  
		Last Modified: Wed, 02 Dec 2026 05:23:18 GMT  
		Size: 141.0 MB (141043458 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jdk-ubuntu-24.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:3a53ac0c0594451a9c94ace608c2a7044ebb4a89aea7855fcc74c84c71e8c5c0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2569700 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a1c2426342a43df680eb948cd45bb50a0984af75f918b4f75da9d2ea73166096`

```dockerfile
```

-	Layers:
	-	`sha256:70f355cb2dbd07fb1b67e74b524146c568dbd66b31c3b0889429b01eb0ff3af6`  
		Last Modified: Wed, 02 Dec 2026 05:23:15 GMT  
		Size: 2.6 MB (2553484 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:30b30e005ddfda40c1486b54495a64d8d39602948c2e40d116f53a458191085d`  
		Last Modified: Wed, 02 Dec 2026 05:23:15 GMT  
		Size: 16.2 KB (16216 bytes)  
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
