## `clojure:temurin-11-tools-deps-1.12.8.1686-trixie-slim`

```console
$ docker pull clojure@sha256:dfe92409b1db29dea9c9e6f2209f69b274c3475030d5bab57aace3d458fa2713
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-11-tools-deps-1.12.8.1686-trixie-slim` - linux; amd64

```console
$ docker pull clojure@sha256:3c649caaedcfd53799efeb11289009684e584a8b33d40e3b04ff2df0cd77eb37
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **247.8 MB (247757546 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b66069a476d542aa90ac7fafcf44272f68ce5a97eb33378a760bf2cd3389e1c6`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 07 Dec 2026 21:29:32 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:29:32 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:29:32 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:29:32 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:29:32 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:29:48 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:29:48 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:29:48 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72d4876fef05ffad47c7a6ab25d5b085ae1e415ff311153d88f4c6110afb9e52`  
		Last Modified: Mon, 07 Dec 2026 21:30:08 GMT  
		Size: 145.9 MB (145945803 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:edb1ff53d32e3a1bbfb6d6523c961c233412482954a200537fb6e52b54ac3f96`  
		Last Modified: Mon, 07 Dec 2026 21:30:07 GMT  
		Size: 72.0 MB (71968916 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b9cb2524ddaaf40f8c5a617bfaca0af704deb62c2827fb59b3640b1859a30b3`  
		Last Modified: Mon, 07 Dec 2026 21:30:04 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.8.1686-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:53142fdc2beb78b6deefed648dfab067c4c066145c46e7eb78576ce584ca1487
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5296031 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1b2323b1b881643134b54fbab4ab7eaf7c78cc356d138c76b1915c4e0f908c01`

```dockerfile
```

-	Layers:
	-	`sha256:f860adf0b2604df1700f784cf0a0a322b663aa6097a7d3ead5347807f11b54a9`  
		Last Modified: Mon, 07 Dec 2026 21:30:04 GMT  
		Size: 5.3 MB (5281635 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e0a8e59ad2e694e032c4f03b95cc687debdfe12205636e348d84ea0d47582729`  
		Last Modified: Mon, 07 Dec 2026 21:30:04 GMT  
		Size: 14.4 KB (14396 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-tools-deps-1.12.8.1686-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:746afc70015bb0e9b73dbe80f594ba9f748cdb37a0c09a858234f70ae58fdfbe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **245.0 MB (245008068 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:54573b6ad79c18ad5ac96759592f280d7167b5e25c0106d96ffd28368544bfb8`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 07 Dec 2026 21:29:18 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:29:18 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:29:18 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:29:18 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:29:18 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:29:35 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:29:35 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:29:35 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a52cccb7a569d8f3504ea0cc0f51834f9b58b3126c13d0b6721688b7fbb4a13a`  
		Last Modified: Mon, 07 Dec 2026 21:29:56 GMT  
		Size: 142.7 MB (142664283 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a0f23bd8f0ba1e499cca8185404ad6b5e33452f881183f14135d8a030c2efc8`  
		Last Modified: Mon, 07 Dec 2026 21:29:55 GMT  
		Size: 72.1 MB (72145109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4bef38524f7b5e961173849a6c9561435467d3395f4b9210909fc7eedf16539`  
		Last Modified: Mon, 07 Dec 2026 21:29:53 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.8.1686-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:69b582bbcecfc02d285bd2197b8d437052e45822c3c1e0a6162eec0cbbbd222c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5302528 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:40b8b6bcbd8b418573a51d0f18b0897398facd2c904c12467ac814dde4bbc3cf`

```dockerfile
```

-	Layers:
	-	`sha256:5b41edc3602f1459ca41b0cc514426302c8768284cfeae27d8870fcb0c8105fe`  
		Last Modified: Mon, 07 Dec 2026 21:29:53 GMT  
		Size: 5.3 MB (5288014 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cc69bd270ef375d37b5865d07d545218fd58e8c67b2acccd7c1cacae531bd8df`  
		Last Modified: Mon, 07 Dec 2026 21:29:52 GMT  
		Size: 14.5 KB (14514 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-tools-deps-1.12.8.1686-trixie-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:574a303bff5a85a360d8070d679143b7ad8f3155362c59f30d8c4c6ebd3cc353
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **243.6 MB (243596696 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:03d2494e6c332728773b8a316531b316a309cac6bf50f34a254f35c08ceb63b2`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 07:59:30 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 07:59:30 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 07:59:30 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 07:59:30 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Wed, 02 Dec 2026 07:59:30 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:36:48 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:36:49 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:36:49 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b19eaac82258749795d4d9c12523fd02a93dc53aa4a844f947244b082858b4b`  
		Last Modified: Wed, 02 Dec 2026 08:02:52 GMT  
		Size: 132.3 MB (132316738 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c630e8bf28448515d869517d02e203a74bafb334bc0ed51c3d401c1781b8193a`  
		Last Modified: Mon, 07 Dec 2026 21:37:27 GMT  
		Size: 77.6 MB (77626676 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52dc43eb4efef95f3bb34e6d2401b88c8071723ec01ccfb0ccfc552290666eb1`  
		Last Modified: Mon, 07 Dec 2026 21:37:25 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.8.1686-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:2f949380da973d6caacc8e7f5ef929f1b20ff9ba8e81d16b74eadf572da9524c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5298589 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0369eb59eb88d833e98529f6405ce5cb3a746f7e25b4511f9352862391905786`

```dockerfile
```

-	Layers:
	-	`sha256:f985465099c1094f6e76a6911c066542e1bcad5a05ed44617110b0aa4b7d6dc9`  
		Last Modified: Mon, 07 Dec 2026 21:37:25 GMT  
		Size: 5.3 MB (5284145 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:78cbe836fea0897a1be36137133b11c491f7998928814de972d0fec3ba3fe517`  
		Last Modified: Mon, 07 Dec 2026 21:37:25 GMT  
		Size: 14.4 KB (14444 bytes)  
		MIME: application/vnd.in-toto+json
