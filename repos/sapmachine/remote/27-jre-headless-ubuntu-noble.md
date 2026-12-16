## `sapmachine:27-jre-headless-ubuntu-noble`

```console
$ docker pull sapmachine@sha256:0ba3696e64cb5016535ee56385b3ae4a44eeaebaa08042b23a8f070e23541881
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:27-jre-headless-ubuntu-noble` - linux; amd64

```console
$ docker pull sapmachine@sha256:626ba0f5c36ea437ffb5fbeca51478a33f49f8f84409a3f4afb3dfcd3821ede7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **89.2 MB (89205720 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5d0c9d38081c5de4dbdffdf28e7585bdd65f7883402512ce5ca786c7337ad1e5`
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
# Wed, 16 Dec 2026 02:56:49 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jre-headless=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:56:49 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 16 Dec 2026 02:56:49 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b96c4bc60f341c34920bb4b79cd36a05076ad3465c779112393feee9d43b011c`  
		Last Modified: Wed, 16 Dec 2026 02:57:27 GMT  
		Size: 59.4 MB (59409895 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jre-headless-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:52f8531dafe487de2c2507538c8c294a679cfe232d7ed39d678c38f49168f985
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2304641 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:02b38ad978466a2c740136b08c30816d3acab070d55bee84bff8f78ed0e72249`

```dockerfile
```

-	Layers:
	-	`sha256:4639656b16f630d3407795023c71038cca2919c25ac0988933fef695cce9b06a`  
		Last Modified: Wed, 16 Dec 2026 02:57:26 GMT  
		Size: 2.3 MB (2292328 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a5298577b876a90e4c5e5eea64d458b85a71dead390c9c66bb249bf40f53cccd`  
		Last Modified: Wed, 16 Dec 2026 02:57:25 GMT  
		Size: 12.3 KB (12313 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:27-jre-headless-ubuntu-noble` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:33c1b546218f9d2b6b2a882162490b9cf59660b779f52584d58c9646e51dbc3f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **87.4 MB (87417479 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86da1db515c207051718eb9acc86c1616e5ffa13df7dea800fbe15c8551a7ff5`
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
# Wed, 16 Dec 2026 03:10:04 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jre-headless=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:10:04 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 16 Dec 2026 03:10:04 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2460cc4e17e7a46c63af5cfcf7639ff1cdbf1055b328a48fc39a7149ec013de`  
		Last Modified: Wed, 16 Dec 2026 03:11:02 GMT  
		Size: 58.4 MB (58449763 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jre-headless-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:9f6e1fdebda4e68700d106b9b0d46168521858d17945c970573d78b1833e452b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2305394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad37dfb98374e9c1de0a409fd0d3ea0742dc44a38cd3a0b7a2d98f1e22253fc8`

```dockerfile
```

-	Layers:
	-	`sha256:0a77f358d7c285abda007a70abfb67de25f5fd1de60734cdc8fe90df9eec75b7`  
		Last Modified: Wed, 16 Dec 2026 03:11:00 GMT  
		Size: 2.3 MB (2292880 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:75d83f7b29f751b191bf819b7e40b0bbf2c0862b02c578cc8808a3411b9cc3a7`  
		Last Modified: Wed, 16 Dec 2026 03:11:00 GMT  
		Size: 12.5 KB (12514 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:27-jre-headless-ubuntu-noble` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:99bd35341f1016e9ff31a0ae64ed0b7ed89e0c21ffe635f7017561fd9344ccae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **92.9 MB (92926949 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3dbf7de45e551828e47c44943a545d20e446a6dce4df922602d8c7234a4ad48f`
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
# Wed, 16 Dec 2026 06:34:19 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jre-headless=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:34:19 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 16 Dec 2026 06:34:19 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:f70b2dfb8fb4efabcf564cd21a1fcac1661ab65f2513ab91ecbf9c7b59327c97`  
		Last Modified: Mon, 14 Dec 2026 22:16:17 GMT  
		Size: 34.4 MB (34410773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:81deeb3651694356a6df7833ab3fbfa1e97444f4d934baa637a5f4b126fd78d9`  
		Last Modified: Wed, 16 Dec 2026 06:35:13 GMT  
		Size: 58.5 MB (58516176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jre-headless-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:0ac6f70c3e7e21f53f1e57b529939f402dd5dd36cd245bbde4866da5416b0692
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2303131 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2431db36442df5ed7e200b8b242d39ea5448172bcca4c3b9cdbe65ee403e6714`

```dockerfile
```

-	Layers:
	-	`sha256:67c9bbc502012771271ecb44d8cdbcc330f98f757eba188f3e999afcfced5595`  
		Last Modified: Wed, 16 Dec 2026 06:35:11 GMT  
		Size: 2.3 MB (2290725 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d3c5a26b0e3d9333aae3064ab34b75b28ce218b8dfaa5a544ba9500260b1d719`  
		Last Modified: Wed, 16 Dec 2026 06:35:11 GMT  
		Size: 12.4 KB (12406 bytes)  
		MIME: application/vnd.in-toto+json
