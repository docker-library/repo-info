## `clojure:temurin-17-lein-2.13.1-trixie`

```console
$ docker pull clojure@sha256:bba8e381acd1d45adcea3ad5dcc52d2ad7691ea57b2ee1c6255ba402924657d6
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
$ docker pull clojure@sha256:f42074d554bd84e0b15e28ce14416218855fee15af203c6d7aa3b654068810d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **218.9 MB (218944174 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c61fb50f4158c367178b607d045894f461d7fdf30b45dcc54eeecc3bb22b026b`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:12:21 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:12:21 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:12:21 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:12:21 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 20:12:21 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 20:12:21 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:13:44 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 20:13:44 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 20:13:44 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 20:13:45 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 20:13:46 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:13:46 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:13:46 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:133e21d3e00f3d2179ee10bc16a86f143abd8d09d42089b8b8542a3f01c80448`  
		Last Modified: Tue, 24 Nov 2026 03:40:25 GMT  
		Size: 49.4 MB (49409288 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d7605750ba155a0783d4ed562446d683a55110795fe0fd90fc4a1b173dd4957`  
		Last Modified: Mon, 30 Nov 2026 20:14:06 GMT  
		Size: 146.1 MB (146113424 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db4125df4c40ac0775107d748fbb7d1481eed0cd0962d75f7aca2ebe5885d81e`  
		Last Modified: Mon, 30 Nov 2026 20:14:03 GMT  
		Size: 18.9 MB (18905364 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6027e35f5166543de5211b7a71e6fb8336b62259c75c39b48217579da4f9356f`  
		Last Modified: Mon, 30 Nov 2026 20:14:02 GMT  
		Size: 4.5 MB (4515170 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7b7224fcaa8f3fb3078794b58878ab8b6568ee2016ee29568ed942e195b54a1`  
		Last Modified: Mon, 30 Nov 2026 20:14:02 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:7a12c97bb8074254289d15884175375ac261000dfba84312c428983da37b982a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3844011 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:02eabf47c3ba98627667bf2cf11aec3cde160fd399635ad5211fb4a011f49390`

```dockerfile
```

-	Layers:
	-	`sha256:fc5465698e7f6640027bd664282bbde21853b99977d78a5209d00ed13c9037b9`  
		Last Modified: Mon, 30 Nov 2026 20:14:02 GMT  
		Size: 3.8 MB (3825698 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9813ad12150aab97fb8d34cf11dbbcceec7379b2f604199019c16a376c1198d9`  
		Last Modified: Mon, 30 Nov 2026 20:14:02 GMT  
		Size: 18.3 KB (18313 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-lein-2.13.1-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:ff00788618be480dc4cf3d3672d3c7ab95b1614d0f2334e9621487a063498376
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **218.1 MB (218146630 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:781d35b8292b943855aef7ad07c5ba48cb6a68553e56fc45e915cdeb793a8729`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:06:21 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:06:21 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:06:21 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:06:21 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 20:06:21 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 20:06:21 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:07:44 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 20:07:44 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 20:07:44 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 20:07:46 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 20:07:46 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:07:46 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:07:46 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:6bf9dd8e528e8b59aba65241842ec43567ab9ff163d6d444bb4701ece0f11093`  
		Last Modified: Tue, 24 Nov 2026 03:40:31 GMT  
		Size: 49.8 MB (49770086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f5a8de36fac099a34ac2db858abe9badc938498c37b1e3ccdba01cbd470fa97`  
		Last Modified: Mon, 30 Nov 2026 20:08:07 GMT  
		Size: 145.0 MB (144994553 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0756bdce2b226da5e77850decbf766a1b97d1316e7757e18448db38a2a02d7d1`  
		Last Modified: Mon, 30 Nov 2026 20:08:05 GMT  
		Size: 18.9 MB (18865859 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bce26f85b128eaa4e98d5e9dd3e0ccde98a3f7a573292e7b177f85547581828e`  
		Last Modified: Mon, 30 Nov 2026 20:08:04 GMT  
		Size: 4.5 MB (4515203 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b411412acf245725a55c4e15e740c97e3312b178a8393dfe02064eba078cef10`  
		Last Modified: Mon, 30 Nov 2026 20:08:04 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:dc3c6407e78385353bd059f8b8c21bebbc5850a34f282616f4cc061eaadf663c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3844373 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2d0a13f7cfa72dc9cea6bc59c72fbbc2654f116dae468391582dd661653c850f`

```dockerfile
```

-	Layers:
	-	`sha256:3a9d67963e651ef14ba0b399445931e152f9ede2afa81482baa4851f10828f39`  
		Last Modified: Mon, 30 Nov 2026 20:08:04 GMT  
		Size: 3.8 MB (3825938 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c8765c3f7ab699e6ae23953b0291d2493f80e3f0d9f684786de4872243abc206`  
		Last Modified: Mon, 30 Nov 2026 20:08:04 GMT  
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
