## `clojure:temurin-17-lein-2.13.1-bookworm`

```console
$ docker pull clojure@sha256:30c489b6153c9d239fef09da83eeefda71391093a322eccac145a483ed7de664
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
$ docker pull clojure@sha256:f11b6d3d81241b2fe497ad0eb2254cad01a6a9efe62778d908b8f261a1bd8234
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **222.1 MB (222133701 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:57607057794f26b5023d259ff9f90b954691d55a7c99e8717d9401a7ccbe6e9f`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 08:05:27 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 08:05:27 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 08:05:27 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 08:05:27 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 08:05:27 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 08:05:28 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 08:07:44 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 08:07:44 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 08:07:44 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 08:07:47 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 08:07:48 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 08:07:48 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 08:07:48 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:936a6a1e0c40eccb1f23047919ed843c0c969e4e372431764e94fd25b358e9c4`  
		Last Modified: Tue, 24 Nov 2026 03:39:19 GMT  
		Size: 52.4 MB (52368504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab9faf326baa0b75e714ccd8fddf6ea2dda67789ae545ecf7f746a2968bd0b88`  
		Last Modified: Wed, 02 Dec 2026 08:08:28 GMT  
		Size: 144.9 MB (144893060 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:297437c2550df683674af00139aa805075b7a244db66318a89e452831ab5883a`  
		Last Modified: Wed, 02 Dec 2026 08:08:25 GMT  
		Size: 20.4 MB (20356006 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55b459f83a815f250ac3ca93c07b334b48ebeca86ab376dab3e10aacb2a1f311`  
		Last Modified: Wed, 02 Dec 2026 08:08:25 GMT  
		Size: 4.5 MB (4515201 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d40b4b53f03d9885c86ba2a4ba3f9efe91789547538efdb73d0cb5b28ee5962`  
		Last Modified: Wed, 02 Dec 2026 08:08:24 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-lein-2.13.1-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:6d049cc25b31c28a621ea0d8d26fca00bd7e7f6f2f1a7f3471ab5c9ffeca422e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4306995 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ec107589c815d37ae38ee7addc880fca3c6cc5757db089d1c9d5e1a50f99b186`

```dockerfile
```

-	Layers:
	-	`sha256:89106f9dd53e1875525c992f679f53c5d4d9d9a584fe17f9c4ef833d26834c85`  
		Last Modified: Wed, 02 Dec 2026 08:08:25 GMT  
		Size: 4.3 MB (4288619 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a61703d5242b3b19d902a58e3c09546c47490464e7100b34f8bf432322cdbe96`  
		Last Modified: Wed, 02 Dec 2026 08:08:24 GMT  
		Size: 18.4 KB (18376 bytes)  
		MIME: application/vnd.in-toto+json
