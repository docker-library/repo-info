## `clojure:temurin-17-lein-2.13.1-bookworm`

```console
$ docker pull clojure@sha256:fe898aca5d6c297b69dbff387df7741e629a2f1b473bbcc6f3b9998094118fef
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
$ docker pull clojure@sha256:0930af90d45ca0a078d0d53cb47b3305f9f7e677ed60a773183a6185ee8610c0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.3 MB (219299219 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a6ca50a8c9f97a6a22d4a166e99a73573dbf325c6b9be21455311510612f60bb`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 20:11:59 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:11:59 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:11:59 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:11:59 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 20:11:59 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 20:11:59 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:13:19 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 20:13:19 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 20:13:19 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 20:13:20 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 20:13:20 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:13:20 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:13:20 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b76e956e681427de3f496eb7a9b0b23285c03a8d4fcfd970c0c1b846bded0a2`  
		Last Modified: Mon, 30 Nov 2026 20:13:41 GMT  
		Size: 146.1 MB (146113424 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dad33cb1beb47333fed68221af74a436c8aea226fb4d3a6cc86e498a9b478655`  
		Last Modified: Mon, 30 Nov 2026 20:13:39 GMT  
		Size: 20.1 MB (20143285 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5260d5ed16bd7e4d1e39ffa3276edbf4c90d30c70930c6833cf4ee6b0bed3878`  
		Last Modified: Mon, 30 Nov 2026 20:13:38 GMT  
		Size: 4.5 MB (4515203 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a32d0add1749da47d27565a274c21afdb105f791641c8e1ceed129da5dad30e`  
		Last Modified: Mon, 30 Nov 2026 20:13:38 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-lein-2.13.1-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:6b5df1a29e11c6297c244bcd68302045cdbb2479dae1669824bc9aa58b6fb00a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4306338 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8a8adb9f91da02015f2877a31a7fa13f01665c997473709ce8165308f477795d`

```dockerfile
```

-	Layers:
	-	`sha256:953cfe97b0ad9f59cbb0f93b6594088d2eea77a9a37ad60603718c35c21ec308`  
		Last Modified: Mon, 30 Nov 2026 20:13:38 GMT  
		Size: 4.3 MB (4288004 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5feb0866e7772d31abdac6ea09cb167ce432a410f03ac1cb63ce44e79cefccae`  
		Last Modified: Mon, 30 Nov 2026 20:13:38 GMT  
		Size: 18.3 KB (18334 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-lein-2.13.1-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:4adbba5c373369db4ecebdfb901f448f4c298d2600421711f8210df77f3d7c75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **217.9 MB (217898756 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:74cd6f25861c759eaa3e32469ffe9fc13492af839ba39bb37101e393a7ea6297`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 20:05:51 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:05:51 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:05:51 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:05:51 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 20:05:51 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 20:05:52 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:07:06 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 20:07:06 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 20:07:06 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 20:07:08 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 20:07:08 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:07:08 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:07:08 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:5253071eb43403aa847239c81e354ab7f008a222e5f909eb323f9db555504a95`  
		Last Modified: Tue, 24 Nov 2026 03:39:43 GMT  
		Size: 48.4 MB (48412261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:463cb26244e49ad44a2342cbf7ea8e7b192613759bb201427881e2090bb84171`  
		Last Modified: Mon, 30 Nov 2026 20:07:29 GMT  
		Size: 145.0 MB (144994538 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f937431ec9e588674bba8f29096b4b5b02a967ce0ce648a9833aef37fd62630`  
		Last Modified: Mon, 30 Nov 2026 20:07:27 GMT  
		Size: 20.0 MB (19975818 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e317469ea155b8aabb9edb7fefe64736e5e290adfd9eb45b14ede6c5234c55d7`  
		Last Modified: Mon, 30 Nov 2026 20:07:26 GMT  
		Size: 4.5 MB (4515209 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:63ebe22e87dde8939de0b7cd5e5bbb1d375cb0bd0a18770b9ca8046a8010f5c7`  
		Last Modified: Mon, 30 Nov 2026 20:07:25 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-lein-2.13.1-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:44b9b41bf9ddbefdd039e62ea9d11af8ac2c20748fb3f478c5624effc5c2892c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4306074 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:84ae880f5bde45f12d097772063a600c41f25dcbf2d5ef4b343b4be0b079192f`

```dockerfile
```

-	Layers:
	-	`sha256:34d23bcd07947fc527dc5fbad69e8674bcf27d645b46fbcab85f19c442570df3`  
		Last Modified: Mon, 30 Nov 2026 20:07:26 GMT  
		Size: 4.3 MB (4287619 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c889f131463658e6a31dcfc901598ae02669c401a5217f15dbb11f7a9dbb830f`  
		Last Modified: Mon, 30 Nov 2026 20:07:25 GMT  
		Size: 18.5 KB (18455 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-lein-2.13.1-bookworm` - linux; ppc64le

```console
$ docker pull clojure@sha256:80a0a415cddd5be1315c10e37e6deb9952fcdc86f4155820b4dfa41ea63486e2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **222.1 MB (222133744 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e98681371dfa8b4f92be73155a84e7106ccba016aa474e89d27e485507f5bed4`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 21:00:48 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 21:00:48 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 21:00:48 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 21:00:48 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 21:00:48 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 21:00:48 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 21:03:22 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 21:03:22 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 21:03:22 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 21:03:27 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 21:03:27 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 21:03:27 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 21:03:27 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:936a6a1e0c40eccb1f23047919ed843c0c969e4e372431764e94fd25b358e9c4`  
		Last Modified: Tue, 24 Nov 2026 03:39:19 GMT  
		Size: 52.4 MB (52368504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e46fdfa3abf194aa15e06d5abf4b601838797e30b5fb674ff0fcc6de6484911a`  
		Last Modified: Mon, 30 Nov 2026 21:04:10 GMT  
		Size: 144.9 MB (144893055 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a02137dc595f3dd3ced6ba48622bccedfaab05fcb73dcabe585fd1d4a521fb3c`  
		Last Modified: Mon, 30 Nov 2026 21:04:08 GMT  
		Size: 20.4 MB (20356034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29b99145ddb8b16d8d5cf5885d9c05fa3d23bcd107666e6c9083f146a84f5e19`  
		Last Modified: Mon, 30 Nov 2026 21:04:07 GMT  
		Size: 4.5 MB (4515221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:16f94d53a7b17b64567c40e2ca05cab3c65f7c91cf5ff78fb0350dc9a4902aa1`  
		Last Modified: Mon, 30 Nov 2026 21:04:07 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-lein-2.13.1-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:8ba6c499172c0353f552b16a1e538900c240188ce40548a228ea3e3e7f5014bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4306997 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:62d9352aecc9374ea7979e6497753a062806b8cefc1ff74fc9c8c6c17e15cf99`

```dockerfile
```

-	Layers:
	-	`sha256:f97eca4aeee05dae4cd6065e12217b259383a81a64f69e8d881a52762345cfd7`  
		Last Modified: Mon, 30 Nov 2026 21:04:07 GMT  
		Size: 4.3 MB (4288619 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2ccb0c07846cca096ba413e433e9c637b234c913f67b0c955134b4536464666b`  
		Last Modified: Mon, 30 Nov 2026 21:04:06 GMT  
		Size: 18.4 KB (18378 bytes)  
		MIME: application/vnd.in-toto+json
