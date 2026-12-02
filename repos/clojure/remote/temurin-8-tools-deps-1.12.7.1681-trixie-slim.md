## `clojure:temurin-8-tools-deps-1.12.7.1681-trixie-slim`

```console
$ docker pull clojure@sha256:4a56088dbe85b65e9a3134c023f7ac562e08ff72df43209ef4721bd795786029
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-8-tools-deps-1.12.7.1681-trixie-slim` - linux; amd64

```console
$ docker pull clojure@sha256:90392812aa3d333e7f348f645e898641eaef9b08a27eb89bbba2225772a457cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **154.0 MB (154043096 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:74991687da6bfcff8c45bdccd5ea9494e962366c560f5341eb9ad5ccef630f45`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:30:19 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:30:19 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:30:19 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:30:19 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:30:19 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:30:36 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:30:36 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:30:36 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7584d3442fe4c832bf3f34419d783dfb2b063bc3cd6e8279c53d48aefe6d60e`  
		Last Modified: Wed, 02 Dec 2026 06:30:54 GMT  
		Size: 55.2 MB (55210254 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d61dac4cf2c19141ed7e5f2bf36d53964bb35fcacf55b1589611a12256f23a19`  
		Last Modified: Wed, 02 Dec 2026 06:30:55 GMT  
		Size: 69.0 MB (68990016 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f365569394e11499992e29b3a8f6f84daea9062f7eda1c1999fd86c7d6c3aaea`  
		Last Modified: Wed, 02 Dec 2026 06:30:52 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.7.1681-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:5a5cc93ac3da1c65655b7c5eb3fad3713e4dc0137607bad2d20a64779bf1d30e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5396849 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6d7b34d41467578531d4bf693abb34416a82f504df421462f7164a58d7dbe2b`

```dockerfile
```

-	Layers:
	-	`sha256:1265c4184bebddba8cadc8f72a1fe5425e12d333a0b6ddaed6e3c47afda76aea`  
		Last Modified: Wed, 02 Dec 2026 06:30:52 GMT  
		Size: 5.4 MB (5382467 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cc46a0b1e9c87ad852795e32adbeebe913d3d9fcea6a499921905495fe9fb3a5`  
		Last Modified: Wed, 02 Dec 2026 06:30:52 GMT  
		Size: 14.4 KB (14382 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.7.1681-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:0d9901a8d3bcfce57e70915caa3b3845ccfd2469073efa5223e9998a66d56f44
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **153.3 MB (153313029 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ea41426fb161047a656c203709a728d224a0f13c6dd8c7319671ed2d112941f`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:30:35 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:30:35 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:30:35 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:30:35 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:30:35 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:30:54 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:30:54 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:30:54 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bf37e798c20ae3afab8e9d72e9ff5c4912861d3d9d7ba8bea28951bfeeabbaa`  
		Last Modified: Wed, 02 Dec 2026 06:31:12 GMT  
		Size: 54.3 MB (54306569 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d275cc6ed10721b2c95b341fbb62019c8b0a5757a849de36d768a97ce7f145c`  
		Last Modified: Wed, 02 Dec 2026 06:31:13 GMT  
		Size: 68.8 MB (68807783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d3b7dcaf04cfdfec96c0d672b89868b053b9ec98f3659a654aede32d2fb8749`  
		Last Modified: Wed, 02 Dec 2026 06:31:10 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.7.1681-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:5be93b1ac3a28f60af6ec63bb1b9abbdcc429a8c8b7eab1a12ba58a0a2d0e58f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5403428 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9b975d9daea51cf3eba72387c0baef2f68947e3195345ec2d5fe00a0ce06bcb6`

```dockerfile
```

-	Layers:
	-	`sha256:768bc05251631e8efed0e78803f1ef3c882ffb15c2afed0fd45f3a673692b697`  
		Last Modified: Wed, 02 Dec 2026 06:31:10 GMT  
		Size: 5.4 MB (5388928 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b3c4e74fa761b858c6c5cdcb379e2dc47bc27c1620317c0ba91f1b926907870d`  
		Last Modified: Wed, 02 Dec 2026 06:31:10 GMT  
		Size: 14.5 KB (14500 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.7.1681-trixie-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:0948f66a961069cda533eac44c65c3d4b4877e6bd7c7231508d34cc46e7bd698
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **160.8 MB (160770362 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:11f9eb2e1b4aa66bd85bfa5abe78374c261a443126496bfeb96e4f409fa5acd5`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:42:28 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:42:28 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:42:28 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:42:28 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:42:29 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:43:23 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:43:23 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:43:23 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52e029c1402abde0045a81ba06efb0bc13423c0c89a024e3590def8403dd919b`  
		Last Modified: Mon, 30 Nov 2026 20:44:11 GMT  
		Size: 52.7 MB (52706483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d90a9ddb1409c7ec92dc93659835402a669d748f40a7ea38cd8d44005c4fdcc`  
		Last Modified: Mon, 30 Nov 2026 20:44:11 GMT  
		Size: 74.4 MB (74410594 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83aff790e8589250029fb64d53a9abd30d9ee5ffa8859b9a0e5d0d76714c6dc4`  
		Last Modified: Mon, 30 Nov 2026 20:44:08 GMT  
		Size: 614.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.7.1681-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:d4ece4da37827c85c2c18703b4ae6f8bf6ae9f32e411bae0f4879e3e92d25f7b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5401862 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:312717ca812e4303525c5f4817c92f1e57fd8ca10715509b7368a6cc75d62363`

```dockerfile
```

-	Layers:
	-	`sha256:630cc29a0ad682db6b1c59c3d18bde11214c48aac4ce19f18b73290ef7d2d03d`  
		Last Modified: Wed, 02 Dec 2026 07:53:36 GMT  
		Size: 5.4 MB (5387433 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6c3d890e736e83b5e3d50879ea686cf23c3969b2a9fa341d1adbbb173fe2cfd2`  
		Last Modified: Wed, 02 Dec 2026 07:53:36 GMT  
		Size: 14.4 KB (14429 bytes)  
		MIME: application/vnd.in-toto+json
