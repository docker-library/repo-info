## `sapmachine:17-jre-headless-ubuntu-24.04`

```console
$ docker pull sapmachine@sha256:ce83b06b5d545fa65583307d8973f57404487b45cce901daffa98cc654922ea4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `sapmachine:17-jre-headless-ubuntu-24.04` - linux; amd64

```console
$ docker pull sapmachine@sha256:7cf6e94d6d14e28a00e78c58341be086f2684eb2edb8a3b5c406fe8fb2d83717
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **86.2 MB (86196634 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c4322213204ca2c0aba35108446469369068b195ad7f5a1fc04872411d83926b`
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
# Wed, 16 Dec 2026 03:01:52 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-17-jre-headless=17.0.21.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:01:52 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-17
# Wed, 16 Dec 2026 03:01:52 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1595104b918f7de57856c8ae20c29ed6c29340ce6ea2690ee9d870f5a16073d9`  
		Last Modified: Wed, 16 Dec 2026 03:02:31 GMT  
		Size: 56.4 MB (56400809 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:17-jre-headless-ubuntu-24.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:bc822219cc905b90299fbb0936b0e9e1b92cb383d33ec986527030a88f1c3db4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2298310 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9d5be1ba6f642af3bf28f0257d7575371069f1f96d2a99ac60ff415ae28dd43`

```dockerfile
```

-	Layers:
	-	`sha256:aec2ec91af283f03a8fa9ea1965a5c1a0d3577e204bd2031a79bcf1bc9464ac6`  
		Last Modified: Wed, 16 Dec 2026 03:02:30 GMT  
		Size: 2.3 MB (2287359 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e4028c965c4489b4a5cb8518c99aacae2311c3f90e02ed72d84df46e6a6d8f3f`  
		Last Modified: Wed, 16 Dec 2026 03:02:29 GMT  
		Size: 11.0 KB (10951 bytes)  
		MIME: application/vnd.in-toto+json
