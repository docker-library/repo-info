## `clojure:temurin-17-lein-2.13.1-trixie`

```console
$ docker pull clojure@sha256:6d0319c2532b386dbf72cab97334124ac1a867c093cc90b774f980a77b10c06e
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
$ docker pull clojure@sha256:9b1d0fe7a1bbfe21a244250424ba4d13eb4e6550a9e7f2c322abdb75112060ad
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **221.6 MB (221589441 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c3f84a2e0867fa986acd0d71695638ec7865046d430c9a67234788636e86ab1`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 08:09:12 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 08:09:12 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 08:09:12 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 08:09:12 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 08:09:12 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 08:09:13 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 08:11:39 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 08:11:39 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 08:11:39 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 08:11:42 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 08:11:43 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 08:11:43 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 08:11:43 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:093f53d0e9f641810a7485217f02bd22f1e2ef53f6967daec0ea023f2413dcba`  
		Last Modified: Tue, 24 Nov 2026 03:42:43 GMT  
		Size: 53.2 MB (53229845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3be4136c16389a999318e1e0c082c544bcd961db14cb25d03790a664a6a5e666`  
		Last Modified: Wed, 02 Dec 2026 08:12:23 GMT  
		Size: 144.9 MB (144893050 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:797365ec362e1634d1a4bf2e0ce4c2b5c3b9f83e586fcdba41f620d5a6de0a81`  
		Last Modified: Wed, 02 Dec 2026 08:12:21 GMT  
		Size: 19.0 MB (18950408 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc2a7a8ed130899762c789f2f196dc779d0ae6191cef0d3eea22c9111d4a0281`  
		Last Modified: Wed, 02 Dec 2026 08:12:20 GMT  
		Size: 4.5 MB (4515212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:702f118e0a6f597a989fe046a90a2834b767742bcee46db693f558607380e80b`  
		Last Modified: Wed, 02 Dec 2026 08:12:19 GMT  
		Size: 894.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:8e69359e6d25ceaae90e85745ec3f3ca2f8148b5733ada0fd3cd0a6d35aeaac1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3843806 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0e64c60ad76968e4f219dc1e035d82b37cbb957415c7e090b46408f45672a462`

```dockerfile
```

-	Layers:
	-	`sha256:a79304827a9eb1f1a1d89739c533d0d48ddabd457fc291ba50c101149c052034`  
		Last Modified: Wed, 02 Dec 2026 08:12:20 GMT  
		Size: 3.8 MB (3825448 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d750823992e6bb0acedbdc8ffbbe84504db6dac1361cc780f00bbb47929cfee7`  
		Last Modified: Wed, 02 Dec 2026 08:12:19 GMT  
		Size: 18.4 KB (18358 bytes)  
		MIME: application/vnd.in-toto+json
