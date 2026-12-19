## `clojure:temurin-17-lein-2.13.1-bookworm`

```console
$ docker pull clojure@sha256:7d18f5b48d3ecf24d34c0228ee6f98b9278249d810217c066849945317521b75
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-17-lein-2.13.1-bookworm` - linux; amd64

```console
$ docker pull clojure@sha256:65c5387054a19dc4141d5f2ab877d4e6bc7559b8c95c81fbe3f3a7538b245375
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.3 MB (219296637 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c10e335f8e6a9c73187fe150693362fcc144bea80cbb0b4e44f731a146d9e22e`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:13:44 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:13:44 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:13:44 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:13:44 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:13:44 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:13:44 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:14:49 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:14:49 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:14:49 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:14:51 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:14:51 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:14:51 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:14:51 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6cd6e6201811e2a7ba8fa3ab4b981fbe4cf42c33970ff047f559bf570a5377c2`  
		Last Modified: Sat, 19 Dec 2026 03:15:35 GMT  
		Size: 146.1 MB (146114255 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3011242e5fa2211f9ab79b7934fb6d025f955deb1bc5499a0b4cb5d733b56436`  
		Last Modified: Sat, 19 Dec 2026 03:15:32 GMT  
		Size: 20.1 MB (20132489 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3ebc8dac8838b0dbc968e670f836a37b1792ff4328d6a4e2ebf0d7231cab032`  
		Last Modified: Sat, 19 Dec 2026 03:15:32 GMT  
		Size: 4.5 MB (4515189 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:419b78780f6c74b5a5314270ed07a999fc62601d5539197fef8a7f5b8881ebe0`  
		Last Modified: Sat, 19 Dec 2026 03:15:31 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-lein-2.13.1-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:f8c45e2eb470ece820a9eb550220093f5d2a09ee0aa721655d5b717c08e4016f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4337344 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:609b0dee50044f4dcfa90bd2231dc80e591619390c26820caf86286759234767`

```dockerfile
```

-	Layers:
	-	`sha256:1c9dea3fbab8c4e6bf9f7b888bc09b5daf9f1abdb0f87b7b1c479ca5e891b953`  
		Last Modified: Sat, 19 Dec 2026 03:15:32 GMT  
		Size: 4.3 MB (4319010 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:877f11a0286a75f3e94c40c39f7a6be6f9a802a0298cb2f0376dea61c60f7df8`  
		Last Modified: Sat, 19 Dec 2026 03:15:32 GMT  
		Size: 18.3 KB (18334 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-lein-2.13.1-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:76ea294c6aa0b2bfef702cd191b1db8fbccd0e02cfec6c108df33382b085edf0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **217.9 MB (217908790 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:df08f5aea0057e123c6840e76ea300a7d819b31d9ce8d5b4588373317ac273ad`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:22:36 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:22:36 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:22:36 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:22:36 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:22:36 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:22:36 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:23:43 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:23:43 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:23:43 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:23:45 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:23:45 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:23:45 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:23:45 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d21f6b47c5038d0483baab9aaacf502423fbee8dbb3dfb5c8285ee5a8daffacb`  
		Last Modified: Sat, 19 Dec 2026 03:24:33 GMT  
		Size: 145.0 MB (144994588 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6151450900c11567eaaf5960c256515775f7f8125ef689bd54476c63ab8adcf9`  
		Last Modified: Sat, 19 Dec 2026 03:24:30 GMT  
		Size: 20.0 MB (19966746 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c2101c564e57bca3e75c419fbba0ad4594c3a021cec4b6da286b2683c6b66b8a`  
		Last Modified: Sat, 19 Dec 2026 03:24:30 GMT  
		Size: 4.5 MB (4515191 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:048ca2f9d25221513e2086733e37e6676b5bcf5b8a12ee96b5f6c6d9f11ead6b`  
		Last Modified: Sat, 19 Dec 2026 03:24:30 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-lein-2.13.1-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:cc3d9ec4dbf096bb41eaa64d2d07962b3a23a08492c941c681798656517cb7ea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4337079 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f67659d2d9d1b8bea505dd063cb7d45bd73e671cfd4e5f1af565e6ec997b92e3`

```dockerfile
```

-	Layers:
	-	`sha256:4cbfe458d5e5e1bc32958bf8a7bb7c490ca4940efaa1bc12f59c608d898ab9b9`  
		Last Modified: Sat, 19 Dec 2026 03:24:30 GMT  
		Size: 4.3 MB (4318625 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fb460c0b613ac9ae9315c22343d3a7b2195cc326c9af03011ff9f52116a8c1b1`  
		Last Modified: Sat, 19 Dec 2026 03:24:30 GMT  
		Size: 18.5 KB (18454 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-lein-2.13.1-bookworm` - linux; ppc64le

```console
$ docker pull clojure@sha256:f476c864fa10c607a13bb8c1a8ab50c324a831b4d6b54564a8e8bff19a4078ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **222.1 MB (222132148 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5d79839fe9f7780fbbd55a936a480e97452e7631105e919e511510f4e212f887`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 10:17:53 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:17:53 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:17:53 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:17:53 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 10:17:53 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 10:17:53 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 10:20:10 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 10:20:10 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 10:20:10 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 10:20:14 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 10:20:15 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 10:20:15 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 10:20:15 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:3ca6c6372adfd8daad98d5b6cc189a99f9807303b30f3e05015b6e191c16b9ad`  
		Last Modified: Sat, 19 Dec 2026 01:15:23 GMT  
		Size: 52.4 MB (52366796 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56dbed5f0f627b3cd928a1718a87373e57fcd0fc86817d45b5a112e7f874d132`  
		Last Modified: Sat, 19 Dec 2026 10:21:49 GMT  
		Size: 144.9 MB (144893034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:140665f204c679d5899d04ccc0b3007232f37cea104b313e51988fb42923da4a`  
		Last Modified: Sat, 19 Dec 2026 10:21:46 GMT  
		Size: 20.4 MB (20356170 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8af2f8a32f20b41ea49120696db7d62d87a9157203d16de72e7c4eda844fb480`  
		Last Modified: Sat, 19 Dec 2026 10:21:46 GMT  
		Size: 4.5 MB (4515220 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd352e78b9b6910be7e79bddb5b2ad2a3e7cfb7cfac73b769942a8d3bb8d9a67`  
		Last Modified: Sat, 19 Dec 2026 10:21:45 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-lein-2.13.1-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:85380756fa4636d5759fa8bcebdf8c1c9bc89024e3804b8fa96b161555460cdc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4338183 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ca3a1c3e97805faa312d14ee7c9f81063d7767e2ee45ed76cc500d30316d9e8b`

```dockerfile
```

-	Layers:
	-	`sha256:0b41ac25537c04ecdff0e38e6560854590190b626deffe03b944f4fe806d2edb`  
		Last Modified: Sat, 19 Dec 2026 10:21:46 GMT  
		Size: 4.3 MB (4319805 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f176b5a329c2dc636876d01cd9a1c82c67b0290356ac0f7cefbc9451233e1158`  
		Last Modified: Sat, 19 Dec 2026 10:21:45 GMT  
		Size: 18.4 KB (18378 bytes)  
		MIME: application/vnd.in-toto+json
