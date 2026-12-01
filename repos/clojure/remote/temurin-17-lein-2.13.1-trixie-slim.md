## `clojure:temurin-17-lein-2.13.1-trixie-slim`

```console
$ docker pull clojure@sha256:cb6da0f0735065ef6e27e305c6d6efcf37cb4e08651b85f26a14f88c524273c9
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-17-lein-2.13.1-trixie-slim` - linux; amd64

```console
$ docker pull clojure@sha256:607e94fd1d6e663f5a2e9725e5b4eb6bbc231627741b6e494b524e47a127a4cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **197.2 MB (197224735 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b6774486e636d0bda0a545d56fb7f51a9ca8fbcd7197aeaf859287494dd1d18f`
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
# Mon, 30 Nov 2026 20:13:38 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 20:13:38 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 20:13:38 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 20:13:40 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 20:13:40 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:13:40 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:13:40 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:246fdf958d8b99bf5d78f37726def8cb5a75128f6f116d6f131f543cb60b6e0d`  
		Last Modified: Mon, 30 Nov 2026 20:14:00 GMT  
		Size: 146.1 MB (146113424 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25072a5120cc4befd5f8b02df3aaa7352ce4adcb0b3a65c5d390b76db76cb038`  
		Last Modified: Mon, 30 Nov 2026 20:13:58 GMT  
		Size: 16.8 MB (16752978 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c075bb82a468747d1698ae15ca58691a4cdcd6ca7cec7ade0305594f1ff54c0`  
		Last Modified: Mon, 30 Nov 2026 20:13:57 GMT  
		Size: 4.5 MB (4515222 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b57501043e1a32179e9ad390c7dca52a6aa86ea3616cb9ad666abd8ef1819aa`  
		Last Modified: Mon, 30 Nov 2026 20:13:57 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:ed67c87ad9e7e9260193bc5c19c589c3061a029819ead2c54f202a136355c576
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2390131 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3690de360ab14bb785d7a9c9f5a31b7605aff05134b25552eb65876e45d2feec`

```dockerfile
```

-	Layers:
	-	`sha256:8becc67f267bb6e38fc5eb755f148a537c388237b6892f7b456144c8949965f7`  
		Last Modified: Mon, 30 Nov 2026 20:13:57 GMT  
		Size: 2.4 MB (2371782 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:822fb122cc451e13e9af135f73d2648fad6f0678beefd71e3849fc6419cd9c4a`  
		Last Modified: Mon, 30 Nov 2026 20:13:57 GMT  
		Size: 18.3 KB (18349 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-lein-2.13.1-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:bb153b0a9113b6996e921868ff763529fec8ab3fbf43dc47ad99323bf93b33ac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **196.4 MB (196426623 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:258c0097b05467228effbe1810c116548fce324fcb95081e0a4617c79283ecac`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:06:39 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:06:39 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:06:39 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:06:39 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 20:06:39 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 20:06:39 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:08:00 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 20:08:00 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 20:08:00 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 20:08:02 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 20:08:02 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:08:02 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:08:02 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d919063084df8dda60f83d88a0d290e77e66c8aa4dd2ad2d4bce950bf4ad7c7`  
		Last Modified: Mon, 30 Nov 2026 20:08:22 GMT  
		Size: 145.0 MB (144994553 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c7c5159b4cc4ccc863f2d17d501c9b97ffbc661a43df5b98c8675b75a1036b52`  
		Last Modified: Mon, 30 Nov 2026 20:08:19 GMT  
		Size: 16.7 MB (16717890 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d2dbc457758d46a28b39a8de34e7522354337e23ecf4baf198afb6ed26497f9`  
		Last Modified: Mon, 30 Nov 2026 20:08:19 GMT  
		Size: 4.5 MB (4515216 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:040a518bfaef9087ff5b0045b6992b68a07f484d8c909be73a7dc8de055cf157`  
		Last Modified: Mon, 30 Nov 2026 20:08:18 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:05215d5578224e2e91979586402e9a4c4b633c8a3394b58e73d8327740371e15
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2389862 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:63fb833b191fd2013dd776b11da6555f9fb2a78bf374c50dae4b1fbd1b89ef2f`

```dockerfile
```

-	Layers:
	-	`sha256:6ecdd519d44a7e30ded5882c92bc266f093926e37774eec5c2774e6ce0da2868`  
		Last Modified: Mon, 30 Nov 2026 20:08:19 GMT  
		Size: 2.4 MB (2371392 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:276d359bdb62b728b92da921de5143bcdf4f7fc1831ec33eb25fc10b730bd1b3`  
		Last Modified: Mon, 30 Nov 2026 20:08:18 GMT  
		Size: 18.5 KB (18470 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-lein-2.13.1-trixie-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:9076aaea75c25494cffe915b84bca817950f257b619f5e08c79a1eff70035833
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **199.8 MB (199840830 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:62b086fdfe0bc17f86eb7375917a78fa9633d79ee045bed302ff13f65d8dfc56`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 21:07:12 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 21:07:12 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 21:07:12 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 21:07:12 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 21:07:12 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 21:07:13 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 21:09:56 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 21:09:56 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 21:09:56 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 21:10:01 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 21:10:01 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 21:10:01 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 21:10:01 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:63b590bd41c94ecb8a4890e83b8a2e999862d9c65e3ed11a6b79d7e0231a6874`  
		Last Modified: Mon, 30 Nov 2026 21:10:43 GMT  
		Size: 144.9 MB (144893055 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:04a0f9a75f3fb0ad3014d804789ff433932dd5b9d33dbc119c8f7de32ce7f8d7`  
		Last Modified: Mon, 30 Nov 2026 21:10:40 GMT  
		Size: 16.8 MB (16778976 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f32a331e7a09f216d5d219744c79f62cc6ab82cb464318f3ec0944aebfb181b`  
		Last Modified: Mon, 30 Nov 2026 21:10:40 GMT  
		Size: 4.5 MB (4515229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd8a9b7691a830ef0af029a654d78e07bed61ea6962e92701c7282511642d72f`  
		Last Modified: Mon, 30 Nov 2026 21:10:39 GMT  
		Size: 899.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:eec555e4fe88987858153ccd1fcafbd0b0bf3f6f2f30afcf0ae02e059f0df233
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2389909 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c652babb7e957b0ab0e1dffaed44e7339eaf2a2e587cfef3142c64d55fcc90b0`

```dockerfile
```

-	Layers:
	-	`sha256:53fdef064fb490d371eb106fc3c62072b7b29b9c030a5eea866f63d4c94b0d0d`  
		Last Modified: Mon, 30 Nov 2026 21:10:39 GMT  
		Size: 2.4 MB (2371516 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:650f71675356443e7e2e379f4b1f70030001ee95a8be73f9fefae678b497b046`  
		Last Modified: Mon, 30 Nov 2026 21:10:39 GMT  
		Size: 18.4 KB (18393 bytes)  
		MIME: application/vnd.in-toto+json
