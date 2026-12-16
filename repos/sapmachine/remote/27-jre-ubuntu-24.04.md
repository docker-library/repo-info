## `sapmachine:27-jre-ubuntu-24.04`

```console
$ docker pull sapmachine@sha256:b3d2c05ead4df8f986681c140ee00e3abbb7a07132e34d9cc42b31cdeb56db76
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
$ docker pull sapmachine@sha256:856b7772fdd152572c48a53b0c242a7e8514959581c9ed2106412fead2587fb7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **90.7 MB (90707708 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b40ecb8094817012978f1f886fdb8924bf7bae97396420ce07d637e0b1a8762b`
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
# Wed, 16 Dec 2026 02:57:48 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jre=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:57:48 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 16 Dec 2026 02:57:48 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55605cb99a7e01c10bce92db3a4c012b4aa0f95a1738b49ae86e01d70b4f7ba1`  
		Last Modified: Wed, 16 Dec 2026 02:58:37 GMT  
		Size: 60.9 MB (60911883 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jre-ubuntu-24.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:2921421fe834fd4c42a9ffc75526a8bef8cd4cc765a9a3d1c8a6c1d4e6695201
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2551890 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:32b204de42a43e77563bbf0c2b4ef62bd1fa53065942e1e591782d30d5302f62`

```dockerfile
```

-	Layers:
	-	`sha256:db9134a5c9b4126ca07a8991a7bc8a4603ded8a90d04bdd7423cc5366ca5a965`  
		Last Modified: Wed, 16 Dec 2026 02:58:36 GMT  
		Size: 2.5 MB (2539831 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:45c24e20125331308f6396bd6e1adf6fa2d6f8e10487208fd4188cc7ce46d2b0`  
		Last Modified: Wed, 16 Dec 2026 02:58:36 GMT  
		Size: 12.1 KB (12059 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:27-jre-ubuntu-24.04` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:e5baf6923dbe4275a93221bd29a029d006683daeae363ec08a40a848c93a9f76
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **88.9 MB (88920440 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ab78ca31750f0bfb3fb60978dbf14596d612f91a7dde082ea1f18f71cc1af63`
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
# Wed, 16 Dec 2026 03:10:06 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jre=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:10:06 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 16 Dec 2026 03:10:06 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1abeb80a40c49b2ca9e7a6cbcf423a80948dc76e0db701d6aea8f827a533875a`  
		Last Modified: Wed, 16 Dec 2026 03:11:02 GMT  
		Size: 60.0 MB (59952724 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jre-ubuntu-24.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:8b20bf6ed818010c4b0b0c691d51b46aeec17d6da2b0204d2bb22a3b7bafd675
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2552651 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c40f50a6e04b36cf0f242572ca196b5cb341939ebcea354862f19a524309a07f`

```dockerfile
```

-	Layers:
	-	`sha256:cb691346710cb91b81a6fde44ce8dcfd32651f91696c2450c7463d1e0934c86e`  
		Last Modified: Wed, 16 Dec 2026 03:11:01 GMT  
		Size: 2.5 MB (2540392 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:aeedf5cbeb2939f679b3e76fab72d8cc93e97b0899328a7c0143cd56f2de40b6`  
		Last Modified: Wed, 16 Dec 2026 03:11:01 GMT  
		Size: 12.3 KB (12259 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:27-jre-ubuntu-24.04` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:3070c8cdbfc8721343a93d9cc14147b8300212e492c4d768e553037e8704352f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **94.7 MB (94650743 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8166a3d1acee71db8f84c48c6c7327e3d813f8137d6abcf0dde44a4cfd48925`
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
# Wed, 16 Dec 2026 06:36:01 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jre=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:36:01 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 16 Dec 2026 06:36:01 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:f70b2dfb8fb4efabcf564cd21a1fcac1661ab65f2513ab91ecbf9c7b59327c97`  
		Last Modified: Mon, 14 Dec 2026 22:16:17 GMT  
		Size: 34.4 MB (34410773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:515991d6b0171984eb3c5c2cb7939b2e41b268f081dabaf1335cd6b68ea94748`  
		Last Modified: Wed, 16 Dec 2026 06:37:19 GMT  
		Size: 60.2 MB (60239970 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jre-ubuntu-24.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:9a1c26a39334216e31ef44933ddc23f5683a584e721aeeb1ef87b36493b7a61e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2550460 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d3cb1bd82a2bac67728b3548da31fe605654ac15edf716c1081d6054bfcb5c32`

```dockerfile
```

-	Layers:
	-	`sha256:1df02902601e88b607c24c385ec3539d994ee494292c5fa8e3c3c03fd947a2ae`  
		Last Modified: Wed, 16 Dec 2026 06:37:18 GMT  
		Size: 2.5 MB (2538309 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3dd941cf8f92f910f6282b5a54dd63f6ae68a92a1dc8a5b20d5da75e56da2f41`  
		Last Modified: Wed, 16 Dec 2026 06:37:18 GMT  
		Size: 12.2 KB (12151 bytes)  
		MIME: application/vnd.in-toto+json
