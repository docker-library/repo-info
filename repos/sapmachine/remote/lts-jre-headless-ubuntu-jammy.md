## `sapmachine:lts-jre-headless-ubuntu-jammy`

```console
$ docker pull sapmachine@sha256:66015e8e440f7771a35bab608de4264dbe72cff4579f785d149b0182ba0f7f7a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:lts-jre-headless-ubuntu-jammy` - linux; amd64

```console
$ docker pull sapmachine@sha256:f756a2d7242b7f5e8d3ad26ca0ce1a7ada63c7cf22e1413256f936ab2a2f7d16
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **88.9 MB (88893805 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:83b2921888509a4abe6e4aaf1a0ac58e28654e848d04fbcf371dcfcb0d7988dc`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:59:51 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jre-headless=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:59:51 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 16 Dec 2026 02:59:51 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94d5a5be0e9b8499a87dfb3408c72f99c9e50cff80f162279ea4e45a4226031f`  
		Last Modified: Wed, 16 Dec 2026 03:00:30 GMT  
		Size: 59.0 MB (59016597 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jre-headless-ubuntu-jammy` - unknown; unknown

```console
$ docker pull sapmachine@sha256:12a4501f3961bdef9f4eb42a27127e46946d54960e395c872e180d9c886192c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2327835 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ea1d4b9e055a88026f43856870b32d527ad293377f6f955a5073f5dd465fac20`

```dockerfile
```

-	Layers:
	-	`sha256:619eb6403afeb844a30bdd2fb77b7fc6805b151aa430e76e67478fa4be1f98e6`  
		Last Modified: Wed, 16 Dec 2026 03:00:28 GMT  
		Size: 2.3 MB (2317503 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:51f37be99105567e4a95ef9182defada0e824e6e6fc6ac591aecd57500694c10`  
		Last Modified: Wed, 16 Dec 2026 03:00:28 GMT  
		Size: 10.3 KB (10332 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:lts-jre-headless-ubuntu-jammy` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:8c37bb9b585b21b6c36e34db3364c8d7160500f192bce479e33a53237b12cf02
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **85.7 MB (85742022 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b1b084c6b392de27518e84bb522379007277c326b84ef1ba1a2026c8f63596d9`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:12:49 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jre-headless=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:12:49 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 16 Dec 2026 03:12:49 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f88c02822500ea203b2c3f0058c8de669d663f37fa2afc0f6e92b0ada0eac4bb`  
		Last Modified: Wed, 16 Dec 2026 03:13:31 GMT  
		Size: 57.9 MB (57931655 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jre-headless-ubuntu-jammy` - unknown; unknown

```console
$ docker pull sapmachine@sha256:3e80ed79eb187e40e9746384ac546a54eb935ff77748e2b423c7d56fb8dbc273
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2327654 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:33102dfafe7d7d8321b9a8e072afd2c559c18edcf2ee6ab19fe66db093410c17`

```dockerfile
```

-	Layers:
	-	`sha256:a500abfc3c67b6fe5c058a494f993367733c03a07dc527c457ef98dd60218509`  
		Last Modified: Wed, 16 Dec 2026 03:13:30 GMT  
		Size: 2.3 MB (2317196 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a042ded67d6c907de157af26802f16aeded4dee762adda9b898d13086536f9d8`  
		Last Modified: Wed, 16 Dec 2026 03:13:30 GMT  
		Size: 10.5 KB (10458 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:lts-jre-headless-ubuntu-jammy` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:33693a1cb6366a1fe5c8bcd26992c600d7b3d7a71a763c5489d9c404f4c14064
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **92.0 MB (91953215 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3c22c5d6dd2014bfbbd62074b2c38148304e923d4ac1f16f8627698d4c463fc4`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:39 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:39 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:39 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:43 GMT
ADD file:87562c41e387d4c355f17dfe8b0ac1ddb9b377157df8e07aec931860a6295db8 in / 
# Mon, 14 Dec 2026 20:15:43 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 06:46:54 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jre-headless=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:46:54 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 16 Dec 2026 06:46:54 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:d77e526f27167d6b060b29323c6428cc8d64c206d5b9b1c9b84be8492cc8c3f8`  
		Last Modified: Mon, 14 Dec 2026 21:35:52 GMT  
		Size: 34.8 MB (34830993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19075f749d9cd8c7fccbbdc80b3ed544d699eb1c7191e7aa7485ed4201ee0d8e`  
		Last Modified: Wed, 16 Dec 2026 06:48:18 GMT  
		Size: 57.1 MB (57122222 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jre-headless-ubuntu-jammy` - unknown; unknown

```console
$ docker pull sapmachine@sha256:505e12cc0d215acadcf10e2b2ac6a560f35f2e73731716aaad150694825c58ac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2326301 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:49d28bbdb04f0b5f3a280a296821daa1715f2367fbc4c6a1cdb537a8bd9d02b1`

```dockerfile
```

-	Layers:
	-	`sha256:83334e1918a0a18db8dcb924c2103507ed0eda6d954ff7166fab432cf01e7640`  
		Last Modified: Wed, 16 Dec 2026 06:48:16 GMT  
		Size: 2.3 MB (2315913 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:914ee47cbfd0c26405561b0dad46f6c0290df5c98a568b0dc6a16b8359970050`  
		Last Modified: Wed, 16 Dec 2026 06:48:16 GMT  
		Size: 10.4 KB (10388 bytes)  
		MIME: application/vnd.in-toto+json
