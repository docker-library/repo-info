## `clojure:temurin-17-lein-2.13.1-bookworm-slim`

```console
$ docker pull clojure@sha256:4d8c2cd722545b09f79289d9e05c8200667c7d2f0b4e6cc8734ad29be1836d20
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
$ docker pull clojure@sha256:21b812a02b61909f0ab79cc64fe1805810c74b0ab31916f584f212a33b6f8749
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **199.8 MB (199775676 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7152ec44e24e9c7a83c2ea5cb37b689f89983dace266bd8395008583e234d278`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 10:19:33 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:19:33 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:19:33 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:19:33 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 10:19:33 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 10:19:33 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 10:21:47 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 10:21:47 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 10:21:47 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 10:21:50 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 10:21:51 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 10:21:51 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 10:21:51 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:fbd221c38139283867b43213e565333d03e80e13ea06e98d50f7efdac0381ae6`  
		Last Modified: Sat, 19 Dec 2026 01:15:22 GMT  
		Size: 32.1 MB (32087386 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c5d1c15ca36b03adc391f90824bd22bc34448f367945a23c0ab256bdff194e2`  
		Last Modified: Sat, 19 Dec 2026 10:23:13 GMT  
		Size: 144.9 MB (144893028 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44cfefc06ca9e77266f675c2db0a208c4c5422d7543256c64c5b99554fb8296f`  
		Last Modified: Sat, 19 Dec 2026 10:23:10 GMT  
		Size: 18.3 MB (18279129 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38dabe2a4621fb0ee9104f415966fe48a886b1b8c29446feffbb9a6b6dbda5e1`  
		Last Modified: Sat, 19 Dec 2026 10:23:09 GMT  
		Size: 4.5 MB (4515206 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:656ba3b9198df6fb5fb3ba1c39abcae6df125c4af6f6a1fa4254729c423c7527`  
		Last Modified: Sat, 19 Dec 2026 10:23:09 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-lein-2.13.1-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:27525de90a4cd0442ada1ba54ba4efdd8b936944f2380b66fd5f72b900ae796a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2786766 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:971bd16a8748ca872b9dc3fbcdf4f20e2c9a730ad3dffbc2e227417479721c3f`

```dockerfile
```

-	Layers:
	-	`sha256:2b5bfc995580c309d95874356659ec31da1612d3d2c8b39b902af5b25d4f514b`  
		Last Modified: Sat, 19 Dec 2026 10:23:09 GMT  
		Size: 2.8 MB (2768354 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f657aa91b8b981d73c4011cc2c60b99399cd3538fe92ccada49b95355fc03289`  
		Last Modified: Sat, 19 Dec 2026 10:23:09 GMT  
		Size: 18.4 KB (18412 bytes)  
		MIME: application/vnd.in-toto+json
