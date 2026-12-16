## `sapmachine:17-jdk-headless-ubuntu-24.04`

```console
$ docker pull sapmachine@sha256:b74b2b0fe5e131ca6ddd5e70597e29829f479952efa550033132acc4e3347be3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `sapmachine:17-jdk-headless-ubuntu-24.04` - linux; amd64

```console
$ docker pull sapmachine@sha256:01d389f9831c4d53e7131652a24c3c593fbd7db854ae1f4c6a52958f6ffd01ae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **233.1 MB (233056140 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:000a6ec827246ca971eb55987d9c4cb46fb7eeb2da59e5c1770d3053006883f3`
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
# Wed, 16 Dec 2026 03:02:17 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-17-jdk-headless=17.0.21.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:02:17 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-17
# Wed, 16 Dec 2026 03:02:17 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88bb0f8a030bcbfaccfc1a4cc6d250611f4e9613a80b5d1e2bae129928208820`  
		Last Modified: Wed, 16 Dec 2026 03:03:10 GMT  
		Size: 203.3 MB (203260315 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:17-jdk-headless-ubuntu-24.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:daaa292a08417c49d2a1e2328d44cf42f415215495eb5f5809e46c0857df26a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2381223 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fd0561c4bb32d994467e082b53b8135adf6c0084e8bd12a9d8ec6bee3697474b`

```dockerfile
```

-	Layers:
	-	`sha256:f88dd95ba6030525e9cfa06a76cbbfe5f607df4199fb402ac0f6f687d5b19de5`  
		Last Modified: Wed, 16 Dec 2026 03:03:06 GMT  
		Size: 2.4 MB (2370267 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c70c787f08037b12b4247c2848da5933dd647111d82a79be1f3c419895e213e3`  
		Last Modified: Wed, 16 Dec 2026 03:03:06 GMT  
		Size: 11.0 KB (10956 bytes)  
		MIME: application/vnd.in-toto+json
