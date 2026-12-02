## `clojure:temurin-27-lein-2.13.1-bookworm-slim`

```console
$ docker pull clojure@sha256:c8c08ef614cfcc48bb2e6e616368f9064fb84549ce7b18d64cbe1d64847374fe
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-27-lein-2.13.1-bookworm-slim` - linux; amd64

```console
$ docker pull clojure@sha256:92e70932d8935cb750bafb86d26b42a6b18ebd73bff3bd6e94979992145f1716
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **144.5 MB (144499203 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf40217874b30811914b95a540783ac4bf352a3f365dd643233bd96d1bcf5cd8`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:35:39 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:35:39 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:35:39 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:35:39 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 06:35:39 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 06:35:39 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:36:48 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 06:36:48 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 06:36:48 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 06:36:50 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 06:36:50 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:36:50 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:36:50 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03bc015b0c44eb691084a054c2f04363802dddab49aafe81cfddcd38d731ddc9`  
		Last Modified: Wed, 02 Dec 2026 06:37:14 GMT  
		Size: 93.6 MB (93649645 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d8cae6f490462d090375ed73bc823ece349bbdd2b559af343b5ab0b66d6ec8f8`  
		Last Modified: Wed, 02 Dec 2026 06:37:12 GMT  
		Size: 18.1 MB (18085446 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64526cd7ccc9427c24ba95ccd959c535a9fae90f86c3902dee0c89422cdabf4e`  
		Last Modified: Wed, 02 Dec 2026 06:37:12 GMT  
		Size: 4.5 MB (4515223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e0e3d92b9d428cd4c07c0ab3ed207e41da62b5199707ab41079aa873d252ade6`  
		Last Modified: Wed, 02 Dec 2026 06:37:11 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-lein-2.13.1-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:e31f2ed4ff779234fe8068f8ff40a680da6241b4c339709a93f63c32750bb25e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 MB (2718331 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c4752b60cb49af2b4f0ecf85035850f06bc1f1eaf2af1eaa47cbdfaaaa836ab`

```dockerfile
```

-	Layers:
	-	`sha256:c258dd8f87002189ea0314bc28af32b6ece92f2f77a44a880d57b8f0742aa756`  
		Last Modified: Wed, 02 Dec 2026 06:37:11 GMT  
		Size: 2.7 MB (2699969 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b4bcb1cbe2afca3e7f51c6e88a60d336627dd4b8f1892d3552c9f2b6fb2931e5`  
		Last Modified: Wed, 02 Dec 2026 06:37:11 GMT  
		Size: 18.4 KB (18362 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-lein-2.13.1-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:9579f69503352a876921e52b478835146e5ae6187af5e9acdf31cd8607893e56
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **143.2 MB (143239377 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e759fa6fcdef4f5aed4b6721f1d35091f400b65fe2efa6ddacc02f9a0c4e9553`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:36:14 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:36:14 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:36:14 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:36:14 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 06:36:14 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 06:36:14 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:37:25 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 06:37:25 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 06:37:25 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 06:37:26 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 06:37:26 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:37:26 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:37:26 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c09b4b80754124048c4ec5faf7da552cf9d5ad4b063c02b499afa2978e3a8061`  
		Last Modified: Wed, 02 Dec 2026 06:37:46 GMT  
		Size: 92.7 MB (92662996 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:809ffc710068a99f0e32c3e647bcd68388e01d27ad7df8311424c31391b433e9`  
		Last Modified: Wed, 02 Dec 2026 06:37:44 GMT  
		Size: 17.9 MB (17915967 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d93b15b4e5fc090abbfe8df6fb6a8e3f0e77cff37e8999aef154b44240ef179`  
		Last Modified: Wed, 02 Dec 2026 06:37:44 GMT  
		Size: 4.5 MB (4515180 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42a742b32fc2fbce6cb95d61acb8994f0d90d7812438b75e56d4b392a213f788`  
		Last Modified: Wed, 02 Dec 2026 06:37:44 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-lein-2.13.1-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:4c9572bc47de104a8517d99f3a32af7443163bfecb1ee5ce570313919a15ea16
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 MB (2718064 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:16871500e359cb8127ba87336555618ab6a6741d8d85f1e4b1891fa31497dcc8`

```dockerfile
```

-	Layers:
	-	`sha256:da58cd5b411fd0b7e223a9e928721e66372664384f1536c28a2269f2378b547d`  
		Last Modified: Wed, 02 Dec 2026 06:37:44 GMT  
		Size: 2.7 MB (2699581 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a73df2b2dd3a24840fc0fbe9ee18f501ad37b0c5a6cb4ac473b09e96fad88d1b`  
		Last Modified: Wed, 02 Dec 2026 06:37:43 GMT  
		Size: 18.5 KB (18483 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-lein-2.13.1-bookworm-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:5eaf82792be9ce973f49bf6bdcc80daad24b0917ed9a9f9881c3cd0fa4fe2d0c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **146.8 MB (146822443 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:16cfbf17f13c99d856c592bc72dad6e80e72b71736fffa8f03bb60953e0b3865`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 23:24:33 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 23:24:33 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 23:24:33 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 23:24:33 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 23:24:33 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 23:24:33 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 23:26:50 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 23:26:50 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 23:26:50 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 23:26:53 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 23:26:54 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 23:26:54 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 23:26:54 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:a6a60ee161e1a240cbcc7442cf284ad6d493b1dd2b14668095ddc44fbce029cc`  
		Last Modified: Tue, 24 Nov 2026 03:39:18 GMT  
		Size: 32.1 MB (32093504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84ada467e15cfebf01bdaba8cddd0a4b267eefadbe3fcbec0e179b4711d3dea1`  
		Last Modified: Mon, 30 Nov 2026 23:27:30 GMT  
		Size: 91.9 MB (91933301 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:629e1ef3383ba500faa22b233f685cc66b08c4d62b5e8105acaa61772d87aab5`  
		Last Modified: Mon, 30 Nov 2026 23:27:28 GMT  
		Size: 18.3 MB (18279493 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffaffbc631c847046ffa7faf8800552539377fabc2812a1a52f69b960780b133`  
		Last Modified: Mon, 30 Nov 2026 23:27:27 GMT  
		Size: 4.5 MB (4515217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a11d47ca293b2e615021e3a49c6c9a283cd957cb2df7437628d518b78e161b56`  
		Last Modified: Mon, 30 Nov 2026 23:27:27 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-lein-2.13.1-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:c1807e4ea8e4fa8b109613e08be38b591bb9e8a2984e3d7b2389917845f92f14
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 MB (2702283 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5e75a0d06311beab59f273ca50a9978943b97f49f5dffa809007eedb8f2731e`

```dockerfile
```

-	Layers:
	-	`sha256:b918e107849374d3f71edca8607151898c16a2c19b2d2aea3e16421a3972af88`  
		Last Modified: Wed, 02 Dec 2026 08:34:18 GMT  
		Size: 2.7 MB (2683877 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d5eb88735036fd64e087e7b5753c5e0b2dda35bf8583e0a7e2c109f1c585cdc0`  
		Last Modified: Wed, 02 Dec 2026 08:34:18 GMT  
		Size: 18.4 KB (18406 bytes)  
		MIME: application/vnd.in-toto+json
