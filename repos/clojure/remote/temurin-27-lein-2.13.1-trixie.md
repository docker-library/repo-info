## `clojure:temurin-27-lein-2.13.1-trixie`

```console
$ docker pull clojure@sha256:af8981e8461977b1444678af6d49c24626d879b06c247c3894955fcd7dd1cca3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-27-lein-2.13.1-trixie` - linux; amd64

```console
$ docker pull clojure@sha256:62df5420a055b7e48d977f5ac721affabd3e9b1653ba7003130e18ae32dd45e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **166.5 MB (166480944 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6f93a431c64d0997b4aed7aa9aad2596f68230bd526ba05b5bc76e7ed246205e`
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
# Wed, 02 Dec 2026 06:37:11 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 06:37:11 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 06:37:11 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 06:37:12 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 06:37:12 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:37:12 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:37:12 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:133e21d3e00f3d2179ee10bc16a86f143abd8d09d42089b8b8542a3f01c80448`  
		Last Modified: Tue, 24 Nov 2026 03:40:25 GMT  
		Size: 49.4 MB (49409288 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0054f6a990c299b894d5d3691c57856e11fe62489c395cdc6d91bf1c44565f9`  
		Last Modified: Wed, 02 Dec 2026 06:37:31 GMT  
		Size: 93.6 MB (93649645 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aba65552beb39e235fe7a602e49d965630b74e21e44ddafe35fd98284b115582`  
		Last Modified: Wed, 02 Dec 2026 06:37:29 GMT  
		Size: 18.9 MB (18905891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8ee5475e08984777fb860468c7ebaf3345b55912be2cc3586bde470f80c3410`  
		Last Modified: Wed, 02 Dec 2026 06:37:29 GMT  
		Size: 4.5 MB (4515192 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c9f3857f5a4df985b31488dc6c6c2898345b49d9a8831d4dd6c350abd2f8241`  
		Last Modified: Wed, 02 Dec 2026 06:37:28 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:74863e0827d7be5674d0fcb19b44cf4a5a3f2af674426b71c388dda6bd5b1bb5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3807651 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9de1f46a6f18be93c736006e24f5c867e2f64606050ce979d93254e4d5da73d2`

```dockerfile
```

-	Layers:
	-	`sha256:c7bc0962ef359c84772f9278c155ec886c5b028f1d001e3b0cb1bb9771603ed9`  
		Last Modified: Wed, 02 Dec 2026 06:37:29 GMT  
		Size: 3.8 MB (3789344 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6be5528dfcc4b3e1b80f2e375dce371a8de5c695ca4af55276987f43ea91f248`  
		Last Modified: Wed, 02 Dec 2026 06:37:28 GMT  
		Size: 18.3 KB (18307 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-lein-2.13.1-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:1a37ba8f363f47a2e0148a63954e85c4531ca768247017f4cfb8a7f48ce754fa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **165.8 MB (165815142 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a657af6cbd1b363c28646902a40969e38c2b3abd4216d0ca5058c913804d48a3`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:36:26 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:36:26 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:36:26 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:36:26 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 06:36:26 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 06:36:26 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:37:45 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 06:37:45 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 06:37:45 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 06:37:47 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 06:37:47 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:37:47 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:37:47 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:6bf9dd8e528e8b59aba65241842ec43567ab9ff163d6d444bb4701ece0f11093`  
		Last Modified: Tue, 24 Nov 2026 03:40:31 GMT  
		Size: 49.8 MB (49770086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f1cdce291a497d45869587520ec1fd2be38352436c69bc8153773779d35f5cd`  
		Last Modified: Wed, 02 Dec 2026 06:38:07 GMT  
		Size: 92.7 MB (92662935 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a0b6d7e6e87104c74d4d462946a0ca22ba4d38f3e3114c018aae2bbbe106d67`  
		Last Modified: Wed, 02 Dec 2026 06:38:05 GMT  
		Size: 18.9 MB (18865982 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fbc5dc5961840ebe45004fa0fd38be952e0ddda31f39e2a7e8adbc792e38586c`  
		Last Modified: Wed, 02 Dec 2026 06:38:05 GMT  
		Size: 4.5 MB (4515209 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f640e969043fbee582738e3e58c08c14b8fda895f365af61975f682580ac8c76`  
		Last Modified: Wed, 02 Dec 2026 06:38:04 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:01d10e085d10d1e3e416283a4fc34dcc552f982ca8d6edf571c635bf57d8da8b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3808009 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:757ae43bd6ebc8572ffb94ba67a1e07ccfce00998d660ce00f1985f437e50e29`

```dockerfile
```

-	Layers:
	-	`sha256:0455add12e9c0b17d3c02bf93a199dec8ae86e91b67b29d1b7c26db978216d1a`  
		Last Modified: Wed, 02 Dec 2026 06:38:05 GMT  
		Size: 3.8 MB (3789581 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fe66dfffd07fa8b394276a44e3ef3d5a64ab7541e5efbd56ca613e3d4b61ec92`  
		Last Modified: Wed, 02 Dec 2026 06:38:04 GMT  
		Size: 18.4 KB (18428 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-lein-2.13.1-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:6bf29328967fc7f39144d5afc39f2e0a5e23fc9a8df09fb5af6d6cd839624d1d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **168.6 MB (168629748 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ea21e466670824f523da0d88fad8fc90f977c18944aa27566ecdf9bfdce158f`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 23:31:25 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 23:31:25 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 23:31:25 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 23:31:25 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 23:31:25 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 23:31:25 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 23:34:08 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 23:34:08 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 23:34:08 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 23:34:13 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 23:34:13 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 23:34:13 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 23:34:13 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:093f53d0e9f641810a7485217f02bd22f1e2ef53f6967daec0ea023f2413dcba`  
		Last Modified: Tue, 24 Nov 2026 03:42:43 GMT  
		Size: 53.2 MB (53229845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3dfaab97c45e6b54ea8a6415a22441f6782f5797f8416668d929d413ec35c16`  
		Last Modified: Mon, 30 Nov 2026 23:34:51 GMT  
		Size: 91.9 MB (91933321 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d04e70ee9dc147405f1565d2942ccf5f71ba3055090f0c1751fd9cd86143ad2`  
		Last Modified: Mon, 30 Nov 2026 23:34:49 GMT  
		Size: 19.0 MB (18950441 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffd9fd0ae940bbf1b27bb69e68214f4c93a234eb4a2da64a840b28fab6150779`  
		Last Modified: Mon, 30 Nov 2026 23:34:48 GMT  
		Size: 4.5 MB (4515213 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:043d8a2ddec5d0123cab2bb0f2c006c019a1e55d17fe4fcc0e28a9018cf0ceba`  
		Last Modified: Mon, 30 Nov 2026 23:34:48 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-lein-2.13.1-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:9e2286ac828edb899be4b54076c44ab8002cbafe9fea5ac3ff6f570a5f972b7c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3790765 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:671c42c931251518ab245b634e76d872d617fa29a1cf10c3d33e3e3ed4594411`

```dockerfile
```

-	Layers:
	-	`sha256:5615633df501a7eea08a9df501ea401eee15454e1fddecbfc4d0ef5a79c12d4f`  
		Last Modified: Mon, 30 Nov 2026 23:34:48 GMT  
		Size: 3.8 MB (3772415 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fbdb822f2db5903540edea7495b2d7232176258722b7017533f9d26bef708cd1`  
		Last Modified: Mon, 30 Nov 2026 23:34:47 GMT  
		Size: 18.4 KB (18350 bytes)  
		MIME: application/vnd.in-toto+json
