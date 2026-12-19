## `clojure:temurin-21-lein-2.13.1-trixie-slim`

```console
$ docker pull clojure@sha256:dbfe55881eb786120f8a16ca06fd8ea656da268bd94d66b8fb723ee26139678f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-21-lein-2.13.1-trixie-slim` - linux; amd64

```console
$ docker pull clojure@sha256:8f59bc28f1982a67a67793857927127954d10af8d5ad1e2e055eafaaf6714125
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **209.6 MB (209631030 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f8e6f1ad5df5aadff4947fca0206c0f7ad786129ec86b68468924ac5e60ee48c`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:15:51 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:15:51 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:15:51 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:15:51 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:15:51 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:15:51 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:17:06 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:17:06 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:17:06 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:17:08 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:17:08 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:17:08 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:17:08 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1faa1b4b037546ea8e54f21829e13ada5b0fef597b65b593f105965e3c765059`  
		Last Modified: Sat, 19 Dec 2026 03:17:59 GMT  
		Size: 158.4 MB (158440951 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35e68ac43a52aa3a13e7355b6a8cdb8257d68a7c5bcf4d3389b276e92978d189`  
		Last Modified: Sat, 19 Dec 2026 03:17:56 GMT  
		Size: 16.7 MB (16744129 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85a2cc39895bed9a5298f56746a6dd8c0efd9f12bc50f5aa3dd8d94393ba3a4e`  
		Last Modified: Sat, 19 Dec 2026 03:17:56 GMT  
		Size: 4.5 MB (4515206 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3747d3b47be1d9f95a5f9f37564a4dca187a8d58491987e2fb4edee971cd91f`  
		Last Modified: Sat, 19 Dec 2026 03:17:55 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:8a0541d05c188676df0754671f9312550e4fe9cdd80be25dc2dfd78f92328eb2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2424503 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2b724152a3d28481c4155d1d5a2ced3d17f02e6a6bcb1521b5a55bdd1dc2284b`

```dockerfile
```

-	Layers:
	-	`sha256:8bcefc9079360c1da977cdd5497298a52c36db8cc21a092553229a84852c9f86`  
		Last Modified: Sat, 19 Dec 2026 03:17:56 GMT  
		Size: 2.4 MB (2406154 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d26bac0547d73c93696d4abcd4f34bf9433084a9da6d9290fb6bac69fa8b4f27`  
		Last Modified: Sat, 19 Dec 2026 03:17:55 GMT  
		Size: 18.3 KB (18349 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-lein-2.13.1-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:e383622dabac20f8a44961c6c842508347b02fd9b0299b1c8ec74d9d844b4894
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **208.2 MB (208233047 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e01efbba737abb5ff2017880f6c49ca38bb6649b9ea9ed58eb467813f2d207f7`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:24:46 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:24:46 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:24:46 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:24:46 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:24:46 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:24:46 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:26:00 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:26:00 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:26:00 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:26:02 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:26:02 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:26:02 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:26:02 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23398d1a75b73e6f6c8290ed0cf0f352e907e8d223f798dd937110ef2f45c862`  
		Last Modified: Sat, 19 Dec 2026 03:26:48 GMT  
		Size: 156.7 MB (156720639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b500d72a3c00823bce64a5e540e56437530067a6d516400ce21bc4ac19f7762c`  
		Last Modified: Sat, 19 Dec 2026 03:26:45 GMT  
		Size: 16.7 MB (16711972 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5e4ca720b3684915f29088737cd9598068b156071be70fefec244562ca2b334`  
		Last Modified: Sat, 19 Dec 2026 03:26:45 GMT  
		Size: 4.5 MB (4515217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22179dac058e951484fa328bc98f6f78264e940db8f8e7acad01c117ddd7015d`  
		Last Modified: Sat, 19 Dec 2026 03:26:45 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:25322108f904cae71d150646acf1ff39607ef18d9a311bca31d29573a21012a0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2424262 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3e89ef1b46eaef2d612097303c8ce9e1a8f592304c8add233f283a4ab49d09fd`

```dockerfile
```

-	Layers:
	-	`sha256:67d10a8fed1e3ce8f698d8f1dbbedb9239e2275c461cd5b65a6ca7930597ea66`  
		Last Modified: Sat, 19 Dec 2026 03:26:45 GMT  
		Size: 2.4 MB (2405792 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:aa02ba7322c4ebdb34d323eec018c67559152776a21e612a1a933b52c579d27e`  
		Last Modified: Sat, 19 Dec 2026 03:26:45 GMT  
		Size: 18.5 KB (18470 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-lein-2.13.1-trixie-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:0857d6cd2d55f520dfa9d4c56688525f2cb9726631813c94e7790769505f09a0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **212.5 MB (212544714 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:78ae8e1871bc16b824b17c7993c3d3fdbf04a7d338727f37633eb50c101f9956`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 23:01:43 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 23:01:43 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 23:01:43 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 23:01:43 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 23:01:43 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 23:01:43 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 23:05:45 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 23:05:45 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 23:05:45 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 23:05:50 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 23:05:51 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 23:05:51 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 23:05:51 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19ab13fd8982888e64be1861fdc42359a17784799782c6bbb677b856aab43cee`  
		Last Modified: Mon, 30 Nov 2026 23:06:44 GMT  
		Size: 157.6 MB (157596457 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fefda4b61b905f49580dbbd03509061ed7f939e6849bbf0fd166840c8893394`  
		Last Modified: Mon, 30 Nov 2026 23:06:41 GMT  
		Size: 16.8 MB (16779461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dadca43bffa19b5058db491824c7d7ce06411eb4a1aecbb1323aa61e66ee31e4`  
		Last Modified: Mon, 30 Nov 2026 23:06:40 GMT  
		Size: 4.5 MB (4515227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f55b8f9166a0752c5e9b909546df318ca2e1e3417a5af0c679189dc72154fd7`  
		Last Modified: Mon, 30 Nov 2026 23:06:40 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:443dc8ded5f2a9d28e4af0fb50048fa0b940c846c2685ee1cccb28e6efd44c96
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2391761 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:56efc54b5e690bb0a6ce00c2a465db0fd9dfc1ef9079fa64345e3a367c4107dd`

```dockerfile
```

-	Layers:
	-	`sha256:9d8d493697c90dd02d991eeae95bac2962860b6839ac32e2fbb0e37220f591ef`  
		Last Modified: Wed, 02 Dec 2026 08:19:30 GMT  
		Size: 2.4 MB (2373368 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f13b0fd03096aca4c38f8ca4a77c2b9d1ecb30fd2f244160673300fe1434d9af`  
		Last Modified: Wed, 02 Dec 2026 08:19:30 GMT  
		Size: 18.4 KB (18393 bytes)  
		MIME: application/vnd.in-toto+json
