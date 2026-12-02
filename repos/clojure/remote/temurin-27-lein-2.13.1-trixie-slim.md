## `clojure:temurin-27-lein-2.13.1-trixie-slim`

```console
$ docker pull clojure@sha256:24c3b1a68f7292d53015352fa098ef6b4563f00f7bddf542bcf7c47b64593f63
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-27-lein-2.13.1-trixie-slim` - linux; amd64

```console
$ docker pull clojure@sha256:b4332f51552fdcbb968b43d1937d70a16d8079dc98e1d7195d82a56c191d8a34
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **144.8 MB (144760541 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:525f368bb2911d5a3a500c83262c3ba720caa99b2d097035f1bdba3adccf10fc`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:36:00 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:36:00 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:36:00 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:36:00 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 06:36:00 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 06:36:00 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:37:14 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 06:37:14 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 06:37:14 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 06:37:15 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 06:37:15 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:37:15 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:37:15 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64ad7dae4b058d6cec6dad60f04580496055a2aaf61b838cd995c10c8b9ed6ae`  
		Last Modified: Wed, 02 Dec 2026 06:37:34 GMT  
		Size: 93.6 MB (93649633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0929766d8ed2de1b0db438fee81684395e9381bb8d636f93d372146639fd667`  
		Last Modified: Wed, 02 Dec 2026 06:37:32 GMT  
		Size: 16.8 MB (16752628 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:836a2efd477bc4ccfd6169c6f342b4868f17c1496f674166f932f1c44d0e86bd`  
		Last Modified: Wed, 02 Dec 2026 06:37:32 GMT  
		Size: 4.5 MB (4515168 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfb6db09dddc35fd9cc7a8a26f4d92a1a1c6279eb74838385c55c139eb5a420d`  
		Last Modified: Wed, 02 Dec 2026 06:37:32 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:e159571c038b1f3232bea129f075643869ed4c402b67c32e4b1d776e87983554
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2353770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:937bb90a30013c580142fb0fc1ec9ca08ab1d1369766d82912daa5339a1bd846`

```dockerfile
```

-	Layers:
	-	`sha256:cdcc3c98d79908af3a527c8144658648af4b5867b30d3c5d42a6da09513b6d43`  
		Last Modified: Wed, 02 Dec 2026 06:37:31 GMT  
		Size: 2.3 MB (2335428 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:26d74577802f81d3fa777a0555113dcf5b9e1348ab051f9f91c57ea265136a34`  
		Last Modified: Wed, 02 Dec 2026 06:37:31 GMT  
		Size: 18.3 KB (18342 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-lein-2.13.1-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:566692d5d34f9af170f9b38c6958f63b4cfae957e96a270a6b6e859cd127e298
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **144.1 MB (144094969 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:317d0f0ea0586ab937a78d43f596f3adff28598db92e7b42bcf41e3393d2ea2c`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:36:35 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:36:35 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:36:35 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:36:35 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 06:36:35 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 06:36:35 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:37:51 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 06:37:51 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 06:37:51 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 06:37:53 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 06:37:53 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:37:53 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:37:53 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b8fe09e0d21562aab6ef6acc842f796cf8b24b302d2ed01a9121a747eb9ae35`  
		Last Modified: Wed, 02 Dec 2026 06:38:12 GMT  
		Size: 92.7 MB (92662984 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f98cd564f36251129c77b8f8cf691be8f64547f1ff60c5ec113a848662b85354`  
		Last Modified: Wed, 02 Dec 2026 06:38:10 GMT  
		Size: 16.7 MB (16717797 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e46b6ec9a1958da33f23458ed4766924c8fcc4157b5eec3cd3973217f86b7da`  
		Last Modified: Wed, 02 Dec 2026 06:38:10 GMT  
		Size: 4.5 MB (4515224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:63fbf5a646b2b04476b506891d31ac840c2c64b47cbd3e27b4d88a8af1a38ad5`  
		Last Modified: Wed, 02 Dec 2026 06:38:10 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:8ad0815be07e95099d79dd81d56640672ae2989c453e2034becb49c9a8ff29de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2353498 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0d42efd6e69f1b4c492c6609c1ffa274ee6d8da86225ab7400f441ec800c7e75`

```dockerfile
```

-	Layers:
	-	`sha256:979ef042cb1c360b659622ac65f091df9140f0efdc14f33127912e4bc6195bee`  
		Last Modified: Wed, 02 Dec 2026 06:38:10 GMT  
		Size: 2.3 MB (2335035 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7a9a5c0f4984a7eeb5e9195db9f608b28695ec7594060bf44e7df2cce416ae61`  
		Last Modified: Wed, 02 Dec 2026 06:38:10 GMT  
		Size: 18.5 KB (18463 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-lein-2.13.1-trixie-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:cde3992ab45943ff5331f717b15401d1e2e6bb0c6d20ce8e961633dd5a076559
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **146.9 MB (146880862 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bef6ccaa8b9279034a1d7b45dca5c4fdd9423c3690e3f79ea8a87bd9dd66d0e1`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 23:35:06 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 23:35:06 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 23:35:06 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 23:35:06 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 23:35:06 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 23:35:06 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 23:37:45 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 23:37:45 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 23:37:45 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 23:37:49 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 23:37:50 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 23:37:50 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 23:37:50 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db4eeb4d5ba4fcd11281129df60326fc55fc21b6942a21ce86a014ccf122bf19`  
		Last Modified: Mon, 30 Nov 2026 23:38:26 GMT  
		Size: 91.9 MB (91933300 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64de60c1ca88bd69339388c4f8d48653d564a63c42468120aefd1cb2fc0f86bc`  
		Last Modified: Mon, 30 Nov 2026 23:38:24 GMT  
		Size: 16.8 MB (16778758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1afe6bad9e7020de4686ff0bf96bd7c9520a299d7a3d800a40e8ec65c8c90a4f`  
		Last Modified: Mon, 30 Nov 2026 23:38:24 GMT  
		Size: 4.5 MB (4515236 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c2fe8a7f88fe2ac67e76b29b6ae34d5bf20b2832ce3ff4e611da430b26160819`  
		Last Modified: Mon, 30 Nov 2026 23:38:23 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:bfda64a1f6de74757d09a70674207ccf7c45237a0ccb650b4ffa60e9c21b1e6f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2336869 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2c41849db2b65ccf44f4d15233f9142808a3460052c98a48b03dfc116dfeca32`

```dockerfile
```

-	Layers:
	-	`sha256:3e3ab2855bedc33e96aeb8e70e2e4dc03043a1378f021400a24a3ac578cfa41a`  
		Last Modified: Wed, 02 Dec 2026 08:35:30 GMT  
		Size: 2.3 MB (2318483 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0efd62f80261bb14b4ab56a98cf6fd9fb11d05651a3c24deb7b60494387057a2`  
		Last Modified: Wed, 02 Dec 2026 08:35:30 GMT  
		Size: 18.4 KB (18386 bytes)  
		MIME: application/vnd.in-toto+json
