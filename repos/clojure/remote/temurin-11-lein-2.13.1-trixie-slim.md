## `clojure:temurin-11-lein-2.13.1-trixie-slim`

```console
$ docker pull clojure@sha256:c0ffb6872a817733eaeb1002fd85c4cd40b1f6bbd2a064a965369ae83e2c2a4c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-11-lein-2.13.1-trixie-slim` - linux; amd64

```console
$ docker pull clojure@sha256:fc4847608f33d1399fca8f611959ee3e06415f055f6b8f84b0cfec6476b480b2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **197.1 MB (197056021 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b8aa5dd50a5fe3b9359896d6f11cec97250e3b73ae2b47f528f40d9cb417e2a2`
-	Default Command: `["lein","repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:17:51 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:17:51 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:17:51 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:17:51 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 06:17:51 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 06:30:54 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:32:08 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 06:32:08 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 06:32:08 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 06:32:10 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 06:32:10 GMT
CMD ["lein" "repl"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d9e7d7c66719471c0d685e00f46a9561953decd988c87dfa91f9f0ed9e5c526`  
		Last Modified: Wed, 02 Dec 2026 06:18:35 GMT  
		Size: 145.9 MB (145945809 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54db67439280e8cadd9c0fff1e8c7e0a44603aadc59df2759baf36bd6fc3afac`  
		Last Modified: Wed, 02 Dec 2026 06:32:21 GMT  
		Size: 16.8 MB (16752790 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0d9bd771813e6224c358d890b0009ad5e4bdf55858be8c8e4230e483d1f0d3b`  
		Last Modified: Wed, 02 Dec 2026 06:32:20 GMT  
		Size: 4.5 MB (4515208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:fb237edf1cbf2debbb90af2bfeea10e07bc0a46b1a9c9543b82106c01cbe1785
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2406703 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c3709c207688fe73f620715adce6a109d44fc054adf0d7ae941ffeddbb214786`

```dockerfile
```

-	Layers:
	-	`sha256:3eb6b2858cc44caa6ec4fbb30025992a03addc11867319cacf3916313f2844f8`  
		Last Modified: Wed, 02 Dec 2026 06:32:20 GMT  
		Size: 2.4 MB (2391298 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f9ce7d7cbff48c884a95a7ba52431806e8bc0c499a2d003ec8a8c3728eae738c`  
		Last Modified: Wed, 02 Dec 2026 06:32:20 GMT  
		Size: 15.4 KB (15405 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-lein-2.13.1-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:d03dfa5c6fefecb62beb22fe466a7a3128c04d294ae6083afff2d47a0404d03f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.1 MB (194095441 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7afa390fa18abf4847038abdcb429d628722c29a2a32eab1498a2d31c610bf67`
-	Default Command: `["lein","repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:31:14 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:31:14 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:31:14 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:31:14 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 06:31:14 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 06:31:14 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:32:31 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 06:32:31 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 06:32:31 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 06:32:33 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 06:32:33 GMT
CMD ["lein" "repl"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9610c32f7c51c2d016ef00167470c0f16f464aa90c70bf596e7ee6f3a28fdc51`  
		Last Modified: Wed, 02 Dec 2026 06:32:55 GMT  
		Size: 142.7 MB (142664257 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cab57c475d68d2687cae18d6d06ae6df6ffca609072184047bfc7dd227ddab04`  
		Last Modified: Wed, 02 Dec 2026 06:32:52 GMT  
		Size: 16.7 MB (16717898 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3162277d6aeb0ba9299bfc54f80b4c9241ebb7c5599e0fc43cf7956ffdfe28f7`  
		Last Modified: Wed, 02 Dec 2026 06:32:52 GMT  
		Size: 4.5 MB (4515220 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:eeb4c852fba1962e61861b80addd6cde1aceb467e64c31789344216794141403
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2408006 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3874644c1c2d7bcb217665f04d5a4829246691b0bcd2e70de99651932e28b848`

```dockerfile
```

-	Layers:
	-	`sha256:5861d79b43beced72d05aa5b8cc57b49b7b74c0ff81618282243ec3974dfc38d`  
		Last Modified: Wed, 02 Dec 2026 06:32:52 GMT  
		Size: 2.4 MB (2391526 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fd2715a495faa5c9e2ee759b8ec12bf32a013238663985f9079384c6b3ca3a2b`  
		Last Modified: Wed, 02 Dec 2026 06:32:52 GMT  
		Size: 16.5 KB (16480 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-lein-2.13.1-trixie-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:d9c0b1c019660a2a260a72d2b4d0e5b302d527af475bcbfa33ffe334c7d3e712
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **187.3 MB (187262961 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:52976d0e040a02c7910e543c8f175c700f58a3134b60cc4dbb8c02f6d80f1666`
-	Default Command: `["lein","repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 07:59:30 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 07:59:30 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 07:59:30 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 07:59:30 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 07:59:30 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 07:59:30 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 08:02:13 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 08:02:13 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 08:02:13 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 08:02:17 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 08:02:17 GMT
CMD ["lein" "repl"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b19eaac82258749795d4d9c12523fd02a93dc53aa4a844f947244b082858b4b`  
		Last Modified: Wed, 02 Dec 2026 08:02:52 GMT  
		Size: 132.3 MB (132316738 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f033cfacdf6ed931971dff5f0eadaa66665fd4d003ec7686cd4329e02be81c62`  
		Last Modified: Wed, 02 Dec 2026 08:02:49 GMT  
		Size: 16.8 MB (16778328 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4aea81f4e3146f1febb45039d7a635707faae0711870a64b96c5cc9b1d3307ac`  
		Last Modified: Wed, 02 Dec 2026 08:02:49 GMT  
		Size: 4.5 MB (4515224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:e22336d69d3f531d48ebaa6bc0878f8cdce58fb67c61aa6d636d0c879c024ce1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2406821 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ed98ab66d3f53cad2a37e1124173e99affb7c929c40dbd7042a824739053a93`

```dockerfile
```

-	Layers:
	-	`sha256:d5d03cc1b26acb04bcdb91f2353c68f2e9f47d9cc7a2209fde12be192d2456d2`  
		Last Modified: Wed, 02 Dec 2026 08:02:49 GMT  
		Size: 2.4 MB (2390417 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:56b85b64cad4f94fed864b4be53ba07df0bd87fcfdb6a1d30aef367c8780afc2`  
		Last Modified: Wed, 02 Dec 2026 08:02:49 GMT  
		Size: 16.4 KB (16404 bytes)  
		MIME: application/vnd.in-toto+json
