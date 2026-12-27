## `clojure:temurin-21-tools-deps-1.12.8.1691-trixie-slim`

```console
$ docker pull clojure@sha256:60421d796f7bbb3190944e204f0709909a8d860b643ea658f9b4bf61a4eedb3b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-21-tools-deps-1.12.8.1691-trixie-slim` - linux; amd64

```console
$ docker pull clojure@sha256:c084720ded328ad6cdfc9fb378e7b62eb999079a1967a2b860512f844bd43659
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **257.9 MB (257938357 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5cda12345430a21880820c7953b17bdd7bf9644a5f0b30286beb829f09c07509`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 26 Dec 2026 23:13:34 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:13:34 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:13:34 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:13:34 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:13:34 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:13:50 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:13:50 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:13:50 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 26 Dec 2026 23:13:50 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 26 Dec 2026 23:13:50 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:765bd0994e7209c2b99d83d963a21e56741ed29578622e851f1fbd80625cc529`  
		Last Modified: Sat, 26 Dec 2026 23:14:41 GMT  
		Size: 158.4 MB (158440894 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f5ece5e93663fcff8b55e1876a7d6fd76951205c2f2bd195fd77e223f66ce041`  
		Last Modified: Sat, 26 Dec 2026 23:14:39 GMT  
		Size: 69.6 MB (69566105 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6627f6659570b25f29c12d45f268637e61e2028014a81dbd882a489a47796b6e`  
		Last Modified: Sat, 26 Dec 2026 23:14:35 GMT  
		Size: 614.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36c39a0e9c0665bc8e6e86fad3449e7e5a6174cd7ad5999a48bf1e40aa4df3cc`  
		Last Modified: Sat, 26 Dec 2026 23:14:35 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.8.1691-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:e887b6f6b466c8f2243d22f3957f3938e82273dd26603b0f1b539d98395e2e47
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5321448 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7d8196d7a1268693ef55b877e591fd523664260597ebc0a3ffea5dc705dae63f`

```dockerfile
```

-	Layers:
	-	`sha256:4736bfa54b2f5bca531c311ab9c73043b053c39862919e880140e724efd41f6a`  
		Last Modified: Sat, 26 Dec 2026 23:14:35 GMT  
		Size: 5.3 MB (5305483 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d2dd9b881992b103ddaab002ef336c65034be98ef28486481ad0b366a9a0328d`  
		Last Modified: Sat, 26 Dec 2026 23:14:35 GMT  
		Size: 16.0 KB (15965 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-tools-deps-1.12.8.1691-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:b770c835e8d3795c316964e0d7f7a634137033cd812df33bae383240275432f4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **256.4 MB (256399585 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bcbde5407293500b17065e6a55d7b8c446bd87b1bd938aaa0aa99a82874ff08f`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 26 Dec 2026 23:20:31 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:20:31 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:20:31 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:20:31 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:20:31 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:20:48 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:20:48 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:20:48 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 26 Dec 2026 23:20:48 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 26 Dec 2026 23:20:48 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a9e96ffff890f5e0c0b8006c5f7bfe6a96d018ad27cfe6732924260d2e63c8b`  
		Last Modified: Sat, 26 Dec 2026 23:21:40 GMT  
		Size: 156.7 MB (156720669 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc858c98e9090e3a81c4880b866f8c59b968748f5355e49540787d185520d083`  
		Last Modified: Sat, 26 Dec 2026 23:21:39 GMT  
		Size: 69.4 MB (69393085 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d9a66654fa69e3c505a07da1f94a90db344c7e41d37290a1cc618ede539d45f9`  
		Last Modified: Sat, 26 Dec 2026 23:21:36 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c670271d2572749d7828b780cbfe1f2fd12f6c62d931fb2bd209cfea25eb7ab`  
		Last Modified: Sat, 26 Dec 2026 23:21:36 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.8.1691-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:316b73d4479d91885222523623777e899b5185210a751f02ba230de2cd4ecf96
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5327355 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e18097414a5ab74348206a06c5fdc86983837cc9e46c6346df4ff0afc10d2c8d`

```dockerfile
```

-	Layers:
	-	`sha256:9f40362e3c12accd1a3ba261152fdf6742f8bd86f0bc726a6929b2c132b07605`  
		Last Modified: Sat, 26 Dec 2026 23:21:36 GMT  
		Size: 5.3 MB (5311272 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e648e0772115f1996c5c34f74dc673bffc440b795c886d6938fc07690814542b`  
		Last Modified: Sat, 26 Dec 2026 23:21:36 GMT  
		Size: 16.1 KB (16083 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-tools-deps-1.12.8.1691-trixie-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:87ee843fa714565ca8c20d9c79c85f471b19f49fad63056682ae6cfca7ab1168
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **266.3 MB (266320563 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1e05211427bed6a4f95235290c9d9f8d1852fdd73a4b138048a3ccc7b6e965f3`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 10:36:19 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:36:19 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:36:19 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:36:19 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 19 Dec 2026 10:36:19 GMT
WORKDIR /tmp
# Sun, 27 Dec 2026 00:10:36 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sun, 27 Dec 2026 00:10:37 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sun, 27 Dec 2026 00:10:38 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sun, 27 Dec 2026 00:10:38 GMT
ENTRYPOINT ["entrypoint"]
# Sun, 27 Dec 2026 00:10:38 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8cc35ab066f93cae8cde9c0e4604f560452689476dacd4e28e00f0b15eb5565`  
		Last Modified: Sat, 19 Dec 2026 10:40:46 GMT  
		Size: 157.6 MB (157596516 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ea6951ec456d7f31b025eca1520ea0ee6826c8764024d14f114d203b29baeb3`  
		Last Modified: Sun, 27 Dec 2026 00:12:28 GMT  
		Size: 75.0 MB (74984167 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1478b3382c863ea0518fc0ba9e8ae73e7ac8765321f6478cdb7ae8415be11f31`  
		Last Modified: Sun, 27 Dec 2026 00:12:26 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bda0acc55de848db0ace2930523e1d4176eac6ec3f8055de1e1f5e55225cc309`  
		Last Modified: Sun, 27 Dec 2026 00:12:26 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.8.1691-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:5fa8ab03a61a05aee2ab60f006ac855db773ad48ae28965a9d5f4730f9f9e49e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5323954 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bef3c8ee2cbb7d1d52bef7e1e97e16bdcbfc0fdf5da32c7b4ad62e2376ff56d0`

```dockerfile
```

-	Layers:
	-	`sha256:69e28180a7445a1faf0b7535a805793207301b973b6105aaeda534072c9e568b`  
		Last Modified: Sun, 27 Dec 2026 00:12:26 GMT  
		Size: 5.3 MB (5308896 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9718ac8112915129a171e533d7e1954e96dbeca4f8d08f312d54c5bc42cd046e`  
		Last Modified: Sun, 27 Dec 2026 00:12:25 GMT  
		Size: 15.1 KB (15058 bytes)  
		MIME: application/vnd.in-toto+json
