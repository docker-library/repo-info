## `clojure:temurin-21-tools-deps-1.12.7.1681-trixie`

```console
$ docker pull clojure@sha256:639c67ba8f4d782332730bcef8762fb505ea64e85427872b36f9431eda4f1ff8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-21-tools-deps-1.12.7.1681-trixie` - linux; amd64

```console
$ docker pull clojure@sha256:e1dad91deb021d11b9c70902c9f7d32b4df2f4b69d47ab779620d337c4da86c7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **290.4 MB (290434749 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ab079cbd055adee1d9a7306d860396dbb012dd831b1f1dc7af0be8a670d7a64c`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:33:53 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:33:53 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:33:53 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:33:53 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:33:53 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:34:08 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:34:08 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:34:08 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:34:08 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:34:08 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:133e21d3e00f3d2179ee10bc16a86f143abd8d09d42089b8b8542a3f01c80448`  
		Last Modified: Tue, 24 Nov 2026 03:40:25 GMT  
		Size: 49.4 MB (49409288 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0567b95d5251f918774717b98e758a571bd2e09b322e1adf21af1336f67b31e4`  
		Last Modified: Wed, 02 Dec 2026 06:34:31 GMT  
		Size: 158.4 MB (158440933 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f7a75b786c267f9ca5ec106acea87f9c4127db516ed3ba8fd32e7984d5bb724`  
		Last Modified: Wed, 02 Dec 2026 06:34:30 GMT  
		Size: 82.6 MB (82582989 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f8a8b7e475f653473f541f9008eab6e7e1a3b34556a236c4fa99c8603653fa3`  
		Last Modified: Wed, 02 Dec 2026 06:34:27 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e8cd2f71af41b4bc54e2ac46e5547c5a3a768fab6530f558ca864381046fd1f`  
		Last Modified: Wed, 02 Dec 2026 06:34:27 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.7.1681-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:2e594e02389bdfbe5e9ee8466e007a9ff35394ad3f5d6b4c830bc42b5a5f9569
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7493775 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:388983243fd8c4c2089c46adc3a9ec2727e577b156e1831d88f9ef1aa1c35b8b`

```dockerfile
```

-	Layers:
	-	`sha256:f15fb1b3a6550ed68242ff938043886d11c1bee45541dd12fdad138b72fb9ed7`  
		Last Modified: Wed, 02 Dec 2026 06:34:27 GMT  
		Size: 7.5 MB (7477867 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6e4d7d3051c66943c27cbc6562c80d3e492f6690b47dc6ee072d24d1f094e1ce`  
		Last Modified: Wed, 02 Dec 2026 06:34:26 GMT  
		Size: 15.9 KB (15908 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-tools-deps-1.12.7.1681-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:7774fe2dee1746a57cdebb16013432811314a037e74b702e431294b347731d0d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.9 MB (288903863 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd0ec68232931bade8c535d092843c6a43355acea19fcf5b5a613d29beff9311`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:34:32 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:34:32 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:34:32 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:34:32 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:34:32 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:34:50 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:34:51 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:34:51 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:34:51 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:34:51 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:6bf9dd8e528e8b59aba65241842ec43567ab9ff163d6d444bb4701ece0f11093`  
		Last Modified: Tue, 24 Nov 2026 03:40:31 GMT  
		Size: 49.8 MB (49770086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd905da6a6d86186c61123d3d0b44b3c18f6bf757c754b1aa0e928b8569c6be2`  
		Last Modified: Wed, 02 Dec 2026 06:35:16 GMT  
		Size: 156.7 MB (156720668 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e48bb6d4e920972bac0b79e899fdd92cdb0d28c1e542731b1dc435565f6c8bc`  
		Last Modified: Wed, 02 Dec 2026 06:35:14 GMT  
		Size: 82.4 MB (82411568 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70252665f9a5e1755064468589e38954bb35c34fa07cb4930b89c5274a3b0f73`  
		Last Modified: Wed, 02 Dec 2026 06:35:11 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4ea3b21107a8ee65e3be7437b64a43a7ac03aca68c524c7b62608defece8521`  
		Last Modified: Wed, 02 Dec 2026 06:35:11 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.7.1681-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:23087753aa16c4ba61cd08c1213e210649ffc242fb7f27d350c865891599b174
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7500286 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6c22f857433cabf8d6585021ab5d8f097629b5c1bd2e38a568b5703ea813f332`

```dockerfile
```

-	Layers:
	-	`sha256:738bd8d7283906835ec85f8fc46030befa262242847d7eafbacb4a06972fd392`  
		Last Modified: Wed, 02 Dec 2026 06:35:12 GMT  
		Size: 7.5 MB (7484260 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5ab8f3f522124f72834b409878bf679e8e3a10edda344632a623fdcb7f0c68af`  
		Last Modified: Wed, 02 Dec 2026 06:35:11 GMT  
		Size: 16.0 KB (16026 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-tools-deps-1.12.7.1681-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:b66730b439716c9cf7aad2cfc4f6f342f10776060e4b2c1978cfd70c927f50af
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **298.8 MB (298831662 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3a34ce8408fffb47352639b6698db8bb7a65fb3389b0a6df7af9c77c9de550c5`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 22:56:24 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 22:56:24 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 22:56:24 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 22:56:24 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 22:56:24 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 23:13:15 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 23:13:15 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 23:13:15 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 23:13:15 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 23:13:15 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:093f53d0e9f641810a7485217f02bd22f1e2ef53f6967daec0ea023f2413dcba`  
		Last Modified: Tue, 24 Nov 2026 03:42:43 GMT  
		Size: 53.2 MB (53229845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7c30c8a12e652b50d08af9eadbbea1f1ecd112ba256a36170c94241906fa6e1`  
		Last Modified: Mon, 30 Nov 2026 23:01:26 GMT  
		Size: 157.6 MB (157596457 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77030a250a73fe84c2ce1b6e77ce14ab95bf70f493dc934b21f6c4fc7659b509`  
		Last Modified: Mon, 30 Nov 2026 23:14:12 GMT  
		Size: 88.0 MB (88003824 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0efad14c21ec9f91fa3d3a41ad5c088d4ffd436abb820ee15164732688f6b3bb`  
		Last Modified: Mon, 30 Nov 2026 23:14:10 GMT  
		Size: 609.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a86dad7ecfec2f2525cc21ddcea76bdb548f84f2782546f1dc0201f8168c0e97`  
		Last Modified: Mon, 30 Nov 2026 23:14:10 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.7.1681-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:3b05c368b80e236c281c8e38effecc1d2c8ebd1b8f20e8063cf3c1bec23a2317
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7496991 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8ed48a5a434a3307bb0d817003442345e51ddc7ae2727bc88db848cec3a1dff3`

```dockerfile
```

-	Layers:
	-	`sha256:dac8182de625c0af53159445729ffccd3dcf4e71a7f62f22be6281af141efa7a`  
		Last Modified: Wed, 02 Dec 2026 08:21:27 GMT  
		Size: 7.5 MB (7481036 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2b56757e7a53151a98de0ffca6d510dab6b2f0c1d7c2cff090ef2652e00ad1d4`  
		Last Modified: Wed, 02 Dec 2026 08:21:27 GMT  
		Size: 16.0 KB (15955 bytes)  
		MIME: application/vnd.in-toto+json
