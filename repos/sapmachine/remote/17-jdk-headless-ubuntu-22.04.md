## `sapmachine:17-jdk-headless-ubuntu-22.04`

```console
$ docker pull sapmachine@sha256:68c0aa252910791634479c1e15057e8d76f901f9844031d491af61965e63f5c2
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `sapmachine:17-jdk-headless-ubuntu-22.04` - linux; amd64

```console
$ docker pull sapmachine@sha256:895425f9791dcdbe8b1930f937e122210cb8927054cbc67651c28248e930cbec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **232.7 MB (232705367 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b4817c17a64c654cf0b0a76346ae9daa0e2a2d85c895d367c4d16143ef0676d3`
-	Default Command: `["jshell"]`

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
# Wed, 16 Dec 2026 03:02:56 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-17-jdk-headless=17.0.21.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:02:56 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-17
# Wed, 16 Dec 2026 03:02:56 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06154f128bab07d5111889a359dd3f117b78e826094dd9036062ecaecf43c920`  
		Last Modified: Wed, 16 Dec 2026 03:03:49 GMT  
		Size: 202.8 MB (202828159 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:17-jdk-headless-ubuntu-22.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:a63df8f4bc7d20b99647e3d632e98455c9fdf9f3b50e9b58f9f95d9480b55387
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2403785 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:666952f1f7aa46515346bb2829e4915d34ff90d68525547c9aebef65d707a6d9`

```dockerfile
```

-	Layers:
	-	`sha256:20aa1b3c6a621d9cbd7179cfdeca96d29dcc27cdb0b9505bbfc663f5e6ce9ad8`  
		Last Modified: Wed, 16 Dec 2026 03:03:45 GMT  
		Size: 2.4 MB (2394181 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cac79501f67ba638fcce9b8ffd0d8e5af23d7d125d6e0ebe2ac2eb26e0efeb2e`  
		Last Modified: Wed, 16 Dec 2026 03:03:44 GMT  
		Size: 9.6 KB (9604 bytes)  
		MIME: application/vnd.in-toto+json
