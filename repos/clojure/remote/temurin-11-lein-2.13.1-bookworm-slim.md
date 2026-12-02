## `clojure:temurin-11-lein-2.13.1-bookworm-slim`

```console
$ docker pull clojure@sha256:6c8696f29dd468a1ddaf0b22cec0d840aafa888ed533ee11866f98e1e2d852e7
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-11-lein-2.13.1-bookworm-slim` - linux; amd64

```console
$ docker pull clojure@sha256:c1b5d36d4fde0995220e80117bdf748b70ca7fc168bfe4cfd1dd532b28440fc8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **196.8 MB (196794322 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fba69e29f50e41320fd71553f44ab4f16285aecfd1517677a356436a8ae3d740`
-	Default Command: `["lein","repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:30:41 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:30:41 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:30:41 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:30:41 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 06:30:41 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 06:30:41 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:31:48 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 06:31:48 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 06:31:48 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 06:31:50 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 06:31:50 GMT
CMD ["lein" "repl"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ff6f39d1060979af204dd4a957f8f1e6f71515a52c2fb658bd6129aa4a6c76b`  
		Last Modified: Wed, 02 Dec 2026 06:32:09 GMT  
		Size: 145.9 MB (145945787 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba2713bd3a42b1b81c0f1fd787bcd27e5e1f0525ce3ef6f042ddd78f783326b3`  
		Last Modified: Wed, 02 Dec 2026 06:32:06 GMT  
		Size: 18.1 MB (18085314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea5fc22720687861bbb4663787b6e963d17d73f4e396e08aa7f8accf05dff188`  
		Last Modified: Wed, 02 Dec 2026 06:32:05 GMT  
		Size: 4.5 MB (4515229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-lein-2.13.1-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:65545bbd9e697cd00f0e3a0ca4a05b7de470dbdec902aca24f2a47ab0ba6021f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2772213 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4da8ac339a9c2f1ead4a43a5d25bf0108c584b00ab0c026b8ad6031ae644121c`

```dockerfile
```

-	Layers:
	-	`sha256:8368d5394dbb59199991440dbce5a57446ad942522a28a29ea2eda08efcdac0c`  
		Last Modified: Wed, 02 Dec 2026 06:32:05 GMT  
		Size: 2.8 MB (2755839 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:629bc348eb8af34fa658d952309255cc713d8321d14e6a0da698b437ed6c1708`  
		Last Modified: Wed, 02 Dec 2026 06:32:05 GMT  
		Size: 16.4 KB (16374 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-lein-2.13.1-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:ba6a35ca9f052fc9010c3d64914dfdf0634b3c061b89faece1c3bb3305684eaf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **193.2 MB (193239585 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cb3699d9166305df1c5243c556d43e7019a932248dda7c26dfa84b643dac3f72`
-	Default Command: `["lein","repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:31:07 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:31:07 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:31:07 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:31:07 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 06:31:07 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 06:31:07 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:32:16 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 06:32:16 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 06:32:16 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 06:32:18 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 06:32:18 GMT
CMD ["lein" "repl"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c67501174ef7284ba296c605b400e5c30bc63935e3086ad9455cedbb17e6c5b5`  
		Last Modified: Wed, 02 Dec 2026 06:32:37 GMT  
		Size: 142.7 MB (142664256 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d2d9ed560e136e091f38366c6fdc2fef2b34ec5b72491e8dbf35f35381b6129`  
		Last Modified: Wed, 02 Dec 2026 06:32:34 GMT  
		Size: 17.9 MB (17915780 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2127adb6c2215e72acb7d6148e6fb9020f70bef7651150ebc53178430f0b4016`  
		Last Modified: Wed, 02 Dec 2026 06:32:34 GMT  
		Size: 4.5 MB (4515212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-lein-2.13.1-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:feeb6aa42dc986ea6183b04f0883209d5e0b708223889dca1ab97ff5ee92796e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2772566 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ea52c24ccefe7e306db3b9945cb12fa28cd4edcbf73bb1fe78412ca9aab547e1`

```dockerfile
```

-	Layers:
	-	`sha256:438ceaced4f3ba6a9edc0918db1ba867bbe871a7fab261ce51b45ad7322cd3c8`  
		Last Modified: Wed, 02 Dec 2026 06:32:34 GMT  
		Size: 2.8 MB (2756072 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:686f413afe2592a655fe1af15de88db1e6d406d29fd43eee046881c108ee7c0d`  
		Last Modified: Wed, 02 Dec 2026 06:32:34 GMT  
		Size: 16.5 KB (16494 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-lein-2.13.1-bookworm-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:e83c4cc898b604b3afdfba17a773812a9993677bed4fcd89efdef7fba2680ec3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **187.2 MB (187205041 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eccb5f2eebe8f94139170e64302395c8341cda511092b77b828a3c0e106f8d1f`
-	Default Command: `["lein","repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 07:53:50 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 07:53:50 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 07:53:50 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 07:53:50 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 07:53:50 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 07:53:50 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 07:56:25 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 07:56:25 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 07:56:25 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 07:56:29 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 07:56:29 GMT
CMD ["lein" "repl"]
```

-	Layers:
	-	`sha256:a6a60ee161e1a240cbcc7442cf284ad6d493b1dd2b14668095ddc44fbce029cc`  
		Last Modified: Tue, 24 Nov 2026 03:39:18 GMT  
		Size: 32.1 MB (32093504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:495e9d7ec3a1ace00701ba1c61d68e6b5efa4050cfe69bcca0d62db6ac8899a2`  
		Last Modified: Wed, 02 Dec 2026 07:57:05 GMT  
		Size: 132.3 MB (132316695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11014c447211e6eb89cdde6465dfe33f9712f7105c524ef52ad46a76a854a3d9`  
		Last Modified: Wed, 02 Dec 2026 07:57:02 GMT  
		Size: 18.3 MB (18279601 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4724a0c2fb00df6a493f1895171367c1660353cf05c611dcd6008b2d0bc11e54`  
		Last Modified: Wed, 02 Dec 2026 07:57:02 GMT  
		Size: 4.5 MB (4515209 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-lein-2.13.1-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:9693854915d84a6fef5f07b7001b3e33a2b4968986d777381cbb2841e13bb014
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2772229 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7381132eca9a01cb4786f6c6146ab98a168d4723720ae9a229fce5792994f061`

```dockerfile
```

-	Layers:
	-	`sha256:79d3dcc1126df8e7494511c9737ae3509ae1dbaa9a55d3add9492102857dfff4`  
		Last Modified: Wed, 02 Dec 2026 07:57:02 GMT  
		Size: 2.8 MB (2755811 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:868a2e9ae34647fabeeeea55d9cb46140a3ac7df4e3e955662c64a131ac9636b`  
		Last Modified: Wed, 02 Dec 2026 07:57:01 GMT  
		Size: 16.4 KB (16418 bytes)  
		MIME: application/vnd.in-toto+json
