## `clojure:temurin-17-lein-2.13.1-trixie-slim`

```console
$ docker pull clojure@sha256:b19d9c881cbd1f59331daf2a8e7344fae3e47d1ab1a20b3d8b9dd049e68beb38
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
$ docker pull clojure@sha256:2d786e7506040808b4839532e0c0e00340c413340b56bfa08e4ef4803ebb4f6e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **197.2 MB (197225446 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:df7b79b19a3be1a9d288b34ae0b791a5d70c14cb9d1506dab00952a521d54a1f`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:32:13 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:32:13 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:32:13 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:32:13 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 06:32:13 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 06:32:13 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:33:27 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 06:33:27 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 06:33:27 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 06:33:29 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 06:33:29 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:33:29 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:33:29 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c87adac4ddfcb8bf8426935f3314487f014291a12be19fcd48b821bc724f3b82`  
		Last Modified: Wed, 02 Dec 2026 06:33:50 GMT  
		Size: 146.1 MB (146114254 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc0e358731d8f93859b0b128e01d21dc115f506da1d053adb675958eaef137c5`  
		Last Modified: Wed, 02 Dec 2026 06:33:48 GMT  
		Size: 16.8 MB (16752876 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:607f1b623e1d4293a4795a04565b8b79ff0def556160ec0c3c4de2f66fe78964`  
		Last Modified: Wed, 02 Dec 2026 06:33:47 GMT  
		Size: 4.5 MB (4515207 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f587c3504d977b397d845b78d970cce2c57a4b02b58116af9226d8d2d6e88c91`  
		Last Modified: Wed, 02 Dec 2026 06:33:47 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:e808766914fe1db0d69e74f7e2c967b7619e74189796ecb229218c4b70b6cae8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2390131 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2b554d72fb17e0bf8d5f3690cbdb5d0f1db7d2db2214349def1e12ee4cd45033`

```dockerfile
```

-	Layers:
	-	`sha256:8526930e64a87af4e83c274fa8de482e04db94ec04f7df9277c53c0fe570c666`  
		Last Modified: Wed, 02 Dec 2026 06:33:47 GMT  
		Size: 2.4 MB (2371782 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:842966d243a6bb3a1966b73621d67c954592c00e659da610f30b593369370ebf`  
		Last Modified: Wed, 02 Dec 2026 06:33:47 GMT  
		Size: 18.3 KB (18349 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-lein-2.13.1-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:efb5b28111164485856a136a1009dffb32562d29d7edc8cda4b1f5bb36be586b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **196.4 MB (196426568 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:467d11afb063bf926b13dadd5645ce082b4ec0a94632247a8f335416e4d05724`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:32:34 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:32:34 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:32:34 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:32:34 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 06:32:34 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 06:32:34 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:33:49 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 06:33:49 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 06:33:49 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 06:33:51 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 06:33:51 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:33:51 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:33:51 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:154668588770d9a3e21c27c6581447021edceaa828498a5fcf2e9216bd97b904`  
		Last Modified: Wed, 02 Dec 2026 06:34:11 GMT  
		Size: 145.0 MB (144994557 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de3400e0c52116cf4e0808cf4af72cfd13ef0141ffecb13865afb9d48fa3bf0f`  
		Last Modified: Wed, 02 Dec 2026 06:34:08 GMT  
		Size: 16.7 MB (16717834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d84d59e0e5827ee8263131b9126818c66376b5ec92fc427a5158064c46102c2c`  
		Last Modified: Wed, 02 Dec 2026 06:34:08 GMT  
		Size: 4.5 MB (4515215 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b110f7da7ac3407196105ff5ef0f8fe4885eb1d02599821abfbccc69ba77999b`  
		Last Modified: Wed, 02 Dec 2026 06:34:07 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:2820746875ecc7dae0aecda95860a7dd326f083302377a30e5f11e679d33e203
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2389860 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:accdc8f09a9dea658de5a8637ee750e96c710d01433e43c4d45363cbc2bd767d`

```dockerfile
```

-	Layers:
	-	`sha256:16f417f03c0279059e9532ceede3a59cb11b2174fd8aa5cdd0536736aa5225c6`  
		Last Modified: Wed, 02 Dec 2026 06:34:08 GMT  
		Size: 2.4 MB (2371392 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fb884af05ca750f52e142abd250724bca2524663189829659af72e9a2d414c1b`  
		Last Modified: Wed, 02 Dec 2026 06:34:07 GMT  
		Size: 18.5 KB (18468 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-lein-2.13.1-trixie-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:89b6fb968f71e0cdf230a1ec56b6f5d4a33bf1e4054aa5eccf83af2f848b9988
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **199.8 MB (199840333 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9f8cb91cb09d661c6b07a6712e721db1904a6ce8ba5daff7ade7933026bab7b2`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 08:11:24 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 08:11:24 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 08:11:24 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 08:11:24 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 08:11:24 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 08:11:24 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 08:14:11 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 08:14:11 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 08:14:11 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 08:14:15 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 08:14:16 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 08:14:16 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 08:14:16 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfd9e512cbac89139b40af12c2a5e0d553287b270deb27df0f1b9c8b146fd633`  
		Last Modified: Wed, 02 Dec 2026 08:15:00 GMT  
		Size: 144.9 MB (144893073 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f9c58f122196747be7942b19ca20a7180873b6f44815fab80f1a1173dc92051`  
		Last Modified: Wed, 02 Dec 2026 08:14:56 GMT  
		Size: 16.8 MB (16778495 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0abe5ceb20b95c00dca866197cd78cd703aee964640dd85006eb695841393ec1`  
		Last Modified: Wed, 02 Dec 2026 08:14:56 GMT  
		Size: 4.5 MB (4515199 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f402ca943fbbcba31cda343c2e7de6e89a3a9be23de082a97be2dc8f24ad4a13`  
		Last Modified: Wed, 02 Dec 2026 08:14:56 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:358b65915b979655c677eee700df91c30ec3b840af01ae3a0cf3bba40f46db79
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2389909 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8390951ebd37de95f1520863d7ce045a2f25fc959e1ba7469956e48ba3911a59`

```dockerfile
```

-	Layers:
	-	`sha256:7a5df420974bbebb6acb3375d57cb8709c3fff8afa54f18a875d068446ce4aa9`  
		Last Modified: Wed, 02 Dec 2026 08:14:56 GMT  
		Size: 2.4 MB (2371516 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b007428dc050e02d37d0ec5c61351167ee922cf814d2291fbbeebb3898ffbc60`  
		Last Modified: Wed, 02 Dec 2026 08:14:55 GMT  
		Size: 18.4 KB (18393 bytes)  
		MIME: application/vnd.in-toto+json
