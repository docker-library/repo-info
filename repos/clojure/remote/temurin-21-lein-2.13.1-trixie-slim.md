## `clojure:temurin-21-lein-2.13.1-trixie-slim`

```console
$ docker pull clojure@sha256:3966818d168f7a02c99b74965f764603104fc5fde8cc49c97f79e6230f143401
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
$ docker pull clojure@sha256:05fdeca79b5dcf7ba112977e86a0aa51561aa92a7a2668587196f39e0dbe93b1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **212.6 MB (212633938 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:db9691c137f616afc8010851a120c90a76b04cc7455ce27fb833b02d996d2440`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 10:36:19 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:36:19 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:36:19 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:36:19 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 10:36:19 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 10:36:19 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 10:39:15 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 10:39:15 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 10:39:15 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 10:39:20 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 10:39:25 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 10:39:25 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 10:39:25 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8cc35ab066f93cae8cde9c0e4604f560452689476dacd4e28e00f0b15eb5565`  
		Last Modified: Sat, 19 Dec 2026 10:40:46 GMT  
		Size: 157.6 MB (157596516 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28c535dc1b9907d55b5ba4fcc2708b540c6b5d3344470d8ba563a1489e7b3d4d`  
		Last Modified: Sat, 19 Dec 2026 10:40:43 GMT  
		Size: 16.8 MB (16782942 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84597ac1b1d682922e453fc4259c729bbb981aee79ecb403ba0a38d9effdd0e6`  
		Last Modified: Sat, 19 Dec 2026 10:40:42 GMT  
		Size: 4.5 MB (4515213 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e534a9189e8efccc8171dc93d4d959dabe1b02bda250bf313ae4e42684da2d44`  
		Last Modified: Sat, 19 Dec 2026 10:40:42 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:ebb7419718608279597ffce2fcb0b601231859b086eeec878408d5b1749d6a3d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2424447 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0c257e065dcd747ceaa664e65654f6717e515723f3efbdb47e6f3617f52aee17`

```dockerfile
```

-	Layers:
	-	`sha256:cf0254866bdc5e6c6d4db8a04c99fb00a4d68be685a8d1a27464cda65c587492`  
		Last Modified: Sat, 19 Dec 2026 10:40:42 GMT  
		Size: 2.4 MB (2406054 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ebe252dd920ba054d9dd4bab710e44002ff192064eb81b187bed74e766389677`  
		Last Modified: Sat, 19 Dec 2026 10:40:42 GMT  
		Size: 18.4 KB (18393 bytes)  
		MIME: application/vnd.in-toto+json
