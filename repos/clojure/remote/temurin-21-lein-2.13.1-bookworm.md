## `clojure:temurin-21-lein-2.13.1-bookworm`

```console
$ docker pull clojure@sha256:6d682a426e86bfd611ce07c12235343af9e7d9ccd8abce747f18e9a86dda09b2
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-21-lein-2.13.1-bookworm` - linux; amd64

```console
$ docker pull clojure@sha256:2576838d950c90ea99927b4d0b62522f2bf439132978d8c6d5e159890d026c24
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.6 MB (231623254 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:059c675913492008a397286f41cd6a9aad2bc7ba1326fc1377078d8210e369fe`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:15:25 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:15:25 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:15:25 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:15:25 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:15:25 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:15:25 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:16:32 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:16:32 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:16:32 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:16:33 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:16:33 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:16:33 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:16:33 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b52d9a6b4e6818878de30c57fe4d3803d175e5cb61c7c6aa81eede2004a8ebd`  
		Last Modified: Sat, 19 Dec 2026 03:17:28 GMT  
		Size: 158.4 MB (158440957 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7469b8b21742f2cd78c0bac6d6049e465c699c26830c6fdbca527a177e4d8c4`  
		Last Modified: Sat, 19 Dec 2026 03:17:26 GMT  
		Size: 20.1 MB (20132414 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd8bf9f125c664bddafad20517d0d00f17b85d7fce74b991c0107ce6a21794ce`  
		Last Modified: Sat, 19 Dec 2026 03:17:25 GMT  
		Size: 4.5 MB (4515177 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8406fbe65d0f175d5f47f0e6d2ff44e72feb59eb16ea867e3eb77dac77e6bc7a`  
		Last Modified: Sat, 19 Dec 2026 03:17:25 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-lein-2.13.1-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:c39ee87f04226c4cdb35fe7a514298e306240d8dee6de21a36b0e6017577e971
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4340496 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe53099c4e192cbbb8de59b86385667df2a48d8cbcca49d367fe72d8c5f69af5`

```dockerfile
```

-	Layers:
	-	`sha256:4f314a5de912b0a0cb93f70b67d3b69599d0c778da1659860ff274fe342dee12`  
		Last Modified: Sat, 19 Dec 2026 03:17:25 GMT  
		Size: 4.3 MB (4321512 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:da24f0817de43bb72051392ef2f02d8abe9c63fcd6344dfe8af46cd2778056dc`  
		Last Modified: Sat, 19 Dec 2026 03:17:25 GMT  
		Size: 19.0 KB (18984 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-lein-2.13.1-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:03f55c875dfcd16b3a8bb980b39abc46befd576a96473ceb75d1485ef3b24d33
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **229.6 MB (229634931 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:71853b41caacb080021458a24a270090602eddcf0849d9112dad31273e78edf5`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:23:54 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:23:54 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:23:54 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:23:54 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:23:54 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:23:55 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:25:03 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:25:03 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:25:03 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:25:04 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:25:04 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:25:04 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:25:04 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a7069191132e5350ec346e8acb86285ab8840d7f5ebd9e23638d075eefc845d`  
		Last Modified: Sat, 19 Dec 2026 03:26:12 GMT  
		Size: 156.7 MB (156720639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dfc6cd5f479ad60cbc18f0f3fd3312392075a97625ea1670e153596d01733f52`  
		Last Modified: Sat, 19 Dec 2026 03:26:09 GMT  
		Size: 20.0 MB (19966836 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34595ac93b99e20c6b508f5dfd1236559b3e29b662d7f0ad8f8ff4d01e0bc102`  
		Last Modified: Sat, 19 Dec 2026 03:26:08 GMT  
		Size: 4.5 MB (4515190 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b93a89a6f5394b0949158a15342e32724a26d183a6b1d825cc7b6e296c0b2ff`  
		Last Modified: Sat, 19 Dec 2026 03:26:08 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-lein-2.13.1-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:89b629d9ecc7167f2632befa32f6df2e33fd155553b628c2e58f4b30a00fc997
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4340280 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:054eb47d49997c447079df23e81cef48f84cd98766cd01126539f0e270895cd3`

```dockerfile
```

-	Layers:
	-	`sha256:734a83a5fa09edb8c9df5f4dbb7b03c047c7b96063798db09c5e9a36bd96bae4`  
		Last Modified: Sat, 19 Dec 2026 03:26:08 GMT  
		Size: 4.3 MB (4321151 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9ea905dca2e762467f9463b28c1b04bf764591d36adb86fd28f006c032305151`  
		Last Modified: Sat, 19 Dec 2026 03:26:08 GMT  
		Size: 19.1 KB (19129 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-lein-2.13.1-bookworm` - linux; ppc64le

```console
$ docker pull clojure@sha256:db0816ba2633667e9e8cab537fd38e1c998b64e82f839ca39bdeaed52aced074
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **234.8 MB (234837321 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:af24439a550db73bc231d82dea6a78c122ca7358d91d13e739b6e7c0905605a1`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 22:43:22 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 22:43:22 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 22:43:22 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 22:43:22 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 22:43:22 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 22:43:22 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 22:46:00 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 22:46:00 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 22:46:00 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 22:46:04 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 22:46:04 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 22:46:04 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 22:46:04 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:936a6a1e0c40eccb1f23047919ed843c0c969e4e372431764e94fd25b358e9c4`  
		Last Modified: Tue, 24 Nov 2026 03:39:19 GMT  
		Size: 52.4 MB (52368504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2dfb866d755750e4603d96918584f5fcac84a3930f242c018d7a12c390f9866`  
		Last Modified: Mon, 30 Nov 2026 22:46:47 GMT  
		Size: 157.6 MB (157596499 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d807a1194174df858fca488fc6ec8c0d8018996e6dddb7ba12779f215fa1660`  
		Last Modified: Mon, 30 Nov 2026 22:46:44 GMT  
		Size: 20.4 MB (20356174 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57b78a793a627ce4a5cecc55c283a7801ac2a9c5c0f30401979d6fe15a73b7e3`  
		Last Modified: Mon, 30 Nov 2026 22:46:43 GMT  
		Size: 4.5 MB (4515215 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7f29ba3a5edecde5084321d6214578de46de8fa485273970469e3e69f59765a`  
		Last Modified: Mon, 30 Nov 2026 22:46:43 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-lein-2.13.1-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:15e05397ffe49e818ebe9b5b616f759686faa65372383de251341dd9681af90e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4310173 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:92095072f9c2ce82e48219ea57bfa449922fc282a2d437b7936a9494fd19258a`

```dockerfile
```

-	Layers:
	-	`sha256:d1ea03647292477452c933381052cf5b3eef71c12a26f96fcd65c7e17b85a811`  
		Last Modified: Wed, 02 Dec 2026 08:17:56 GMT  
		Size: 4.3 MB (4291133 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:abf956be3d49ec43725858255ef40b04e64bd1376d2d5e9169e40f26064c1550`  
		Last Modified: Wed, 02 Dec 2026 08:17:56 GMT  
		Size: 19.0 KB (19040 bytes)  
		MIME: application/vnd.in-toto+json
