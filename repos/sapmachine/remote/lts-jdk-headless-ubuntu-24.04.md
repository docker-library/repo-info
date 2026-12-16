## `sapmachine:lts-jdk-headless-ubuntu-24.04`

```console
$ docker pull sapmachine@sha256:498137d1501db22ca160a1382e673c56a2d9912600ca47ac5ab8d8c9acc8a93e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:lts-jdk-headless-ubuntu-24.04` - linux; amd64

```console
$ docker pull sapmachine@sha256:71ccdfd54cedfe4833cbf54c24a972937e3625d441cf9d1a090d96e63eb595fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **169.5 MB (169480211 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eeb9c0974b67c5503af4e0e3dd13f0bc5c930552a2d9f7d64bb1cc3efff36a26`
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
# Wed, 02 Dec 2026 05:23:12 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jdk-headless=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:23:12 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 02 Dec 2026 05:23:12 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ea022153f9b08a5ca02d7a8a61c39432dff9a9e899c67449e26188e68d1c783`  
		Last Modified: Wed, 02 Dec 2026 05:23:30 GMT  
		Size: 139.7 MB (139686390 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jdk-headless-ubuntu-24.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:44b6295ec19db3dbb1523ce579a807e736600da2ecd491cc82aad9e1dd0f8c23
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2316191 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aa40079b95f9df3593fe96462d4516e661ebdb6ae4aa9a4e7e3ce75dc3b3a0f9`

```dockerfile
```

-	Layers:
	-	`sha256:8151d0e2af3af2f8afac1532e5e7d9af3d59b45c91425b5b437def2489d1e0fa`  
		Last Modified: Wed, 02 Dec 2026 05:23:27 GMT  
		Size: 2.3 MB (2304170 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0524ddb6f5488cf903afb12a197dff98e15990248f8ab89b014d69ae0dfd69f9`  
		Last Modified: Wed, 02 Dec 2026 05:23:27 GMT  
		Size: 12.0 KB (12021 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:lts-jdk-headless-ubuntu-24.04` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:d276b7aa3540d4a55530b65e31f4c4111a9f8cf034209b4a70536ab56935ba39
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **165.2 MB (165222586 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6f62a2038822555dd8d14d375e879be05c69ba74ea59ae1590f9e3cfc97e095f`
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
# Wed, 16 Dec 2026 03:12:38 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jdk-headless=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:12:38 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 16 Dec 2026 03:12:38 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cbb6e7d92e7cde31f1b00dfb36a81a232e054930a5f2949408d0e7dc8d0df4aa`  
		Last Modified: Wed, 16 Dec 2026 03:13:28 GMT  
		Size: 136.3 MB (136254870 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jdk-headless-ubuntu-24.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:0df15d31fa296104e41db7e057203c4ab3daa4b4dfccc0430c7e5b884f811fba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2329325 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:02d85f558424f6022e92e1b0fa8f2490f81e4c230059e96caa77f0a831a4e943`

```dockerfile
```

-	Layers:
	-	`sha256:5d38d4b222ab53380f6e46ddf0a4c2e9d89f27c34348a42c955343cd76533aca`  
		Last Modified: Wed, 16 Dec 2026 03:13:23 GMT  
		Size: 2.3 MB (2317117 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cbf7fd37710d60fad6e540cc7fdf8f1f5dbd0585b6e925e3f8c69e1aaa752386`  
		Last Modified: Wed, 16 Dec 2026 03:13:23 GMT  
		Size: 12.2 KB (12208 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:lts-jdk-headless-ubuntu-24.04` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:352db6da913183c548fe208c7cab3ce2b4bfe28f24ab286d928cc3adb906f9a1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **172.1 MB (172051066 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c1ea7112d768221eaf8839f946a1d37a04d6f21bdbc6670f3afe3d6f35027766`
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
# Wed, 02 Dec 2026 06:31:03 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jdk-headless=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:31:03 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 02 Dec 2026 06:31:03 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39c79580f0b9177359bf8b1bb1c4a1cd8fe168031505b7051982270aade4660f`  
		Last Modified: Wed, 02 Dec 2026 06:31:45 GMT  
		Size: 137.6 MB (137641281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jdk-headless-ubuntu-24.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:2cf63e2e0e534fac544c6e514927a6b8ccc01712ceac333386fe8ceba1380bde
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2315082 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d23df2994eef03436cd6a7892e031090ea1dce01079cd64f0c55e62690fc07db`

```dockerfile
```

-	Layers:
	-	`sha256:00a2e9d1312fae02eb1f54346f38ed02b51a5efdb91018aca3141e2c93475b76`  
		Last Modified: Wed, 02 Dec 2026 06:31:42 GMT  
		Size: 2.3 MB (2302975 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ada18c81f8d956c45d3f696b04f4689e21e3572f5900fc1da19478c0e0c45a98`  
		Last Modified: Wed, 02 Dec 2026 06:31:41 GMT  
		Size: 12.1 KB (12107 bytes)  
		MIME: application/vnd.in-toto+json
