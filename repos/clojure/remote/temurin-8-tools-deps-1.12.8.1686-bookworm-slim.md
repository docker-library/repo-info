## `clojure:temurin-8-tools-deps-1.12.8.1686-bookworm-slim`

```console
$ docker pull clojure@sha256:062031295b02060bc55283acd5f89f27a4ab541c559f24a44bb39d9fecdb8aac
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-8-tools-deps-1.12.8.1686-bookworm-slim` - linux; amd64

```console
$ docker pull clojure@sha256:8d8552cb4ef9ddbf45ae8dc46996d6c48800b066ab8b5bd1ee66063a09997b11
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **150.0 MB (149974967 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0c078721716c3b0aa92cdf8a9f1aa22457545fcba70072da7bce15362c8f3e32`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:11:12 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:11:12 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:11:12 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:11:12 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:11:12 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:11:27 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:11:27 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:11:27 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b111929655fe2914b44040c823e0891fb88e47eb6bd4905a779316267ec3a6ec`  
		Last Modified: Sat, 19 Dec 2026 03:12:11 GMT  
		Size: 55.2 MB (55210253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:661a4e755bdc6bdade472a0b5f7573b455d5d43711e12227ce08ce95a8a62035`  
		Last Modified: Sat, 19 Dec 2026 03:12:11 GMT  
		Size: 66.5 MB (66510286 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c769ec039527beebc74faa3a3a506ad8c37c14d76b0a06b45b14a3986afc43ae`  
		Last Modified: Sat, 19 Dec 2026 03:12:08 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1686-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:c04e5c5bb52bcc25f1c1d43c3a8c948656c21d3a03e1eca37233e8efd20e6ac7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5306484 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:70a87d73065497394846ba4e1f46d00202a6e094d788646db530d0a080653644`

```dockerfile
```

-	Layers:
	-	`sha256:c5e0de489f506a502483f15bfb77a859ceac93626c14a6b7b8677761fcf45549`  
		Last Modified: Sat, 19 Dec 2026 03:12:08 GMT  
		Size: 5.3 MB (5292082 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9c797839562fc2e5f54c19ee543d5250746584b0005b5903fdf0a5be73014600`  
		Last Modified: Sat, 19 Dec 2026 03:12:08 GMT  
		Size: 14.4 KB (14402 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.8.1686-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:c871a6ede3a3771f370043953d11481aa600a436f664579ba468dbd80f9f5020
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **149.0 MB (148957307 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:502703c82ee145b091ffd1881aef22749f4ca51f2ec6a0094e2865b82c3a751a`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:20:53 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:20:53 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:20:53 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:20:53 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:20:53 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:21:07 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:21:07 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:21:07 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e340a357134eea6ed89a09482ff970c61b83e42afb223099a834855b40208908`  
		Last Modified: Sat, 19 Dec 2026 03:21:59 GMT  
		Size: 54.3 MB (54306538 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2423e6abbcb99c54a03f324fc80b6c2ed1169321eb81105a3dd710cb8d74cc62`  
		Last Modified: Sat, 19 Dec 2026 03:22:00 GMT  
		Size: 66.5 MB (66496007 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:711bbd9c8ebc5d5473ae439f673eee30e1c38c5bed0c7be114573261024d4fb7`  
		Last Modified: Sat, 19 Dec 2026 03:21:57 GMT  
		Size: 615.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1686-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:d59a18ec639794f96e0d0061a8ee4056c88dd76b01a1585e16d4e1d6f007a81b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5313063 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1116727933e9a0b63ef1cd57f8f50ec98504e94cebcb147c48070ae35005e9c0`

```dockerfile
```

-	Layers:
	-	`sha256:db74f9e41623c473f38135114d68df2eaf10fd63131426078f04e0a61782f4df`  
		Last Modified: Sat, 19 Dec 2026 03:21:57 GMT  
		Size: 5.3 MB (5298543 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7d2cdf7db5804695436facbad60ef5c908c2b0a572def5b17535b1ccf12c719d`  
		Last Modified: Sat, 19 Dec 2026 03:21:57 GMT  
		Size: 14.5 KB (14520 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.8.1686-bookworm-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:789e21bdf9effa8b7761a3ec1520436f00ad6b40b6e4fb7d0353746931bd4700
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **157.1 MB (157129134 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:025ae67453c0e6dde5643ac4ded8dbf939adcab3b0577e705c3b5079ff9f7365`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 09:58:09 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 09:58:09 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 09:58:09 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 09:58:09 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 09:58:10 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 09:58:50 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 09:58:50 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 09:58:50 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:fbd221c38139283867b43213e565333d03e80e13ea06e98d50f7efdac0381ae6`  
		Last Modified: Sat, 19 Dec 2026 01:15:22 GMT  
		Size: 32.1 MB (32087386 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:881e2b130aefafc3f600ad73c9c53c255951a97de9091d08e6b32bc467bf405b`  
		Last Modified: Sat, 19 Dec 2026 10:00:17 GMT  
		Size: 52.7 MB (52706472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85fa88ea487801d99d3c68f857af86fb25e878180893ce96570db7750d47fe56`  
		Last Modified: Sat, 19 Dec 2026 10:00:20 GMT  
		Size: 72.3 MB (72334634 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3aa550d12854db0c2ad21ca8b926fb4415416982cf9047813b2a42adcf864e2`  
		Last Modified: Sat, 19 Dec 2026 10:00:01 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1686-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:31930f647fc93ec727d6580876711e21b158c42cdedcf93948620722549378df
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5312163 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c4a9c0cc9839cbab751b23aa5a4386542919079300f0edd51c102887735df9fc`

```dockerfile
```

-	Layers:
	-	`sha256:21a61e00d0fa94b780b8ae23cbd4929ae58653ccf0a4f588a06cb3a7190f0e06`  
		Last Modified: Sat, 19 Dec 2026 10:00:01 GMT  
		Size: 5.3 MB (5297713 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8bba04b3539759fd2b7399371948e7fd5dd908b216c809548cb5ebba5b1a0862`  
		Last Modified: Sat, 19 Dec 2026 10:00:01 GMT  
		Size: 14.4 KB (14450 bytes)  
		MIME: application/vnd.in-toto+json
