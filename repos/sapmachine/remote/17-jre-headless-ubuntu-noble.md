## `sapmachine:17-jre-headless-ubuntu-noble`

```console
$ docker pull sapmachine@sha256:46cac76681e99d8252a0c883c63f58caa10f382bd78410169a96d1a4f7798f33
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `sapmachine:17-jre-headless-ubuntu-noble` - linux; amd64

```console
$ docker pull sapmachine@sha256:3ed9b8587f599be9fc4ceaa1da0d4cc3b734d7e428e28a8867522aa64b06b53a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **88.6 MB (88602818 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:96f91a7e098a4cfab6ac29c593cb517fb9627d88f45ffd823e3c4a1290be5352`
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
# Wed, 02 Dec 2026 05:23:48 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-17-jre-headless=17.0.21.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:23:48 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-17
# Wed, 02 Dec 2026 05:23:48 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c57aa4b2b48059453cefdd0839c2b78096cf0706f6526a8cb9904fddb08e9637`  
		Last Modified: Wed, 02 Dec 2026 05:24:01 GMT  
		Size: 58.8 MB (58808997 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:17-jre-headless-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:ae5107d57dd0a9103a7838ec5a3162907418b9c833a7d5a9246fffa2b09d0b41
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2285934 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b3cbbc1863333ab9c473bfae767d0f444475e5b900bf98c1cced6df371690692`

```dockerfile
```

-	Layers:
	-	`sha256:6b8b209f5118989f14db0c22307ec3f7149172c4e49ef5dfab7b470a51e2188c`  
		Last Modified: Wed, 02 Dec 2026 05:24:00 GMT  
		Size: 2.3 MB (2274984 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a94f92aa7d981c74f6be2cec1648d60bfc2e49234b42f6d226c2292607be4779`  
		Last Modified: Wed, 02 Dec 2026 05:24:00 GMT  
		Size: 10.9 KB (10950 bytes)  
		MIME: application/vnd.in-toto+json
