## `neurodebian:forky`

```console
$ docker pull neurodebian@sha256:d4c0a41850f250974e6f499cf9098363fad874697f268538f7afefd3322bdbf6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `neurodebian:forky` - linux; amd64

```console
$ docker pull neurodebian@sha256:5bd1e0c3f3a2c9cdb017a4b832d57a8a7a63ae510c116216e9b579fbdcffe7dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **63.2 MB (63158168 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ec2cf80a03fd35627d0f484a5f51c680a9ff46d3c484fdbde298921bea75d2e`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 02:44:13 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:14 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:44:14 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian forky main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel forky main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:44:17 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:2cab2f559d6a3eeb67c6481aad8aa9d71ff49bc1ee81be5647a0ec7d71b623d0`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 51.1 MB (51091888 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:057d1ea652e2e7178b17e3f08cab8a9d6920f00fc8c6844ce8dc393021e5d0ed`  
		Last Modified: Sat, 19 Dec 2026 02:44:24 GMT  
		Size: 12.0 MB (11972344 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a4d0fed3201f97270d81f5e12d3969a36c6649e89cac5c3c53366e3eef76dde`  
		Last Modified: Sat, 19 Dec 2026 02:44:24 GMT  
		Size: 2.6 KB (2636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f7fa77ccf66526435eedee6681b230333a25049a9f6cd54f13b149c4745d7d6`  
		Last Modified: Sat, 19 Dec 2026 02:44:24 GMT  
		Size: 270.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d2a3ac2c5c75453330a5e44a2abf94b4391544881de0387b23e5fd39632e232`  
		Last Modified: Sat, 19 Dec 2026 02:44:24 GMT  
		Size: 91.0 KB (91030 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:forky` - unknown; unknown

```console
$ docker pull neurodebian@sha256:052ff1d3e1f5d9049a07e1d0884a07d9f270873a8fb998fbe466914970326d03
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3644877 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4834d62dffb7120a6552d2f7ca53be97be7ea28ecf6a3b39a76dc0e6a8011a4f`

```dockerfile
```

-	Layers:
	-	`sha256:37a39851d09174f14d8fc8b9281fe44e003ce344629b9a7e515c1a4a03985cd1`  
		Last Modified: Sat, 19 Dec 2026 02:44:24 GMT  
		Size: 3.6 MB (3630945 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e3b58f66d3dde2e4cc90fc2d2996d745b6653c561082af48989777eb78bee7c2`  
		Last Modified: Sat, 19 Dec 2026 02:44:24 GMT  
		Size: 13.9 KB (13932 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:forky` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:335ee5dfe2bdaa4c09588f8f7c1088da825c824a82b2acc70763cc943bbd3181
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.7 MB (61654398 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c4c93971a90a418f6fe9a9adb9a8daf5610105dd005297ed473e382a01df04b`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 02:48:34 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:48:34 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:48:34 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian forky main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel forky main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:48:38 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:c879162ea2af92b7d1398ed6b59d616d73443807eaed17d985d02f99f4e274ab`  
		Last Modified: Sat, 19 Dec 2026 01:17:20 GMT  
		Size: 50.2 MB (50183610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55f2e4a7c43d6904bab115e193b2fda31638083fe7b1c00cc4f2af3d615597d0`  
		Last Modified: Sat, 19 Dec 2026 02:48:47 GMT  
		Size: 11.4 MB (11376397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5626e4dd85c6f68a8862eab491bf52c796ecf34eef8343280614d56cd713780`  
		Last Modified: Sat, 19 Dec 2026 02:48:47 GMT  
		Size: 2.6 KB (2632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:513454e6a8556ba5dff931c5ebec5d33812f9fadcb358d2482615e3bf4bcaf92`  
		Last Modified: Sat, 19 Dec 2026 02:48:47 GMT  
		Size: 270.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14ae05d27c10dd6634fb58af49b8e7e524c099abe5177cef8b263cbe12bcc72a`  
		Last Modified: Sat, 19 Dec 2026 02:48:47 GMT  
		Size: 91.5 KB (91489 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:forky` - unknown; unknown

```console
$ docker pull neurodebian@sha256:874f31d71c290cdaa0848fe5a2c5c4eb7e29d279b759aac702e52d74b136e2e2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3647993 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a3104875a997d3b8e8d567e7398b0e2c6422b5259617ecc22b417a6e79c5bb4d`

```dockerfile
```

-	Layers:
	-	`sha256:6dfabf66dd2df04d2870458bcd6149d43806e07d32e00f452daa4f99a57afd5e`  
		Last Modified: Sat, 19 Dec 2026 02:48:47 GMT  
		Size: 3.6 MB (3633936 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9da667ac0b38ff12b1306e89fa3b33f1cf0ddc876a87895ca55a9210ffe6b357`  
		Last Modified: Sat, 19 Dec 2026 02:48:47 GMT  
		Size: 14.1 KB (14057 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:forky` - linux; 386

```console
$ docker pull neurodebian@sha256:66f0768dd7ac7e7d94dfe31af3ca9a90efdfd4112738571ba9f3379d1c94ce8f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **63.9 MB (63917261 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d7ee5170654a59f15e3d2400965724efe04e27d519bd8b6133e19f87027f053f`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'forky' '@1795392000'
# Tue, 24 Nov 2026 04:42:15 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:42:16 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Tue, 24 Nov 2026 04:42:16 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian forky main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel forky main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Tue, 24 Nov 2026 04:42:20 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:ad24eb7477cf6ec6782c9a4f3e0669cb79bb950b4d715dd6243dfd2cc7f5069c`  
		Last Modified: Tue, 24 Nov 2026 03:40:12 GMT  
		Size: 51.9 MB (51898500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:63f19a4739736188af2c372249449db423d63e21e580a19e3e279830d74eee68`  
		Last Modified: Tue, 24 Nov 2026 04:42:27 GMT  
		Size: 11.9 MB (11925062 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3900916d28fe65106c44591b0dcbefa376b3e45680a7b9fdbbbf0deea9ec0f8`  
		Last Modified: Tue, 24 Nov 2026 04:42:27 GMT  
		Size: 2.6 KB (2636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:69880bd62c781efeda9f3fd49687a6159a8f99b9c1787674045a56622755552b`  
		Last Modified: Tue, 24 Nov 2026 04:42:27 GMT  
		Size: 270.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d1421396c2e44a016cbd13b405f71d7eae1d37ecd97fd1951ee047d5cb36f1d4`  
		Last Modified: Tue, 24 Nov 2026 04:42:27 GMT  
		Size: 90.8 KB (90793 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:forky` - unknown; unknown

```console
$ docker pull neurodebian@sha256:f25d011e7716088b4e6b3861c44fe86de405a29b899608d43f480399231a7dd0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3611638 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:533de85fa84079cc565ce134b0a7f3eda3902ccda3e6e510615feba531c5ce71`

```dockerfile
```

-	Layers:
	-	`sha256:7e6d5f6c2909bfa64a305f99ac9b84e32e36f54921388b5d98dbaf0e001b63a2`  
		Last Modified: Tue, 24 Nov 2026 04:42:27 GMT  
		Size: 3.6 MB (3597734 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9e13f63f2b4430d90ff3e6fe91a906713f4d562edacdc2b70dc65009735eb4d4`  
		Last Modified: Tue, 24 Nov 2026 04:42:27 GMT  
		Size: 13.9 KB (13904 bytes)  
		MIME: application/vnd.in-toto+json
