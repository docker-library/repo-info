## `clojure:temurin-17-lein-2.13.1-trixie`

```console
$ docker pull clojure@sha256:4e3a8dafa098330568000de5d40d541c372f98309b8bc84d611da29c321f1399
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-17-lein-2.13.1-trixie` - linux; amd64

```console
$ docker pull clojure@sha256:71086825328f3f581d42318e7dd5bfe94df52af5aa54224dd1c5457eb722a30f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **218.9 MB (218944936 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1923c211d416368d864c6374cb58a39ddf29447fe3aee4c5a57ab328ad6221a2`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:32:09 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:32:09 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:32:09 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:32:09 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 06:32:09 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 06:32:09 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:33:20 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 06:33:20 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 06:33:20 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 06:33:21 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 06:33:21 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:33:21 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:33:21 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:133e21d3e00f3d2179ee10bc16a86f143abd8d09d42089b8b8542a3f01c80448`  
		Last Modified: Tue, 24 Nov 2026 03:40:25 GMT  
		Size: 49.4 MB (49409288 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3571865e00b89794c8c529aa5c76c6d4443343e6231f08b7777b3516ff269465`  
		Last Modified: Wed, 02 Dec 2026 06:33:41 GMT  
		Size: 146.1 MB (146114254 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a228f2562fadb582f246bb6260a8cfaf506a22b49780c8148080521521be9d0`  
		Last Modified: Wed, 02 Dec 2026 06:33:38 GMT  
		Size: 18.9 MB (18905263 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:badf465796db04fc6af61f0a557615866e0bdc7f57b9ebf5a9014fc059d4c353`  
		Last Modified: Wed, 02 Dec 2026 06:33:38 GMT  
		Size: 4.5 MB (4515201 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f03c50fa4697f94fbab6e6f19a7ee4685375aad3f4d3e7ac4862f33854dbd48`  
		Last Modified: Wed, 02 Dec 2026 06:33:37 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:42c918915b15bafe8e50cbeae73e246d83ebdf6efba769d21b366f0be0f53341
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3844012 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3f7ef6f6441ea26ab0e725f48af894551a2f4df4021e967bd324d3518dca3136`

```dockerfile
```

-	Layers:
	-	`sha256:1cca023d0605a3c252b0ec19aa77ab0932025daf1fddfb90e9d8a4481fcaac20`  
		Last Modified: Wed, 02 Dec 2026 06:33:38 GMT  
		Size: 3.8 MB (3825698 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ff9cc794f9ae997037631cdbcae8f7a358b561b8af957c2eba0551157f63b19f`  
		Last Modified: Wed, 02 Dec 2026 06:33:37 GMT  
		Size: 18.3 KB (18314 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-lein-2.13.1-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:b0b97e82a5c73beb99005fcd07827d6782a51ae272dfa1fb4af6b2c1f1ace4a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **218.1 MB (218146937 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:98b6e9144f8d4f1a7449da131c4cb0ac2e12ad759ff6efca2aa36e229b61a9bd`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:32:36 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:32:36 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:32:36 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:32:36 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 06:32:36 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 06:32:36 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:33:50 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 06:33:50 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 06:33:50 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 06:33:52 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 06:33:52 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:33:52 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:33:52 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:6bf9dd8e528e8b59aba65241842ec43567ab9ff163d6d444bb4701ece0f11093`  
		Last Modified: Tue, 24 Nov 2026 03:40:31 GMT  
		Size: 49.8 MB (49770086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4fd8439fca08289d1a3fe618e3b02ef7c146bce4496a06460e0d4ebe5da6661`  
		Last Modified: Wed, 02 Dec 2026 06:34:13 GMT  
		Size: 145.0 MB (144994596 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:922898271d6baef668562bcec31473d15e5b61ae7ff0ad1f1ec1dbeda81939d1`  
		Last Modified: Wed, 02 Dec 2026 06:34:10 GMT  
		Size: 18.9 MB (18866109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:152dd0362a2066392c29f76b52a601008edbf26cca8970d4551d6f0486b934d2`  
		Last Modified: Wed, 02 Dec 2026 06:34:10 GMT  
		Size: 4.5 MB (4515218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:047e7220699124729b686f49e0132eae406f2c13dc4eb6e149fe524ed2f05683`  
		Last Modified: Wed, 02 Dec 2026 06:34:09 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:00acc94093685b12bdd9f27bbbec5cd4aa5f4e07f990c405c8b3fb05f962479b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3844373 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:31e6343dea15b6153c451e72637af9f0c62bf181b14859e9c45f8d89139f7698`

```dockerfile
```

-	Layers:
	-	`sha256:8be16c85beb688e2608652ff74d619588ebf7493f630cbcc92cfb0bcc655dfbd`  
		Last Modified: Wed, 02 Dec 2026 06:34:09 GMT  
		Size: 3.8 MB (3825938 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ed711cd22a73e7857c6c3a716429bae370e0f7e8e3b8b6959da9b195d50871eb`  
		Last Modified: Wed, 02 Dec 2026 06:34:09 GMT  
		Size: 18.4 KB (18435 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-lein-2.13.1-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:8d1cf34b8ac71c18f0fbcc4fef51a78cb393ecf5e0000e9051a2906b9af61f01
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **221.6 MB (221589495 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad3ec1cfddf947233df9fb651ecbe9ba19440691ebf331ec4142e4daf9fb0b95`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 21:04:34 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 21:04:34 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 21:04:34 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 21:04:34 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 21:04:34 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 21:04:35 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 21:07:17 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 21:07:17 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 21:07:17 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 21:07:21 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 21:07:21 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 21:07:21 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 21:07:21 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:093f53d0e9f641810a7485217f02bd22f1e2ef53f6967daec0ea023f2413dcba`  
		Last Modified: Tue, 24 Nov 2026 03:42:43 GMT  
		Size: 53.2 MB (53229845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d614f0fac375e17d3f850b37352d0d913b1b3fc5f4a01d4e34330702a757396`  
		Last Modified: Mon, 30 Nov 2026 21:08:02 GMT  
		Size: 144.9 MB (144893083 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:382ac470e165d9a81eea0f473e041e05b487060bdef5e3b5d85163f6e205c55b`  
		Last Modified: Mon, 30 Nov 2026 21:07:59 GMT  
		Size: 19.0 MB (18950436 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ecdfbaaeab027b01ce0077ce0aef591faf32ef7a13183bc8ec283ab587ffe29`  
		Last Modified: Mon, 30 Nov 2026 21:07:58 GMT  
		Size: 4.5 MB (4515203 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36b1975b85769dc8ce4accb6bff1dfb524810b7ea4fb461f14a405804f437181`  
		Last Modified: Mon, 30 Nov 2026 21:07:58 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:15f63604527ff23510e7d290d3ab0c4fb139734331f5fd559f2370d83a143f5d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3843806 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a72b1ea41bc6837419520a4aee065c72695cc0e4fc889ee2270da9587e0c3c2e`

```dockerfile
```

-	Layers:
	-	`sha256:ea18f9122ccf18a6eece4970ddf8f1a1ac86214842c6dfdb7074ff26b0e2a154`  
		Last Modified: Mon, 30 Nov 2026 21:07:58 GMT  
		Size: 3.8 MB (3825448 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0eb20ac20d9e88fc995488b39ed0bdf7c1160eea0217bdf0174f3b31fe552777`  
		Last Modified: Mon, 30 Nov 2026 21:07:57 GMT  
		Size: 18.4 KB (18358 bytes)  
		MIME: application/vnd.in-toto+json
