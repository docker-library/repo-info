## `sapmachine:27-jre-ubuntu-24.04`

```console
$ docker pull sapmachine@sha256:a835f21e765e9b911b66a2ac187b716563e3f4fc55d64bc768daaa78a6e15687
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:27-jre-ubuntu-24.04` - linux; amd64

```console
$ docker pull sapmachine@sha256:7003a5a30fd6b470ef8601ab08a1e6efc1648697eaeb2d0472c8145fd1d0afb4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **93.1 MB (93110993 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f4cdd51a8b40c48060861e6d7a0a34ef5b92acc260df0cda9c89ac99656c391f`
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
# Wed, 02 Dec 2026 05:22:34 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jre=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:34 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 02 Dec 2026 05:22:34 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4736051b295484a5331694498d0cfc08b64b2c8335107b2c67da0c1b002657d`  
		Last Modified: Wed, 02 Dec 2026 05:22:49 GMT  
		Size: 63.3 MB (63317172 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jre-ubuntu-24.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:1b1699fbadb2fed4ed8461b23e554c99d44c1c3e81e65f62bfc9d04569419984
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2539030 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8143584382da03d493477596e3d22215ff0d914fa99de84b94743db6c85f24fa`

```dockerfile
```

-	Layers:
	-	`sha256:fd4e96e98057a1138321ee78f7fa1c6458253434403912ce90929014c5961a2e`  
		Last Modified: Wed, 02 Dec 2026 05:22:47 GMT  
		Size: 2.5 MB (2526971 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:06f6d1b6831e5e1a3a4269e4951c9be944ed712f216118891b09d3f23b06bbfd`  
		Last Modified: Wed, 02 Dec 2026 05:22:47 GMT  
		Size: 12.1 KB (12059 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:27-jre-ubuntu-24.04` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:37235b3b868e6af998b365c0ffb9b1b5a6da3d27716eb3904a3da05745e139f4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **91.2 MB (91175616 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5200132e59af9255cdab544a896443f84b077350af3d29858a397df56ac5e1ad`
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
# Wed, 02 Dec 2026 05:22:33 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jre=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:33 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 02 Dec 2026 05:22:33 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90d8f915a9cfaf9ffd9ed3a56418207ae5187b0df5491d549d7e6b7861dce624`  
		Last Modified: Wed, 02 Dec 2026 05:22:47 GMT  
		Size: 62.2 MB (62211237 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jre-ubuntu-24.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:bbc46c25ef0b8d077500ff15ec30bc336fea0206bdd00ddeb858e99be866d9c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2539791 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe4b49e00c2cf5aeb83a8f15c11abd4168d8a87fd6f5393a87bda5b2f431eb64`

```dockerfile
```

-	Layers:
	-	`sha256:84cf07b8f46b463f7a8f996c2c91373dd73b9843b8699cd4ffe0fc58895659ea`  
		Last Modified: Wed, 02 Dec 2026 05:22:46 GMT  
		Size: 2.5 MB (2527532 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5191d07d936cb2a92554736dd2f62deca1f77558a686ad303ad719c67d14a493`  
		Last Modified: Wed, 02 Dec 2026 05:22:46 GMT  
		Size: 12.3 KB (12259 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:27-jre-ubuntu-24.04` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:080af882e2fe60ed92390f9e0e28e23e76dad610d960901d54d4ea0181029c32
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **97.3 MB (97341823 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dbda91e612be955f2a39e419d1c7d62b8df6c0f92c7b9412a59dc8d4a505f319`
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
# Wed, 02 Dec 2026 06:26:07 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jre=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:26:07 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 02 Dec 2026 06:26:07 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:994df2e5399bf3d16040c2ec84303fb0aa3a2a907c15336fc6848a8463b2055a`  
		Last Modified: Wed, 02 Dec 2026 06:26:35 GMT  
		Size: 62.9 MB (62932038 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jre-ubuntu-24.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:dd7cf6d79b7f59c9d7dfc774fd877ee2a3afa3f436ff67632273b84d708a0fbd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2538013 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2aaafd03c1229291eea110295d7b2581ef7b7a8142b762942e457720d666f40d`

```dockerfile
```

-	Layers:
	-	`sha256:bd7f0112aa7500e684545e8ddd3842a5692e676423095ad1fb3823449311157d`  
		Last Modified: Wed, 02 Dec 2026 06:26:34 GMT  
		Size: 2.5 MB (2525863 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:50a98e8a4b6f29b00ddc434abf041c143ac60f71dd04bef90f0dea775795e406`  
		Last Modified: Wed, 02 Dec 2026 06:26:33 GMT  
		Size: 12.2 KB (12150 bytes)  
		MIME: application/vnd.in-toto+json
