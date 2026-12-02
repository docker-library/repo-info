## `clojure:temurin-27-lein-2.13.1-bookworm`

```console
$ docker pull clojure@sha256:042707d8b31509f64d73ca4dd2e3cc1eac9209d903addf36c1549b2aeae3e208
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-27-lein-2.13.1-bookworm` - linux; amd64

```console
$ docker pull clojure@sha256:c9e9301bcccd0a8ff3cf79698a993c5d0518ef22819274149c19b15bbfb80c12
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **166.8 MB (166835314 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0d33fda7c0f1e3e9b204c42951e87f667d83505902e001b29a08c7d66baa7e0f`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:35:30 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:35:30 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:35:30 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:35:30 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 06:35:30 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 06:35:30 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:36:44 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 06:36:44 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 06:36:44 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 06:36:46 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 06:36:46 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:36:46 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:36:46 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e8b29a16f5181570f8a8552321b3ef2282de68a62ab6b725b2dc5ea9fb4b2b4`  
		Last Modified: Wed, 02 Dec 2026 06:37:07 GMT  
		Size: 93.6 MB (93649628 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd0cdd8a1be7d214d015a3a3ea31acf2c011e90d31047fc2e0395e3a22849f98`  
		Last Modified: Wed, 02 Dec 2026 06:37:06 GMT  
		Size: 20.1 MB (20143173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01559b2eca680a725685db06c29ff66f355e8cb14b2ec680284d8e75fdb1d5e1`  
		Last Modified: Wed, 02 Dec 2026 06:37:05 GMT  
		Size: 4.5 MB (4515204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cbddca3ab36cb026d92919f72a6ba6073ff9546044e76dbdb89da8146900f1f4`  
		Last Modified: Wed, 02 Dec 2026 06:37:05 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-lein-2.13.1-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:f65b3dcf73260319d4e5720b2e415f78604ff580d2352143c7dab8dd835ed6c9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4271275 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5664176a44cff51788c93bdc0f06cd3ca9a7d109a529dfa1f9c2616717c68058`

```dockerfile
```

-	Layers:
	-	`sha256:f2968f2fffd3eaa4f113bbb0e687c5e2a7cf8b557cd9d99eb5de85f9bfaa48bd`  
		Last Modified: Wed, 02 Dec 2026 06:37:05 GMT  
		Size: 4.3 MB (4252300 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5869e0fb86b1e20bdb91a5e77231788b8a34564182f20f409dffe1916bc7308a`  
		Last Modified: Wed, 02 Dec 2026 06:37:05 GMT  
		Size: 19.0 KB (18975 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-lein-2.13.1-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:c6cec07b2d218a1743593986da08c6ae84bef08426ba7f6086db4afac2e2defb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **165.6 MB (165567694 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d294e6111e683dda651374437c05d677dadb6aafb7ce98b9d2882ca3d803fa8`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:36:09 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:36:09 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:36:09 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:36:09 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 06:36:09 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 06:36:09 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:37:17 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 06:37:17 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 06:37:17 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 06:37:19 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 06:37:19 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:37:19 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:37:19 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:5253071eb43403aa847239c81e354ab7f008a222e5f909eb323f9db555504a95`  
		Last Modified: Tue, 24 Nov 2026 03:39:43 GMT  
		Size: 48.4 MB (48412261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6cc853622c9da931a01b53afd889116f87205d49aab8999384f967d28db9434`  
		Last Modified: Wed, 02 Dec 2026 06:37:38 GMT  
		Size: 92.7 MB (92662993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffbae0c60fe22ad50682caeebd6f195356d6a1291e6367706e84fc4e130228ba`  
		Last Modified: Wed, 02 Dec 2026 06:37:37 GMT  
		Size: 20.0 MB (19976301 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d4ac54120ff3deefe5a042cf613ba7602bd8340233eec1d053b561b5156d402`  
		Last Modified: Wed, 02 Dec 2026 06:37:36 GMT  
		Size: 4.5 MB (4515210 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0b7237a5ff0ed9e287a40ecb974525a085f0a7164c4e84fd3d7a87574a364db`  
		Last Modified: Wed, 02 Dec 2026 06:37:36 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-lein-2.13.1-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:67aef7e54421e68549dfc8a23545429b1abde3b8f278fe8871c1944dd873e1f9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4271058 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3399bdbe1a8453a08a68629290a78464d4e5dbaedee24ec040b078844db5c23e`

```dockerfile
```

-	Layers:
	-	`sha256:c904c98e63da7f43dc13334780126b9d791c48a7508262d42f387e63516b62f7`  
		Last Modified: Wed, 02 Dec 2026 06:37:36 GMT  
		Size: 4.3 MB (4251936 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:563bd885514ecb63fdc76833d164b50771950cf493b11746a80d405ff951a847`  
		Last Modified: Wed, 02 Dec 2026 06:37:36 GMT  
		Size: 19.1 KB (19122 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-lein-2.13.1-bookworm` - linux; ppc64le

```console
$ docker pull clojure@sha256:6c33d62bfdfa0828c1640876a743351a33e7ff7b47e7f4c37c9a002d1070fc72
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **169.2 MB (169174200 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fedf3547cd3f4e78c742412b79f2c8bbf9abf790583049fca3933541855647b5`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 23:21:28 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 23:21:28 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 23:21:28 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 23:21:28 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 23:21:28 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 23:21:28 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 23:23:37 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 23:23:37 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 23:23:37 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 23:23:41 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 23:23:41 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 23:23:41 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 23:23:41 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:936a6a1e0c40eccb1f23047919ed843c0c969e4e372431764e94fd25b358e9c4`  
		Last Modified: Tue, 24 Nov 2026 03:39:19 GMT  
		Size: 52.4 MB (52368504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9c4c53f4227f64b683d481e800a3233283b5b820980db9cd50a40e6cd7167c0`  
		Last Modified: Mon, 30 Nov 2026 23:24:18 GMT  
		Size: 91.9 MB (91933301 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed9551793dab05e48d606e3a6ae1177f58565f2d03b0df7cb057967cd7a57241`  
		Last Modified: Mon, 30 Nov 2026 23:24:16 GMT  
		Size: 20.4 MB (20356267 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0955a57c9a7deb9718fff5def6bc8666d553d8ac475d0048dd234a27852010b8`  
		Last Modified: Mon, 30 Nov 2026 23:24:16 GMT  
		Size: 4.5 MB (4515199 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fbe6b6cbfe89c3fdeb4d760f9a1238c86f60ca01dbd32ec8134b18b682d2165d`  
		Last Modified: Mon, 30 Nov 2026 23:24:15 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-lein-2.13.1-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:09d47637912e2e33197f7eb8f2bfc14f3db78aad4a2a263d91f1276d4cb959f7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4255281 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:22a6d65f37f08a150adf535bb11cfe72eb8bf3a807c369a8c06e1f52c2abbcc4`

```dockerfile
```

-	Layers:
	-	`sha256:267e3cf0b6a6a97fbebd94ec9a6edba770e67d052aeba2c2aec6bfbd1c6e620a`  
		Last Modified: Wed, 02 Dec 2026 08:33:46 GMT  
		Size: 4.2 MB (4236248 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:69b5a4a6098ee48a9e86c1c48d6ac6de2878ee52178ca67a1cc3d0443394ebba`  
		Last Modified: Wed, 02 Dec 2026 08:33:46 GMT  
		Size: 19.0 KB (19033 bytes)  
		MIME: application/vnd.in-toto+json
