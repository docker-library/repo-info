## `neurodebian:sid-non-free`

```console
$ docker pull neurodebian@sha256:111dd09328a372182f13df17198eaa64a477008691336f8b7abca4f013042f1b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `neurodebian:sid-non-free` - linux; amd64

```console
$ docker pull neurodebian@sha256:b3f0b93f1d9dad93b31b1cee0b8d19688a2490d7e6425af9b7324b3dbd170e3f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **65.0 MB (64971186 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f8b2a4c2e360dcaa021f74d174327dccf9067d096167667b395332b7ab38546c`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'sid' '@1797552000'
# Sat, 19 Dec 2026 02:44:29 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:30 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:44:30 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian sid main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel sid main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:44:33 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:33 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list $srcs # buildkit
```

-	Layers:
	-	`sha256:f92402774096c516e6291befa71cb5744b7e17fa197a6d4b38553ed2cef8a8ce`  
		Last Modified: Sat, 19 Dec 2026 01:16:47 GMT  
		Size: 53.0 MB (53040212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:405ceaeb6256bea00e8b28c76bb5444ee0e7e696f50c7922ad1a59e3a58b0416`  
		Last Modified: Sat, 19 Dec 2026 02:44:41 GMT  
		Size: 11.8 MB (11835369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7590c9bde4be40dc7b3d42497a5f7d0412ea9afa0683495d1d39f5e679cf98ec`  
		Last Modified: Sat, 19 Dec 2026 02:44:40 GMT  
		Size: 2.6 KB (2635 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6350d16efc1203c5dd38e7d097fd9938efd36d8d94aa525d3daaa423f6707ca1`  
		Last Modified: Sat, 19 Dec 2026 02:44:40 GMT  
		Size: 268.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4460bed2f22c8ac5ab45260b398f67cfaa866318d576437e0e7f4c3e53956c43`  
		Last Modified: Sat, 19 Dec 2026 02:44:40 GMT  
		Size: 92.3 KB (92283 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62475e084f0a53c9c94abb6cbcd0098166926ee43f48497c920e8dbda2c89b37`  
		Last Modified: Sat, 19 Dec 2026 02:44:41 GMT  
		Size: 419.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:sid-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:c399bc5f13c727a89595a22211a90fbd6812bbafdd8f328bd964306a0e997bc7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3774674 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:feb7a13ae3f570086c8119f5baf2ef2d454577d5588f78845422c6bdb47481e6`

```dockerfile
```

-	Layers:
	-	`sha256:4ed3d6f01194d6bc1c4d58123dce292a2d31c7efc0c7ed9e9428384e1bf7f432`  
		Last Modified: Sat, 19 Dec 2026 02:44:40 GMT  
		Size: 3.8 MB (3758743 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7e112ade560121eb3ca3e4f55c8b935c67afc1b262cf697ca41c1399bc4f6949`  
		Last Modified: Sat, 19 Dec 2026 02:44:40 GMT  
		Size: 15.9 KB (15931 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:sid-non-free` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:bb7b6d96e8078924a52bd80169e1b9ed8ce104235d4322c6eeff39b225a02da0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **63.4 MB (63428106 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:94ca9dd662aa90c5772b6d6a0434c23937a7fce873d070df5267749f77d2a393`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'sid' '@1797552000'
# Sat, 19 Dec 2026 02:48:46 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:48:46 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:48:46 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian sid main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel sid main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:48:50 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:48:50 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list $srcs # buildkit
```

-	Layers:
	-	`sha256:a3f14cae041a5431fdab9920ac629f4e934b4af858599ca82666321fad7a8366`  
		Last Modified: Sat, 19 Dec 2026 01:16:28 GMT  
		Size: 52.1 MB (52108295 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38c14f012b481ba2286eddd29209f90b51dc21736b1398a18779b1dc881346d6`  
		Last Modified: Sat, 19 Dec 2026 02:48:58 GMT  
		Size: 11.2 MB (11223848 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8af1fd594ae3c8cf428147c3972bc60bb845d3b43772f9522374f7b498901f3`  
		Last Modified: Sat, 19 Dec 2026 02:48:58 GMT  
		Size: 2.6 KB (2632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:637e40b1ea7a2ca0695680030182fda5af49d7b1adfa352ed3e28d594721a4fe`  
		Last Modified: Sat, 19 Dec 2026 02:48:58 GMT  
		Size: 269.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d42c96606743205b464cd346500c197f90091ff6017c1ef57ae53ace2364955`  
		Last Modified: Sat, 19 Dec 2026 02:48:58 GMT  
		Size: 92.6 KB (92643 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66342dc04c2e7ee351c21a88038698a37bbf6086dacc47e5fa8dcbe232eb98bd`  
		Last Modified: Sat, 19 Dec 2026 02:48:59 GMT  
		Size: 419.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:sid-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:fcaf59cd63dcfea7b76f064eb88f8d59561738ed5a4fc340d4afba441c0b645f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3777807 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2831c30c733fdce6387fd02e04d3ddc37094494255d003fd61d5e61d35518ef1`

```dockerfile
```

-	Layers:
	-	`sha256:2c01d3a05a36d25ab4f29f742f64fb16a1643dff8aab12fccbc81f3cf513d63a`  
		Last Modified: Sat, 19 Dec 2026 02:48:58 GMT  
		Size: 3.8 MB (3761736 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fb75274bbbbeb2f23bd48f14a9c7e7cd041c8c226484b5233401a5321e1bdea5`  
		Last Modified: Sat, 19 Dec 2026 02:48:58 GMT  
		Size: 16.1 KB (16071 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:sid-non-free` - linux; 386

```console
$ docker pull neurodebian@sha256:b34d60b64a6c8889e9669eacc15ac73563a11202f3949b85787ee1f8f84b67f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **66.2 MB (66225416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8d423f5ae43392b14320b82945ccef7eb2b7d92cdced9840a30845dd3d6b62c6`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'sid' '@1797552000'
# Sat, 19 Dec 2026 02:44:32 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:32 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:44:32 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian sid main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel sid main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:44:37 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:37 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list $srcs # buildkit
```

-	Layers:
	-	`sha256:5095ab182a1c83773af02a30182353d209926846a1b36572cc6038d49ea70f91`  
		Last Modified: Sat, 19 Dec 2026 01:16:23 GMT  
		Size: 54.2 MB (54160329 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:50f10627a6c6e89c2763fb80856069cd1b929c86b0906368a0dd513506e085dd`  
		Last Modified: Sat, 19 Dec 2026 02:44:45 GMT  
		Size: 12.0 MB (11969246 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42458a9c3644ba29dd683397fdca8a6b731cc55830ac3745fe69f93888c19455`  
		Last Modified: Sat, 19 Dec 2026 02:44:45 GMT  
		Size: 2.6 KB (2632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34855d3f9299cc59fa3af5b1f860237d050b01b65f5bdbfa449704ae2553b4d4`  
		Last Modified: Sat, 19 Dec 2026 02:44:45 GMT  
		Size: 269.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d115d5a70d1122e0e054022725c182008b5d54e3f5c375a6e29d6fae8a6be44`  
		Last Modified: Sat, 19 Dec 2026 02:44:45 GMT  
		Size: 92.5 KB (92521 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7fd002c6cfd8923af2fdc0967def651c4a558cd0335dbe7976637942f167d9e`  
		Last Modified: Sat, 19 Dec 2026 02:44:46 GMT  
		Size: 419.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:sid-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:e6899ce68ab372ebdcadb4c8fe47e587606b31fd3be5f37ba0fac64f03a73d81
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3772357 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b4b9b4bb46dbada6f8cba6a879a884046016f8857a4cd55dc6e1a38443ceb936`

```dockerfile
```

-	Layers:
	-	`sha256:3b3a0840c9da18a4851bed8220c2d0da6b91cc4c038667247f02773daabd7a1e`  
		Last Modified: Sat, 19 Dec 2026 02:44:45 GMT  
		Size: 3.8 MB (3756456 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9b3099c768ff999d3863332150feeefec3df3e45b608f1e9af0e3cc441ec6192`  
		Last Modified: Sat, 19 Dec 2026 02:44:45 GMT  
		Size: 15.9 KB (15901 bytes)  
		MIME: application/vnd.in-toto+json
