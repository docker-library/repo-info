## `sapmachine:17-jdk-ubuntu-noble`

```console
$ docker pull sapmachine@sha256:52ee01a1c762363a8be22c3df858ff8d8ef6c5e3a51de2ff834b254114beb7e7
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `sapmachine:17-jdk-ubuntu-noble` - linux; amd64

```console
$ docker pull sapmachine@sha256:d1204dbd180cc111b9ff9b7dd2c4fc1fe13ebe619c0f46f8ce1a04c59a7dbd9d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **237.5 MB (237457328 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:baba2a152079171954c9edb19c060d7e90b4f0714b593d602f2d00187d4ae8c4`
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
# Wed, 02 Dec 2026 05:23:58 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-17-jdk=17.0.21.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:23:58 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-17
# Wed, 02 Dec 2026 05:23:58 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ebd81b433917563190d42408d5416aef282ec4b89b111e78c35fc7b241af3cd`  
		Last Modified: Wed, 02 Dec 2026 05:24:20 GMT  
		Size: 207.7 MB (207663507 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:17-jdk-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:9e49aaca69a27cf858c1860e1f08df09642eb194d81dd799a2ad1dfb4abfebe3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2620930 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4b84238f003470b37e1b2895b3cb14a1ea85f1b3fcff2cb8c52a5582852477ea`

```dockerfile
```

-	Layers:
	-	`sha256:0d18bae32b7bd2451ad59dcc681a5ebacf8cc2ee299cb0a2236b40b0cc30c81d`  
		Last Modified: Wed, 02 Dec 2026 05:24:16 GMT  
		Size: 2.6 MB (2607586 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6066ecba60c09ae6003d4456392e1d62aa8a9634e2626039f5edc313bb784bd2`  
		Last Modified: Wed, 02 Dec 2026 05:24:16 GMT  
		Size: 13.3 KB (13344 bytes)  
		MIME: application/vnd.in-toto+json
