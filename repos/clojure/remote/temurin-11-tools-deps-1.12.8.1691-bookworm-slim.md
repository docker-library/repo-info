## `clojure:temurin-11-tools-deps-1.12.8.1691-bookworm-slim`

```console
$ docker pull clojure@sha256:d6c7a5c90f2b9184ae51279dc51b418076997c59397bb0dc672e11272febaedc
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-11-tools-deps-1.12.8.1691-bookworm-slim` - linux; amd64

```console
$ docker pull clojure@sha256:21fbc57d8824296c3eb9c931142a920f99981b1f9bce91dd91cfe1ba52c4352a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **241.3 MB (241270580 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2c5e087054f9adcb0b4f81518d49e3fb19b744aeb0c54f7bdcc5b46cfb7652fb`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 26 Dec 2026 23:10:43 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:10:43 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:10:43 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:10:43 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:10:43 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:10:56 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:10:56 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:10:56 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba0dc80e62f44910ceb5752f60429a646aa555474aceb1a8853607d37edc885e`  
		Last Modified: Sat, 26 Dec 2026 23:11:41 GMT  
		Size: 145.9 MB (145945802 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35c5f3c459adab677308f244b65417739d0a2f19d440696b5864128a21c80333`  
		Last Modified: Sat, 26 Dec 2026 23:11:40 GMT  
		Size: 67.1 MB (67070354 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99e17b21934ca629c10ea351b3f4b6fb692822094403dc4b87e95614dbf43501`  
		Last Modified: Sat, 26 Dec 2026 23:11:37 GMT  
		Size: 609.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.8.1691-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:129bdb4f363440e82236b49cee647816ffce1c4635901d9a9f33b38eff29c744
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5193184 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e542e3e006c249461746dbc5105ef0ea1b07ce220be8658ce10cccc9b5496240`

```dockerfile
```

-	Layers:
	-	`sha256:f8678a6e53e78c3bed5e84621ba91d83b2e3b9796152e128f2d5c888a48ac9fe`  
		Last Modified: Sat, 26 Dec 2026 23:11:37 GMT  
		Size: 5.2 MB (5178763 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4c6cd86330a4b14576b64e0c029573b9bf626af1719a72e1e8248cf8dc5cde69`  
		Last Modified: Sat, 26 Dec 2026 23:11:37 GMT  
		Size: 14.4 KB (14421 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-tools-deps-1.12.8.1691-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:c3d6d92a95917122dc1cb084ebbfcb9d66178d93f8dd888ac027cc0dc3593054
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **237.9 MB (237890179 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e825fb65a4344f9be358a172e3df15a8175b9c0272d1d576baaea26779796b0b`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 26 Dec 2026 23:16:45 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:16:45 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:16:45 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:16:45 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:16:45 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:16:59 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:16:59 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:16:59 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8550ffd61dc5c7c82f07c8751148f50520b1e74e3bac11ebe5a39955cc52e7c3`  
		Last Modified: Sat, 26 Dec 2026 23:17:50 GMT  
		Size: 142.7 MB (142664245 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:696ab57920d278a61b41a9b7d5fc72bc75da909f6057f00679bd3172f7bcee8c`  
		Last Modified: Sat, 26 Dec 2026 23:17:49 GMT  
		Size: 67.1 MB (67071174 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13161e16655119e15871a1c3bc47cc825c3e2f38f26b8bd4cd810cc15db6b454`  
		Last Modified: Sat, 26 Dec 2026 23:17:46 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.8.1691-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:379bb89112cd3bcc253433ae27e145db7cdbce06eae2f46c7d4c124d2f2a3fbe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5199681 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a9afe4fc63daaf99e2c6117952adc9937667e0cf217a74f355bcec000ce3541a`

```dockerfile
```

-	Layers:
	-	`sha256:19c8353401558662e8be61dc7848afac8af9f09324b6fd4e088897532bd5f331`  
		Last Modified: Sat, 26 Dec 2026 23:17:46 GMT  
		Size: 5.2 MB (5185142 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d7539698af9aae138c41ab8bfbd31bb28e2a2b635185af5e0744506bda6aacd0`  
		Last Modified: Sat, 26 Dec 2026 23:17:46 GMT  
		Size: 14.5 KB (14539 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-tools-deps-1.12.8.1691-bookworm-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:3f6584e688eefaccd88cdf91708a942f6c0e85ad381e9a478dfb49d481d34404
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **237.3 MB (237321322 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7fe3168a051a7009ce19873ab36c00de692c3d61f00092bb0aba9281b4d9294b`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 10:03:50 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:03:50 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:03:50 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:03:50 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 19 Dec 2026 10:03:51 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:49:30 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:49:30 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:49:30 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:fbd221c38139283867b43213e565333d03e80e13ea06e98d50f7efdac0381ae6`  
		Last Modified: Sat, 19 Dec 2026 01:15:22 GMT  
		Size: 32.1 MB (32087386 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:565ea638035448e2580d7452273321ddb413f91ff9cd147e97c8b47983679bc7`  
		Last Modified: Sat, 19 Dec 2026 10:07:55 GMT  
		Size: 132.3 MB (132316752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:73f6887a05b5624e0f045474c65105d9bdd8a33502d6e716f2a26ac5c3913ad3`  
		Last Modified: Sat, 26 Dec 2026 23:50:57 GMT  
		Size: 72.9 MB (72916539 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ac150425987c1f784b7e32863f8af3ed4ce0b19643ccf29424a0ba537cf7512`  
		Last Modified: Sat, 26 Dec 2026 23:50:55 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.8.1691-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:04b26e7f7621b0cf77e9314fbaf89aff46c6f6d130c4352013181cca883e993f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5195866 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:315494516c8868aa564ad9666bf1c5b742e4aafb290613d9734fdc298ce6a8b5`

```dockerfile
```

-	Layers:
	-	`sha256:6ca2594608bca7510c2d49c3aea3e638c61d9c0b121b7fd1b390a26acb1f2ced`  
		Last Modified: Sat, 26 Dec 2026 23:50:55 GMT  
		Size: 5.2 MB (5182352 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0ee3871080a757721bdc6b7f1b63be6be67753cce8070279255fda6ee5bba61e`  
		Last Modified: Sat, 26 Dec 2026 23:50:55 GMT  
		Size: 13.5 KB (13514 bytes)  
		MIME: application/vnd.in-toto+json
