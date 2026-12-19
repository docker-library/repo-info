## `clojure:temurin-17-lein-2.13.1-bookworm-slim`

```console
$ docker pull clojure@sha256:379d608624eabdbcc234ab23dc5967a85a7cd9dd6c117d851481dfd5a61044c7
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-17-lein-2.13.1-bookworm-slim` - linux; amd64

```console
$ docker pull clojure@sha256:72b1448b2d713f289b0f524f196ccd2bdd1305778a21a3cf8ded0120c444c82d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **197.0 MB (196956317 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2a10dca323145242961e1dab0bd2d4ad726cbdb0d3904980d1a53d80f2f88906`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:13:55 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:13:55 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:13:55 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:13:55 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:13:55 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:13:55 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:15:00 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:15:00 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:15:00 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:15:01 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:15:01 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:15:01 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:15:01 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4b30f2df10a05fa883d34fc0ba67945a671166ebdc43242fa2f49a034431b7d`  
		Last Modified: Sat, 19 Dec 2026 03:16:00 GMT  
		Size: 146.1 MB (146114255 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b356b85ad3b6d59bf8fb1ebf2d359fd75116502e81c59d4df20b0543ab3d8a00`  
		Last Modified: Sat, 19 Dec 2026 03:15:58 GMT  
		Size: 18.1 MB (18072179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b8324caa92d4e240f5fc1f7cb6d49c09ae0d495a5d495eb4933a74f05079b62`  
		Last Modified: Sat, 19 Dec 2026 03:15:57 GMT  
		Size: 4.5 MB (4515171 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e01c4928a6e3494714a2fddd3cdfe663591e3ca7e3706ab425de6318bdefdff9`  
		Last Modified: Sat, 19 Dec 2026 03:15:57 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-lein-2.13.1-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:7cf8baf8b5eb916b359d5717308cc4ab4e076c0dc806e1c4bee1628c42ee39e2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2785957 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:67c58ee3d1dd97dace90d7a3fe2408d81d23355ccd9133210380bd3307f20518`

```dockerfile
```

-	Layers:
	-	`sha256:d902009c36b6d6e82ec7aeeb25ecaf2527878120e64454b0553f85e0ee0b3dce`  
		Last Modified: Sat, 19 Dec 2026 03:15:57 GMT  
		Size: 2.8 MB (2767589 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0f13cb5d5eccbb18eea64d2e927cc6784e8a5f383ba2b90da60749f8176ac6c0`  
		Last Modified: Sat, 19 Dec 2026 03:15:57 GMT  
		Size: 18.4 KB (18368 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-lein-2.13.1-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:bcdcad2300e388730364c7aa904c97f5b64557f301320c4467e17958652fb9fc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **195.6 MB (195571198 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:af48d7de5bec35d4e7e0848c4018432db9d74883f6962cf973ee9f4388ac2f8c`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:23:16 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:23:16 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:23:16 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:23:16 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:23:16 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:23:16 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:24:21 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:24:21 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:24:21 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:24:23 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:24:23 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:24:23 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:24:23 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4fc6c1e3d27d8d540f8215c1ad79b20c2b65619c2db8d9abadf4895d050e827`  
		Last Modified: Sat, 19 Dec 2026 03:25:11 GMT  
		Size: 145.0 MB (144994632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f34324c130907611315c6e5087ce62387ba8f9f35ddb4248cfb562d2a3d9154`  
		Last Modified: Sat, 19 Dec 2026 03:25:10 GMT  
		Size: 17.9 MB (17906320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c28564dce11dfd0d5de82da067c05f4b243faed4ac5fc696fae5fa244fdbd2c`  
		Last Modified: Sat, 19 Dec 2026 03:25:08 GMT  
		Size: 4.5 MB (4515201 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2ce76977e72bedd3feeea585f2e96d892d8c8b9622c50c6182e48d4cb9d3600`  
		Last Modified: Sat, 19 Dec 2026 03:25:08 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-lein-2.13.1-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:cf26f957a3402e262d4ae79b077f196ab470cfde7faf199f7eddeb9df9fe1d0a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2785694 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d9595149a59fb90ddc86fa8eb2a25eed6b382e8cfea633dab0a62a019553cae`

```dockerfile
```

-	Layers:
	-	`sha256:cc5d4781c62d9d6fbdff16604f4ae4bf4ce744923239a15cf8c18201fd61fbf4`  
		Last Modified: Sat, 19 Dec 2026 03:25:08 GMT  
		Size: 2.8 MB (2767204 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f96725366ab1e4bd87b20fde97aacf1ceaa3a7ad2289c6118b1e0913ac709bac`  
		Last Modified: Sat, 19 Dec 2026 03:25:07 GMT  
		Size: 18.5 KB (18490 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-lein-2.13.1-bookworm-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:6c09fbab84a83737bd52c128a8bd9f133a0449e202d449df8e625fc238a580b2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **199.8 MB (199781394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3dd616f178108bb884883228540898ce09fd68b54252959b45630029f7f151cb`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 08:05:53 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 08:05:53 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 08:05:53 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 08:05:53 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 08:05:53 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 08:05:53 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 08:08:11 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 08:08:11 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 08:08:11 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 08:08:15 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 08:08:15 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 08:08:15 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 08:08:15 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:a6a60ee161e1a240cbcc7442cf284ad6d493b1dd2b14668095ddc44fbce029cc`  
		Last Modified: Tue, 24 Nov 2026 03:39:18 GMT  
		Size: 32.1 MB (32093504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdfc66d53e448c1b9783176c3267003d741c89c1235ff0fa6e07724eb3a0f8c8`  
		Last Modified: Wed, 02 Dec 2026 08:08:54 GMT  
		Size: 144.9 MB (144893073 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:796e7471a48461a7302cf95c0d48d6722a5afc8c31f84b4d79c90480c5f86872`  
		Last Modified: Wed, 02 Dec 2026 08:08:51 GMT  
		Size: 18.3 MB (18278693 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba8f686948e85973326a98e4163d3cece45cd2b5da3c0fc0fb0ac22ba1153f82`  
		Last Modified: Wed, 02 Dec 2026 08:08:50 GMT  
		Size: 4.5 MB (4515194 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd4cf02e2500b81541e5c2b6c044c570329e7c34b85ecec827e4022d4cc19648`  
		Last Modified: Wed, 02 Dec 2026 08:08:50 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-lein-2.13.1-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:3893f042ac94005a9a08e728d98813a9e0093576d4660cee7625132e28ce507d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2755323 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:749815686a8aa719a78d9d6a70e8f703999385d068be7460f80c942f7aa3a53a`

```dockerfile
```

-	Layers:
	-	`sha256:bbf5ca7fd763e32e2eb6f50d83ac9a64c4a1881b20280a09f2635f5590d4243c`  
		Last Modified: Wed, 02 Dec 2026 08:08:50 GMT  
		Size: 2.7 MB (2736910 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ba9365253e61bbe9ab2d08cbb5b011eae42c9440bf91a96b8f430da8368ab17b`  
		Last Modified: Wed, 02 Dec 2026 08:08:50 GMT  
		Size: 18.4 KB (18413 bytes)  
		MIME: application/vnd.in-toto+json
