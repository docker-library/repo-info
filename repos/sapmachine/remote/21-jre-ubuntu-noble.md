## `sapmachine:21-jre-ubuntu-noble`

```console
$ docker pull sapmachine@sha256:239db327c14646c729d9ea85feca5a53b706c8b93149e50bf97846161eee7d5a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:21-jre-ubuntu-noble` - linux; amd64

```console
$ docker pull sapmachine@sha256:ad3fbfa438d86bc07d1c24a37a37b341eddd94354310c3d23240e48c0f44d874
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **93.8 MB (93789663 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:131db82edf754d73cbdafd1faef5482cc60d923d6e98082f061d5b52daa62c91`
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
# Wed, 16 Dec 2026 03:00:48 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jre=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:00:48 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 16 Dec 2026 03:00:48 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f92440ad61f31c88dabc2c3806be6c753761fd7258934f84689924b7f06d9ca1`  
		Last Modified: Wed, 16 Dec 2026 03:01:31 GMT  
		Size: 64.0 MB (63993838 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jre-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:f59ba5e35fc38cebe867211a180267f084886d4ebe2dbd215c4539ba06b025b0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2546774 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9342c388df4af3e2417d3f29d303d1d2592abc91227fab0e2af533b83a7bba2c`

```dockerfile
```

-	Layers:
	-	`sha256:7aa5882e514d73cab94436866e901139ebeba27b0e3996888459cc7649196c18`  
		Last Modified: Wed, 16 Dec 2026 03:01:29 GMT  
		Size: 2.5 MB (2535972 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d6640961c678e5e5140e53df23fac75035d78e2bdf6bb35da96a0c3c22e41c66`  
		Last Modified: Wed, 16 Dec 2026 03:01:26 GMT  
		Size: 10.8 KB (10802 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:21-jre-ubuntu-noble` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:1cd866275bca8ab257e8d7a7db668937686d1e6d3fcb6795d66e1cf792f2d4e8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **92.2 MB (92158167 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd112dfce79a3ed0ff6466819e191d6dbf6839a5985b44b604834ee67e602bbd`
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
# Wed, 16 Dec 2026 03:14:00 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jre=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:14:00 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 16 Dec 2026 03:14:00 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8763d4f0b5ccebda1a6e6b1c9389366b90dceb4a13766c45e8af9fd0e23d3e82`  
		Last Modified: Wed, 16 Dec 2026 03:14:43 GMT  
		Size: 63.2 MB (63190451 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jre-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:64cf47eef5644f600338375edf461695489d0822271ceeee407ec5d1a7e3b20e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2547440 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:183f96c85270727e4248203ed241abcac891450186830612fc177722961a36dc`

```dockerfile
```

-	Layers:
	-	`sha256:4d95d640c44d02127ff98844c15d3ed183783a5b8087bfe127c5103ffff514a2`  
		Last Modified: Wed, 16 Dec 2026 03:14:42 GMT  
		Size: 2.5 MB (2536488 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:61475fb1308f35b6d41513c4d8e93f028c7001e2934a410c446cb498ecf43c35`  
		Last Modified: Wed, 16 Dec 2026 03:14:41 GMT  
		Size: 11.0 KB (10952 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:21-jre-ubuntu-noble` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:72fc604a7b2ee851fa85206623a29f08d63273b8801be9f11125aba55c2fd813
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **98.2 MB (98191112 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9bea3b439a5f9acaf7f6cbaa85e170e40702886febf0d43a7a4dcd977a9fd6f6`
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
# Wed, 16 Dec 2026 06:51:02 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jre=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:51:02 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 16 Dec 2026 06:51:02 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:f70b2dfb8fb4efabcf564cd21a1fcac1661ab65f2513ab91ecbf9c7b59327c97`  
		Last Modified: Mon, 14 Dec 2026 22:16:17 GMT  
		Size: 34.4 MB (34410773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe55d0213797b265496c6d27f0379129d953c6d42eefd46621261cbd711e9cb4`  
		Last Modified: Wed, 16 Dec 2026 06:52:22 GMT  
		Size: 63.8 MB (63780339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jre-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:cb08d4a3e53071b2985d7fc84cbc5750da9810aa9135c8c5bd6e5444787b298a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2545926 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7b1d3a1494caca60aeb9f5c766ae238318c77c0c38e616428803149f284583c8`

```dockerfile
```

-	Layers:
	-	`sha256:1f62a3ae63fd49fc2824ade825813585b33da20e4eab6a4f548e493eae0ab126`  
		Last Modified: Wed, 16 Dec 2026 06:52:20 GMT  
		Size: 2.5 MB (2535056 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a79d33e5420fb74ed71a392624774e5465bf7bdb47e65ca474a6fac7aa09443a`  
		Last Modified: Wed, 16 Dec 2026 06:52:20 GMT  
		Size: 10.9 KB (10870 bytes)  
		MIME: application/vnd.in-toto+json
