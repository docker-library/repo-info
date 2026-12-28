<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `kibana`

-	[`kibana:8.19.27`](#kibana81927)
-	[`kibana:9.5.9`](#kibana959)
-	[`kibana:9.6.0`](#kibana960)

## `kibana:8.19.27`

```console
$ docker pull kibana@sha256:411ec7469ccb10453adddeafd36696de574a2b071580d7c22bbd665a58c88622
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kibana:8.19.27` - linux; amd64

```console
$ docker pull kibana@sha256:900b9a89c035f1d00eafae959a6b936dd70bf6cf8fe79f452e0a1b27cdc244d5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **463.2 MB (463168304 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b9e45314665ccfd2ca398f59e66e85767b4522458000c3e57016320087ddd595`
-	Entrypoint: `["\/bin\/tini","--"]`
-	Default Command: `["\/usr\/local\/bin\/kibana-docker"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:07:09 GMT
EXPOSE map[5601/tcp:{}]
# Sat, 26 Dec 2026 23:07:09 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&       apt-get update &&       apt-get install -y --no-install-recommends fontconfig fonts-liberation libnss3 curl ca-certificates &&       apt-get clean &&       rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:15:19 GMT
COPY --chown=1000:0 /usr/share/kibana /usr/share/kibana # buildkit
# Sat, 26 Dec 2026 23:15:19 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Sat, 26 Dec 2026 23:15:19 GMT
COPY --chown=0:0 /usr/share/fonts/local/NotoSansCJK-Regular.ttc /usr/share/fonts/local/NotoSansCJK-Regular.ttc # buildkit
# Sat, 26 Dec 2026 23:15:19 GMT
RUN fc-cache -v # buildkit
# Sat, 26 Dec 2026 23:15:19 GMT
WORKDIR /usr/share/kibana
# Sat, 26 Dec 2026 23:15:19 GMT
RUN ln -s /usr/share/kibana /opt/kibana # buildkit
# Sat, 26 Dec 2026 23:15:19 GMT
ENV ELASTIC_CONTAINER=true
# Sat, 26 Dec 2026 23:15:19 GMT
ENV PATH=/usr/share/kibana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:15:19 GMT
COPY --chown=1000:0 config/kibana.yml /usr/share/kibana/config/kibana.yml # buildkit
# Sat, 26 Dec 2026 23:15:19 GMT
COPY bin/kibana-docker /usr/local/bin/ # buildkit
# Sat, 26 Dec 2026 23:15:20 GMT
RUN chmod g+ws /usr/share/kibana &&     find /usr/share/kibana -gid 0 -and -not -perm /g+w -exec chmod g+w {} \; # buildkit
# Sat, 26 Dec 2026 23:15:21 GMT
RUN find / -xdev -perm -4000 -exec chmod u-s {} + # buildkit
# Sat, 26 Dec 2026 23:15:21 GMT
RUN userdel -r ubuntu && groupadd --gid 1000 kibana &&     useradd --uid 1000 --gid 1000 -G 0       --home-dir /usr/share/kibana --no-create-home       kibana # buildkit
# Sat, 26 Dec 2026 23:15:21 GMT
LABEL org.label-schema.build-date=2026-12-16T21:07:15.013Z org.label-schema.license=Elastic License org.label-schema.name=Kibana org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/kibana org.label-schema.usage=https://www.elastic.co/guide/en/kibana/reference/index.html org.label-schema.vcs-ref=1e510e990c6df8f95c4e1eedad96981bf004301c org.label-schema.vcs-url=https://github.com/elastic/kibana org.label-schema.vendor=Elastic org.label-schema.version=8.19.27 org.opencontainers.image.created=2026-12-16T21:07:15.013Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/kibana/reference/index.html org.opencontainers.image.licenses=Elastic License org.opencontainers.image.revision=1e510e990c6df8f95c4e1eedad96981bf004301c org.opencontainers.image.source=https://github.com/elastic/kibana org.opencontainers.image.title=Kibana org.opencontainers.image.url=https://www.elastic.co/products/kibana org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=8.19.27
# Sat, 26 Dec 2026 23:15:21 GMT
ENTRYPOINT ["/bin/tini" "--"]
# Sat, 26 Dec 2026 23:15:21 GMT
CMD ["/usr/local/bin/kibana-docker"]
# Sat, 26 Dec 2026 23:15:21 GMT
USER 1000
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f1dc969ca3881059e24948597e728cd7dfacbd47ac54aa3a60854e077c112be`  
		Last Modified: Sat, 26 Dec 2026 23:16:34 GMT  
		Size: 9.4 MB (9417393 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4bf16ce7dec5f210d0aac13a45b145bbb331642fa5dac3d374112e250c809b5b`  
		Last Modified: Sat, 26 Dec 2026 23:16:42 GMT  
		Size: 407.3 MB (407311100 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6671ecc96c0a8ee0e9e2d6aa496b90ff01b9ecf47d6d0d6b080d3eb8e8976a3`  
		Last Modified: Sat, 26 Dec 2026 23:16:33 GMT  
		Size: 9.5 KB (9530 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f15894911d70fe4fdcfdc635c686a8c4109cc60a933fb54834a48cdf2f82b55`  
		Last Modified: Sat, 26 Dec 2026 23:16:34 GMT  
		Size: 16.5 MB (16460476 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3a01cb14311e7e7fb7b1e67927d9970f52e65b5b48eaa31e99d0d73614a76e7`  
		Last Modified: Sat, 26 Dec 2026 23:16:35 GMT  
		Size: 5.2 KB (5237 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7482147a59369bba417a47a373e7051caec83b9277f61f0f83157ce28f3275e`  
		Last Modified: Sat, 26 Dec 2026 23:16:36 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7c5b74182f04283c19a98831848bfea161c0735daf77b6c9f5375c3a056114e`  
		Last Modified: Sat, 26 Dec 2026 23:16:36 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c2a25799915f477a8684c83240ea4f0e640295d554af96e669810a6a28e261f5`  
		Last Modified: Sat, 26 Dec 2026 23:16:36 GMT  
		Size: 4.8 KB (4825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0af67b955fcd458c2713a90fe222c5d161a567449c2166fd7e2acadd2c091055`  
		Last Modified: Sat, 26 Dec 2026 23:16:37 GMT  
		Size: 400.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cead145202ce68a3fed9b17fba775b7e8fd70c256c388860158fb5d1cc575bd0`  
		Last Modified: Sat, 26 Dec 2026 23:16:37 GMT  
		Size: 161.7 KB (161735 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a985c9e468ea46857b0d1ae1dfecdc2171d73139426b9e10392bed2e05019888`  
		Last Modified: Sat, 26 Dec 2026 23:16:37 GMT  
		Size: 1.2 KB (1223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kibana:8.19.27` - unknown; unknown

```console
$ docker pull kibana@sha256:5b34f2defd2d35f8dafacedb9a76e6502e6c9c32361ba750a1c9b5e5f7f88b04
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.9 MB (4871699 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0eec55bfb3ac5ec266274ab3af39dece8b2e72113fa5d2f13fa9a908b8f86351`

```dockerfile
```

-	Layers:
	-	`sha256:8e458d3d7522ba57c81cc7635e088633185634bef801e4901f7ac743f4411521`  
		Last Modified: Sat, 26 Dec 2026 23:16:34 GMT  
		Size: 4.8 MB (4830784 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:aa30c5a7c25d98a49ff4c959b02f1ecaabc9f01200006b0fd6699da90b331bc0`  
		Last Modified: Sat, 26 Dec 2026 23:16:33 GMT  
		Size: 40.9 KB (40915 bytes)  
		MIME: application/vnd.in-toto+json

### `kibana:8.19.27` - linux; arm64 variant v8

```console
$ docker pull kibana@sha256:652f712e34db4b99a2a44bcb546c1588f8cf6021446880b44cccc15cc1784d2a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **475.1 MB (475105175 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7e9f55a323ba5fffe53e73acc71a8f3149e0cadad1a12f280f469d01a37ee76c`
-	Entrypoint: `["\/bin\/tini","--"]`
-	Default Command: `["\/usr\/local\/bin\/kibana-docker"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:12:06 GMT
EXPOSE map[5601/tcp:{}]
# Sat, 26 Dec 2026 23:12:06 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&       apt-get update &&       apt-get install -y --no-install-recommends fontconfig fonts-liberation libnss3 curl ca-certificates &&       apt-get clean &&       rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 23:18:23 GMT
COPY --chown=1000:0 /usr/share/kibana /usr/share/kibana # buildkit
# Sat, 26 Dec 2026 23:18:24 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Sat, 26 Dec 2026 23:18:24 GMT
COPY --chown=0:0 /usr/share/fonts/local/NotoSansCJK-Regular.ttc /usr/share/fonts/local/NotoSansCJK-Regular.ttc # buildkit
# Sat, 26 Dec 2026 23:18:24 GMT
RUN fc-cache -v # buildkit
# Sat, 26 Dec 2026 23:18:24 GMT
WORKDIR /usr/share/kibana
# Sat, 26 Dec 2026 23:18:24 GMT
RUN ln -s /usr/share/kibana /opt/kibana # buildkit
# Sat, 26 Dec 2026 23:18:24 GMT
ENV ELASTIC_CONTAINER=true
# Sat, 26 Dec 2026 23:18:24 GMT
ENV PATH=/usr/share/kibana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:18:24 GMT
COPY --chown=1000:0 config/kibana.yml /usr/share/kibana/config/kibana.yml # buildkit
# Sat, 26 Dec 2026 23:18:24 GMT
COPY bin/kibana-docker /usr/local/bin/ # buildkit
# Sat, 26 Dec 2026 23:18:25 GMT
RUN chmod g+ws /usr/share/kibana &&     find /usr/share/kibana -gid 0 -and -not -perm /g+w -exec chmod g+w {} \; # buildkit
# Sat, 26 Dec 2026 23:18:26 GMT
RUN find / -xdev -perm -4000 -exec chmod u-s {} + # buildkit
# Sat, 26 Dec 2026 23:18:26 GMT
RUN userdel -r ubuntu && groupadd --gid 1000 kibana &&     useradd --uid 1000 --gid 1000 -G 0       --home-dir /usr/share/kibana --no-create-home       kibana # buildkit
# Sat, 26 Dec 2026 23:18:26 GMT
LABEL org.label-schema.build-date=2026-12-16T21:07:15.013Z org.label-schema.license=Elastic License org.label-schema.name=Kibana org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/kibana org.label-schema.usage=https://www.elastic.co/guide/en/kibana/reference/index.html org.label-schema.vcs-ref=1e510e990c6df8f95c4e1eedad96981bf004301c org.label-schema.vcs-url=https://github.com/elastic/kibana org.label-schema.vendor=Elastic org.label-schema.version=8.19.27 org.opencontainers.image.created=2026-12-16T21:07:15.013Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/kibana/reference/index.html org.opencontainers.image.licenses=Elastic License org.opencontainers.image.revision=1e510e990c6df8f95c4e1eedad96981bf004301c org.opencontainers.image.source=https://github.com/elastic/kibana org.opencontainers.image.title=Kibana org.opencontainers.image.url=https://www.elastic.co/products/kibana org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=8.19.27
# Sat, 26 Dec 2026 23:18:26 GMT
ENTRYPOINT ["/bin/tini" "--"]
# Sat, 26 Dec 2026 23:18:26 GMT
CMD ["/usr/local/bin/kibana-docker"]
# Sat, 26 Dec 2026 23:18:26 GMT
USER 1000
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c18222323464f3216268396a1939f53e3da555c1f0fd9e277aad8ac2dff5ec49`  
		Last Modified: Sat, 26 Dec 2026 23:19:56 GMT  
		Size: 9.4 MB (9435862 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85bade04b98608855cd3e1be3da6dc022239dbde9603cd4ee0ab941e60daa7a0`  
		Last Modified: Sat, 26 Dec 2026 23:20:04 GMT  
		Size: 420.1 MB (420061506 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7356aa1f9fc37f3a059de3ac34ac9b801d1e97331016d3712546957b8342a8cf`  
		Last Modified: Sat, 26 Dec 2026 23:19:55 GMT  
		Size: 9.1 KB (9097 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf474d7f6a56982be289235ba0931dbf1849418c4422b378bb025a693f152d41`  
		Last Modified: Sat, 26 Dec 2026 23:19:57 GMT  
		Size: 16.5 MB (16460494 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff0e1efa751dd49cff5e0d15b114d097dd01bf25d0ebeb68e46797a7eb884c94`  
		Last Modified: Sat, 26 Dec 2026 23:19:56 GMT  
		Size: 5.2 KB (5234 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64da21cf7e41810c2b004aceb115b4e59c685b9fb35b7dc12f880a239d1a308b`  
		Last Modified: Sat, 26 Dec 2026 23:19:58 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30bcf784087f59f65ae779b55af3a2d7c5745eeceef22a5b430b3b78c625c129`  
		Last Modified: Sat, 26 Dec 2026 23:19:58 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b987e1923cf653bf21ea5bff56b37511bce87ef1966c850ed678c0fbc5381996`  
		Last Modified: Sat, 26 Dec 2026 23:19:58 GMT  
		Size: 4.8 KB (4824 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c8dbcd30a1e83495c82c4c1db9ee61c7a3fa3e164091f99a159761df55dff2e`  
		Last Modified: Sat, 26 Dec 2026 23:19:59 GMT  
		Size: 400.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a52d4f13b1320f3b26c9e9d777d08ed463ecc0cc805f8462f1e1eae0c04e8803`  
		Last Modified: Sat, 26 Dec 2026 23:19:59 GMT  
		Size: 158.3 KB (158261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6aff3071b227c85a128abebc51c04e097893df7f400d8c823fbb0dadd4726213`  
		Last Modified: Sat, 26 Dec 2026 23:19:59 GMT  
		Size: 1.2 KB (1223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kibana:8.19.27` - unknown; unknown

```console
$ docker pull kibana@sha256:118d268e66b8bbd98a85cad0d3f805c80e62afa6b33857d8d0894a98eacf683e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.9 MB (4873010 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f0c1c9da5fc9ccc42996c21113ac5134e6a875ad29d0011d95e0382784163950`

```dockerfile
```

-	Layers:
	-	`sha256:9e89a9d2c8c25d25f9c67bcd8eaf1dc9a39c6f404fa11ef75b663721bfea9c7c`  
		Last Modified: Sat, 26 Dec 2026 23:19:56 GMT  
		Size: 4.8 MB (4831848 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:90d63c173178cbe57ca613bf36b450a787c5e4d29f94cee0e097df0e828409ba`  
		Last Modified: Sat, 26 Dec 2026 23:19:55 GMT  
		Size: 41.2 KB (41162 bytes)  
		MIME: application/vnd.in-toto+json

## `kibana:9.5.9`

```console
$ docker pull kibana@sha256:47372dec1ca9de68243b01da2aa2cf62b5a9a8ea6093a88a3a50288daca1eda2
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kibana:9.5.9` - linux; amd64

```console
$ docker pull kibana@sha256:4fc85ae9ffec666e4e4b588c3e32da0b2fdd3e58a5526ba7e7de501666832fef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **541.0 MB (540977511 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:800b83bc1bd8d4a364a57dc2f00ee663258ff4ee331454d79d6175f3932c7515`
-	Entrypoint: `["\/bin\/tini","--"]`
-	Default Command: `["\/usr\/local\/bin\/kibana-docker"]`

```dockerfile
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL maintainer="Red Hat, Inc."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL vendor="Red Hat, Inc."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL io.openshift.expose-services=""
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL io.openshift.tags="minimal rhel9"
# Wed, 23 Dec 2026 07:31:18 GMT
ENV container oci
# Wed, 23 Dec 2026 07:31:19 GMT
COPY dir:29db2d2b79cfd6de3042c74ec749d5593d91365014a0536c93a5da8f78bce4a2 in /      
# Wed, 23 Dec 2026 07:31:19 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Wed, 23 Dec 2026 07:31:19 GMT
CMD ["/bin/bash"]
# Wed, 23 Dec 2026 07:31:19 GMT
COPY dir:833d38a13a7d0d8a69f409e8c4f5eb6abee4fa0e8f0c41f0a065543c0d4c6365 in /usr/share/buildinfo/      
# Wed, 23 Dec 2026 07:31:19 GMT
COPY dir:833d38a13a7d0d8a69f409e8c4f5eb6abee4fa0e8f0c41f0a065543c0d4c6365 in /root/buildinfo/      
# Wed, 23 Dec 2026 07:31:20 GMT
LABEL "org.opencontainers.image.created"="2026-12-23T07:30:59Z" "org.opencontainers.image.revision"="3f788d77853060ef9f1c955b923535369c85d5cb" "build-date"="2026-12-23T07:30:59Z" "architecture"="x86_64" "vcs-ref"="3f788d77853060ef9f1c955b923535369c85d5cb" "vcs-type"="git" "release"="1798010985"org.opencontainers.image.created=2026-12-23T07:30:59Z,org.opencontainers.image.revision=3f788d77853060ef9f1c955b923535369c85d5cb
# Mon, 28 Dec 2026 21:51:22 GMT
EXPOSE map[5601/tcp:{}]
# Mon, 28 Dec 2026 21:51:22 GMT
RUN microdnf install --setopt=tsflags=nodocs -y       fontconfig liberation-fonts-common freetype shadow-utils nss findutils &&       microdnf clean all # buildkit
# Mon, 28 Dec 2026 21:59:19 GMT
COPY --chown=1000:0 /usr/share/kibana /usr/share/kibana # buildkit
# Mon, 28 Dec 2026 21:59:20 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Mon, 28 Dec 2026 21:59:20 GMT
COPY --chown=0:0 /usr/share/fonts/local/NotoSansCJK-Regular.ttc /usr/share/fonts/local/NotoSansCJK-Regular.ttc # buildkit
# Mon, 28 Dec 2026 21:59:20 GMT
RUN fc-cache -v # buildkit
# Mon, 28 Dec 2026 21:59:20 GMT
WORKDIR /usr/share/kibana
# Mon, 28 Dec 2026 21:59:20 GMT
RUN ln -s /usr/share/kibana /opt/kibana # buildkit
# Mon, 28 Dec 2026 21:59:20 GMT
ENV ELASTIC_CONTAINER=true
# Mon, 28 Dec 2026 21:59:20 GMT
ENV PATH=/usr/share/kibana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 21:59:20 GMT
COPY --chown=1000:0 config/kibana.yml /usr/share/kibana/config/kibana.yml # buildkit
# Mon, 28 Dec 2026 21:59:20 GMT
COPY bin/kibana-docker /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 21:59:21 GMT
RUN chmod g+ws /usr/share/kibana &&     find /usr/share/kibana -gid 0 -and -not -perm /g+w -exec chmod g+w {} \; # buildkit
# Mon, 28 Dec 2026 21:59:22 GMT
RUN find / -xdev -perm -4000 -exec chmod u-s {} + # buildkit
# Mon, 28 Dec 2026 21:59:22 GMT
RUN groupadd --gid 1000 kibana &&     useradd --uid 1000 --gid 1000 -G 0       --home-dir /usr/share/kibana --no-create-home       kibana # buildkit
# Mon, 28 Dec 2026 21:59:22 GMT
LABEL org.label-schema.build-date=2026-12-17T13:46:21.401Z org.label-schema.license=Elastic License org.label-schema.name=Kibana org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/kibana org.label-schema.usage=https://www.elastic.co/guide/en/kibana/reference/index.html org.label-schema.vcs-ref=9be5973c83dbe60a976206d3018bd7fd6ee252e4 org.label-schema.vcs-url=https://github.com/elastic/kibana org.label-schema.vendor=Elastic org.label-schema.version=9.5.9 org.opencontainers.image.created=2026-12-17T13:46:21.401Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/kibana/reference/index.html org.opencontainers.image.licenses=Elastic License org.opencontainers.image.revision=9be5973c83dbe60a976206d3018bd7fd6ee252e4 org.opencontainers.image.source=https://github.com/elastic/kibana org.opencontainers.image.title=Kibana org.opencontainers.image.url=https://www.elastic.co/products/kibana org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.9
# Mon, 28 Dec 2026 21:59:22 GMT
LABEL name=Kibana maintainer=infra@elastic.co vendor=Elastic version=9.5.9 release=1 summary=Kibana description=Your window into the Elastic Stack.
# Mon, 28 Dec 2026 21:59:22 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Mon, 28 Dec 2026 21:59:22 GMT
ENTRYPOINT ["/bin/tini" "--"]
# Mon, 28 Dec 2026 21:59:22 GMT
CMD ["/usr/local/bin/kibana-docker"]
# Mon, 28 Dec 2026 21:59:22 GMT
USER 1000
```

-	Layers:
	-	`sha256:616e3792f61a973b8b8212a3c802ef2ff0427973a75c0c8e9d916157b5188798`  
		Last Modified: Wed, 23 Dec 2026 09:31:38 GMT  
		Size: 40.6 MB (40649542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:314307306492ed42cfda7da44418e212c829ab8121cd8599cdc7da7ba43b229c`  
		Last Modified: Mon, 28 Dec 2026 22:01:09 GMT  
		Size: 19.3 MB (19330191 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4185b947a77813db82cf0522d9d87cb5b8dafc0a31b63f48929a3f6326969add`  
		Last Modified: Mon, 28 Dec 2026 22:01:17 GMT  
		Size: 464.4 MB (464439266 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:558460807012831ea4bb1214741e3724c18797fb60c4fc619cca62e3f447a84a`  
		Last Modified: Mon, 28 Dec 2026 22:01:07 GMT  
		Size: 9.5 KB (9530 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56d147d9106161ef49319c2c57c9e2bc41d8afedc5a041090562071b4a4b27df`  
		Last Modified: Mon, 28 Dec 2026 22:01:08 GMT  
		Size: 16.5 MB (16460493 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d56b68d089ae9421d65baf9a16d6df9814ca1136646b7867bd9ba6fdb38e29bf`  
		Last Modified: Mon, 28 Dec 2026 22:01:08 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2cbdaf0bfb31f7e30ee46043c9ffc1cca244a0294bca2d64974023e7b48841c0`  
		Last Modified: Mon, 28 Dec 2026 22:01:10 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5aa2a4651105d712b180cea72c4f8729284c877b15a7bc41ae109428f261a66c`  
		Last Modified: Mon, 28 Dec 2026 22:01:10 GMT  
		Size: 395.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3be9a003c9e867b650690fca1817cb1dc8a98c1ed99618e24707a643b50bd1cd`  
		Last Modified: Mon, 28 Dec 2026 22:01:10 GMT  
		Size: 5.0 KB (5013 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d1ea4936f4f2246f25fc9b00c822f347e8266126c5deaa9d05bd782eda6d30d`  
		Last Modified: Mon, 28 Dec 2026 22:01:11 GMT  
		Size: 399.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84976b91d4da96fbc211e33af63e3486b06f47375106f74221b31e7ccf8629e8`  
		Last Modified: Mon, 28 Dec 2026 22:01:11 GMT  
		Size: 74.5 KB (74538 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa408b325bbf59e5d7c80ae2e5bbab6217ce68007eadfffb6f946b8565764aed`  
		Last Modified: Mon, 28 Dec 2026 22:01:11 GMT  
		Size: 1.0 KB (1046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08b3cfbf0a3188a4e3b4c4e3f3a3bdfede4b83ba7fd46b1ed0c4f1f1f6c36c7a`  
		Last Modified: Mon, 28 Dec 2026 22:01:12 GMT  
		Size: 1.7 KB (1708 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kibana:9.5.9` - unknown; unknown

```console
$ docker pull kibana@sha256:a93eec50bcada876de3c531b9c224919662817c2ba4451f5df87c62c608964b1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.2 MB (6158265 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:487b3151e5d46f70084220768f074365de37190c6ec3bc5124eff8ac22e60bdb`

```dockerfile
```

-	Layers:
	-	`sha256:9559de991e38852b3c8fb080914e77eaa2347dc7157eb02038d5fd63aa751b6e`  
		Last Modified: Mon, 28 Dec 2026 22:01:08 GMT  
		Size: 6.1 MB (6115011 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7e2f3185356b0db256c3543bc9206e6c9654d79a41978c78f3ef567e164b889d`  
		Last Modified: Mon, 28 Dec 2026 22:01:07 GMT  
		Size: 43.3 KB (43254 bytes)  
		MIME: application/vnd.in-toto+json

### `kibana:9.5.9` - linux; arm64 variant v8

```console
$ docker pull kibana@sha256:cbd696ad6422dd390a4687ec4bf231fc1d2e12247df6d45e67348f87c14bf3a9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **551.7 MB (551695966 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:38083938eaf277b58e5d723546a93783f4369f383f9e461b9488779f87a86a07`
-	Entrypoint: `["\/bin\/tini","--"]`
-	Default Command: `["\/usr\/local\/bin\/kibana-docker"]`

```dockerfile
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL maintainer="Red Hat, Inc."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL vendor="Red Hat, Inc."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL io.openshift.expose-services=""
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL io.openshift.tags="minimal rhel9"
# Wed, 23 Dec 2026 07:33:57 GMT
ENV container oci
# Wed, 23 Dec 2026 07:33:58 GMT
COPY dir:17a3f5c7a298dfd30c47529a3157f1486dac5e13e9541a993a50176bf23f028d in /      
# Wed, 23 Dec 2026 07:33:58 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Wed, 23 Dec 2026 07:33:59 GMT
CMD ["/bin/bash"]
# Wed, 23 Dec 2026 07:33:59 GMT
COPY dir:2723176dc0bec525ff9a1896138baddaa27c39b88a3aed25df362a9bc32907f0 in /usr/share/buildinfo/      
# Wed, 23 Dec 2026 07:33:59 GMT
COPY dir:2723176dc0bec525ff9a1896138baddaa27c39b88a3aed25df362a9bc32907f0 in /root/buildinfo/      
# Wed, 23 Dec 2026 07:33:59 GMT
LABEL "org.opencontainers.image.created"="2026-12-23T07:33:35Z" "org.opencontainers.image.revision"="3f788d77853060ef9f1c955b923535369c85d5cb" "build-date"="2026-12-23T07:33:35Z" "architecture"="aarch64" "vcs-ref"="3f788d77853060ef9f1c955b923535369c85d5cb" "vcs-type"="git" "release"="1798010985"org.opencontainers.image.created=2026-12-23T07:33:35Z,org.opencontainers.image.revision=3f788d77853060ef9f1c955b923535369c85d5cb
# Mon, 28 Dec 2026 21:49:40 GMT
EXPOSE map[5601/tcp:{}]
# Mon, 28 Dec 2026 21:49:40 GMT
RUN microdnf install --setopt=tsflags=nodocs -y       fontconfig liberation-fonts-common freetype shadow-utils nss findutils &&       microdnf clean all # buildkit
# Mon, 28 Dec 2026 21:56:07 GMT
COPY --chown=1000:0 /usr/share/kibana /usr/share/kibana # buildkit
# Mon, 28 Dec 2026 21:56:07 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Mon, 28 Dec 2026 21:56:07 GMT
COPY --chown=0:0 /usr/share/fonts/local/NotoSansCJK-Regular.ttc /usr/share/fonts/local/NotoSansCJK-Regular.ttc # buildkit
# Mon, 28 Dec 2026 21:56:07 GMT
RUN fc-cache -v # buildkit
# Mon, 28 Dec 2026 21:56:07 GMT
WORKDIR /usr/share/kibana
# Mon, 28 Dec 2026 21:56:08 GMT
RUN ln -s /usr/share/kibana /opt/kibana # buildkit
# Mon, 28 Dec 2026 21:56:08 GMT
ENV ELASTIC_CONTAINER=true
# Mon, 28 Dec 2026 21:56:08 GMT
ENV PATH=/usr/share/kibana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 21:56:08 GMT
COPY --chown=1000:0 config/kibana.yml /usr/share/kibana/config/kibana.yml # buildkit
# Mon, 28 Dec 2026 21:56:08 GMT
COPY bin/kibana-docker /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 21:56:08 GMT
RUN chmod g+ws /usr/share/kibana &&     find /usr/share/kibana -gid 0 -and -not -perm /g+w -exec chmod g+w {} \; # buildkit
# Mon, 28 Dec 2026 21:56:09 GMT
RUN find / -xdev -perm -4000 -exec chmod u-s {} + # buildkit
# Mon, 28 Dec 2026 21:56:10 GMT
RUN groupadd --gid 1000 kibana &&     useradd --uid 1000 --gid 1000 -G 0       --home-dir /usr/share/kibana --no-create-home       kibana # buildkit
# Mon, 28 Dec 2026 21:56:10 GMT
LABEL org.label-schema.build-date=2026-12-17T13:46:21.401Z org.label-schema.license=Elastic License org.label-schema.name=Kibana org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/kibana org.label-schema.usage=https://www.elastic.co/guide/en/kibana/reference/index.html org.label-schema.vcs-ref=9be5973c83dbe60a976206d3018bd7fd6ee252e4 org.label-schema.vcs-url=https://github.com/elastic/kibana org.label-schema.vendor=Elastic org.label-schema.version=9.5.9 org.opencontainers.image.created=2026-12-17T13:46:21.401Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/kibana/reference/index.html org.opencontainers.image.licenses=Elastic License org.opencontainers.image.revision=9be5973c83dbe60a976206d3018bd7fd6ee252e4 org.opencontainers.image.source=https://github.com/elastic/kibana org.opencontainers.image.title=Kibana org.opencontainers.image.url=https://www.elastic.co/products/kibana org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.5.9
# Mon, 28 Dec 2026 21:56:10 GMT
LABEL name=Kibana maintainer=infra@elastic.co vendor=Elastic version=9.5.9 release=1 summary=Kibana description=Your window into the Elastic Stack.
# Mon, 28 Dec 2026 21:56:10 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Mon, 28 Dec 2026 21:56:10 GMT
ENTRYPOINT ["/bin/tini" "--"]
# Mon, 28 Dec 2026 21:56:10 GMT
CMD ["/usr/local/bin/kibana-docker"]
# Mon, 28 Dec 2026 21:56:10 GMT
USER 1000
```

-	Layers:
	-	`sha256:e3d9ba6a792b4462fb9f0d65c4fc53b5cb661afe686935a2a4297ad1be1970fd`  
		Last Modified: Wed, 23 Dec 2026 09:53:01 GMT  
		Size: 38.8 MB (38778551 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08ae532dedaf8e6c4109f6b26fbede3a6d49f0aac6215f574a2617b5e8092807`  
		Last Modified: Mon, 28 Dec 2026 21:58:01 GMT  
		Size: 19.3 MB (19269545 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de4dfc6b1ae448dbe1397c706bb7b082255917e8b56551c68735c6418cafaa60`  
		Last Modified: Mon, 28 Dec 2026 21:58:09 GMT  
		Size: 477.1 MB (477090785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb3c74b5dbb2bbf8a96079ceb1ee35267e5c4f2dcef0225e98055d00779713f7`  
		Last Modified: Mon, 28 Dec 2026 21:58:00 GMT  
		Size: 9.1 KB (9101 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b84860356d3566ea2c8c0995c09ee9fd75ef24f9a77ccdb6fb87f874724005b`  
		Last Modified: Mon, 28 Dec 2026 21:58:01 GMT  
		Size: 16.5 MB (16460493 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e01e896258296ca019d53fc3ac71d8b59609533561a5f2c3f5f30a802689fc4`  
		Last Modified: Mon, 28 Dec 2026 21:58:01 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b9e69eb6af02019a81a2d813bc025d682107c8a319727ec38b7aa707840bd07`  
		Last Modified: Mon, 28 Dec 2026 21:58:02 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ecc384ff59238bd2026a9ad48f30492a6a4f8db57069516f7a5ec28ab516121d`  
		Last Modified: Mon, 28 Dec 2026 21:58:02 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3bc4f3e39ed97b33e0eaa5c653fc517771ab15ae7b0956adadb7447622c1772`  
		Last Modified: Mon, 28 Dec 2026 21:58:02 GMT  
		Size: 5.0 KB (5009 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3f0dcd9c55643b364d594f38729cf7ce43a8fc35fb737fed7ccfad3bb268ade`  
		Last Modified: Mon, 28 Dec 2026 21:58:03 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4915af8621b8befc9032d138ece89345ba08b552a93fdc16a30edb8a1506ae`  
		Last Modified: Mon, 28 Dec 2026 21:58:03 GMT  
		Size: 73.5 KB (73545 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca713897822cdd43f73e5b09b0fc4d6d7a494f529d112a53e037bc9853ba58dd`  
		Last Modified: Mon, 28 Dec 2026 21:58:03 GMT  
		Size: 1.0 KB (1044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f3a5b79bc3771e0f9aab849fb700d4462db71c3a1c2f082aaa397ee25c99390`  
		Last Modified: Mon, 28 Dec 2026 21:58:05 GMT  
		Size: 1.7 KB (1708 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kibana:9.5.9` - unknown; unknown

```console
$ docker pull kibana@sha256:3de70c162d7dee3fd9706d31b28e297efc00f900ef325209aa90358e82e92ee7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.2 MB (6154500 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:87c514d9628449947fb647b3b6b71df3ddac44ed1073adcb8da2f555aadbb1d4`

```dockerfile
```

-	Layers:
	-	`sha256:d3f971a7ef8b6795c8375623cc541ffc8ac9e1c21e8d1b2b6f5236bc344c5ed9`  
		Last Modified: Mon, 28 Dec 2026 21:58:00 GMT  
		Size: 6.1 MB (6110989 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b49bcd49b1189325ca6aebb27af3be9d83849e2b483380faaa46a3dd7911a027`  
		Last Modified: Mon, 28 Dec 2026 21:58:00 GMT  
		Size: 43.5 KB (43511 bytes)  
		MIME: application/vnd.in-toto+json

## `kibana:9.6.0`

```console
$ docker pull kibana@sha256:764a4b8fbc5b25086df5c7d9cadb41d32d6b701a69a48c8296358d6881dbcd68
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kibana:9.6.0` - linux; amd64

```console
$ docker pull kibana@sha256:4d4e7e3addb67bb0c21602937ddc3e2e14b798b7d4237fd638c7603482d07e6f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **556.3 MB (556345608 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d1a9dd774d944cb7a0dbd0ebeaf21dccec6d58239f4ed7a29359f6cd8d6f9600`
-	Entrypoint: `["\/bin\/tini","--"]`
-	Default Command: `["\/usr\/local\/bin\/kibana-docker"]`

```dockerfile
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL maintainer="Red Hat, Inc."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL vendor="Red Hat, Inc."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL io.openshift.expose-services=""
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL io.openshift.tags="minimal rhel9"
# Wed, 23 Dec 2026 07:31:18 GMT
ENV container oci
# Wed, 23 Dec 2026 07:31:19 GMT
COPY dir:29db2d2b79cfd6de3042c74ec749d5593d91365014a0536c93a5da8f78bce4a2 in /      
# Wed, 23 Dec 2026 07:31:19 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Wed, 23 Dec 2026 07:31:19 GMT
CMD ["/bin/bash"]
# Wed, 23 Dec 2026 07:31:19 GMT
COPY dir:833d38a13a7d0d8a69f409e8c4f5eb6abee4fa0e8f0c41f0a065543c0d4c6365 in /usr/share/buildinfo/      
# Wed, 23 Dec 2026 07:31:19 GMT
COPY dir:833d38a13a7d0d8a69f409e8c4f5eb6abee4fa0e8f0c41f0a065543c0d4c6365 in /root/buildinfo/      
# Wed, 23 Dec 2026 07:31:20 GMT
LABEL "org.opencontainers.image.created"="2026-12-23T07:30:59Z" "org.opencontainers.image.revision"="3f788d77853060ef9f1c955b923535369c85d5cb" "build-date"="2026-12-23T07:30:59Z" "architecture"="x86_64" "vcs-ref"="3f788d77853060ef9f1c955b923535369c85d5cb" "vcs-type"="git" "release"="1798010985"org.opencontainers.image.created=2026-12-23T07:30:59Z,org.opencontainers.image.revision=3f788d77853060ef9f1c955b923535369c85d5cb
# Mon, 28 Dec 2026 21:51:24 GMT
EXPOSE map[5601/tcp:{}]
# Mon, 28 Dec 2026 21:51:24 GMT
RUN microdnf install --setopt=tsflags=nodocs -y       fontconfig liberation-fonts-common freetype shadow-utils nss findutils &&       microdnf clean all # buildkit
# Mon, 28 Dec 2026 21:59:29 GMT
COPY --chown=1000:0 /usr/share/kibana /usr/share/kibana # buildkit
# Mon, 28 Dec 2026 21:59:29 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Mon, 28 Dec 2026 21:59:29 GMT
COPY --chown=0:0 /usr/share/fonts/local/NotoSansCJK-Regular.ttc /usr/share/fonts/local/NotoSansCJK-Regular.ttc # buildkit
# Mon, 28 Dec 2026 21:59:30 GMT
RUN fc-cache -v # buildkit
# Mon, 28 Dec 2026 21:59:30 GMT
WORKDIR /usr/share/kibana
# Mon, 28 Dec 2026 21:59:30 GMT
RUN ln -s /usr/share/kibana /opt/kibana # buildkit
# Mon, 28 Dec 2026 21:59:30 GMT
ENV ELASTIC_CONTAINER=true
# Mon, 28 Dec 2026 21:59:30 GMT
ENV PATH=/usr/share/kibana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 21:59:30 GMT
COPY --chown=1000:0 config/kibana.yml /usr/share/kibana/config/kibana.yml # buildkit
# Mon, 28 Dec 2026 21:59:30 GMT
COPY bin/kibana-docker /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 21:59:30 GMT
RUN chmod g+ws /usr/share/kibana &&     find /usr/share/kibana -gid 0 -and -not -perm /g+w -exec chmod g+w {} \; # buildkit
# Mon, 28 Dec 2026 21:59:31 GMT
RUN find / -xdev -perm -4000 -exec chmod u-s {} + # buildkit
# Mon, 28 Dec 2026 21:59:31 GMT
RUN groupadd --gid 1000 kibana &&     useradd --uid 1000 --gid 1000 -G 0       --home-dir /usr/share/kibana --no-create-home       kibana # buildkit
# Mon, 28 Dec 2026 21:59:31 GMT
LABEL org.label-schema.build-date=2026-12-01T17:33:44.534Z org.label-schema.license=Elastic License org.label-schema.name=Kibana org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/kibana org.label-schema.usage=https://www.elastic.co/guide/en/kibana/reference/index.html org.label-schema.vcs-ref=7cd2c77d4e30b20bab895da66b523614d1df4931 org.label-schema.vcs-url=https://github.com/elastic/kibana org.label-schema.vendor=Elastic org.label-schema.version=9.6.0 org.opencontainers.image.created=2026-12-01T17:33:44.534Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/kibana/reference/index.html org.opencontainers.image.licenses=Elastic License org.opencontainers.image.revision=7cd2c77d4e30b20bab895da66b523614d1df4931 org.opencontainers.image.source=https://github.com/elastic/kibana org.opencontainers.image.title=Kibana org.opencontainers.image.url=https://www.elastic.co/products/kibana org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.6.0
# Mon, 28 Dec 2026 21:59:31 GMT
LABEL name=Kibana maintainer=infra@elastic.co vendor=Elastic version=9.6.0 release=1 summary=Kibana description=Your window into the Elastic Stack.
# Mon, 28 Dec 2026 21:59:31 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Mon, 28 Dec 2026 21:59:31 GMT
ENTRYPOINT ["/bin/tini" "--"]
# Mon, 28 Dec 2026 21:59:31 GMT
CMD ["/usr/local/bin/kibana-docker"]
# Mon, 28 Dec 2026 21:59:31 GMT
USER 1000
```

-	Layers:
	-	`sha256:616e3792f61a973b8b8212a3c802ef2ff0427973a75c0c8e9d916157b5188798`  
		Last Modified: Wed, 23 Dec 2026 09:31:38 GMT  
		Size: 40.6 MB (40649542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de96721c97bcf9e7b8903bec392f722d56389e6e66dc47f345a467a681f9ca6c`  
		Last Modified: Mon, 28 Dec 2026 22:01:26 GMT  
		Size: 19.3 MB (19330160 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42315e4885443a2c36774502272cb8797f97cf62f1fea0d10ddec64e6502d48a`  
		Last Modified: Mon, 28 Dec 2026 22:01:34 GMT  
		Size: 479.8 MB (479807284 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39b4e49fd0c62242df3a558ceb6105e062c27609d9e39fdb1124050e0ffc85f1`  
		Last Modified: Mon, 28 Dec 2026 22:01:25 GMT  
		Size: 9.5 KB (9531 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c176b6ddcd2d9249eb27a3ad7d09bc01d3dfc3638b8bda172ea8c847d3c0044e`  
		Last Modified: Mon, 28 Dec 2026 22:01:26 GMT  
		Size: 16.5 MB (16460487 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22db587e44b62dda6dd7ed45484cd4d53da38971b11411ab9ad0fa6378106bab`  
		Last Modified: Mon, 28 Dec 2026 22:01:26 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74efbf7cba887e391fa3dec205e1d954f52425654dcadf2a0b59df07a66064fa`  
		Last Modified: Mon, 28 Dec 2026 22:01:27 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e10c9a538449ff1d92756017894e5b64f3e9b8e79128cd658b4ed121c5d19454`  
		Last Modified: Mon, 28 Dec 2026 22:01:27 GMT  
		Size: 395.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9a9475d7d074eb1a9d921abf7a12da5790f71a56959528d88653d05fabff506`  
		Last Modified: Mon, 28 Dec 2026 22:01:28 GMT  
		Size: 5.1 KB (5133 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad31d5859565cd7ee08188d2be7f40b190fac16686c661153a6004cfb78604fb`  
		Last Modified: Mon, 28 Dec 2026 22:01:28 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84abbe414d3367f2995a3747d6393d6f581da428ea6e546fe0a78bc91e31f3c2`  
		Last Modified: Mon, 28 Dec 2026 22:01:29 GMT  
		Size: 74.5 KB (74537 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd5725d4dfe5d15d221984817619191bd0db45211478f021d5364f05240b6ffd`  
		Last Modified: Mon, 28 Dec 2026 22:01:29 GMT  
		Size: 1.0 KB (1046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3623c69919e6e7ce684054822c25052f69b953d6f5d669d26eda22bbc21631f0`  
		Last Modified: Mon, 28 Dec 2026 22:01:29 GMT  
		Size: 1.7 KB (1705 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kibana:9.6.0` - unknown; unknown

```console
$ docker pull kibana@sha256:153e955177dacce58163a1e205fe7480e1184d231362665e7373a10af05f73fd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.2 MB (6169105 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7d991c5cec2b168dfe3fda2c2eba8bbc9f0ee103e79867349bc66b60102d2770`

```dockerfile
```

-	Layers:
	-	`sha256:b64b7e0920f000511b2dff772dfe634fc35fde85d169bdd2e16912cbdedd0828`  
		Last Modified: Mon, 28 Dec 2026 22:01:25 GMT  
		Size: 6.1 MB (6125880 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c45856b26c623e9aa5f07be90e015cb89cfa079ce1c114c9ecb8a92afccbdc9c`  
		Last Modified: Mon, 28 Dec 2026 22:01:25 GMT  
		Size: 43.2 KB (43225 bytes)  
		MIME: application/vnd.in-toto+json

### `kibana:9.6.0` - linux; arm64 variant v8

```console
$ docker pull kibana@sha256:4f721101f2aeddd20ab5adc494c313568ddd0c0aca3a0c8954462d440acd9799
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **567.1 MB (567099020 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5b8de50706ef6ae26bc95b0d6aa4ea9b92d1c1b23aaf8862806691d3294008de`
-	Entrypoint: `["\/bin\/tini","--"]`
-	Default Command: `["\/usr\/local\/bin\/kibana-docker"]`

```dockerfile
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL maintainer="Red Hat, Inc."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL vendor="Red Hat, Inc."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL io.openshift.expose-services=""
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL io.openshift.tags="minimal rhel9"
# Wed, 23 Dec 2026 07:33:57 GMT
ENV container oci
# Wed, 23 Dec 2026 07:33:58 GMT
COPY dir:17a3f5c7a298dfd30c47529a3157f1486dac5e13e9541a993a50176bf23f028d in /      
# Wed, 23 Dec 2026 07:33:58 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Wed, 23 Dec 2026 07:33:59 GMT
CMD ["/bin/bash"]
# Wed, 23 Dec 2026 07:33:59 GMT
COPY dir:2723176dc0bec525ff9a1896138baddaa27c39b88a3aed25df362a9bc32907f0 in /usr/share/buildinfo/      
# Wed, 23 Dec 2026 07:33:59 GMT
COPY dir:2723176dc0bec525ff9a1896138baddaa27c39b88a3aed25df362a9bc32907f0 in /root/buildinfo/      
# Wed, 23 Dec 2026 07:33:59 GMT
LABEL "org.opencontainers.image.created"="2026-12-23T07:33:35Z" "org.opencontainers.image.revision"="3f788d77853060ef9f1c955b923535369c85d5cb" "build-date"="2026-12-23T07:33:35Z" "architecture"="aarch64" "vcs-ref"="3f788d77853060ef9f1c955b923535369c85d5cb" "vcs-type"="git" "release"="1798010985"org.opencontainers.image.created=2026-12-23T07:33:35Z,org.opencontainers.image.revision=3f788d77853060ef9f1c955b923535369c85d5cb
# Mon, 28 Dec 2026 21:49:46 GMT
EXPOSE map[5601/tcp:{}]
# Mon, 28 Dec 2026 21:49:46 GMT
RUN microdnf install --setopt=tsflags=nodocs -y       fontconfig liberation-fonts-common freetype shadow-utils nss findutils &&       microdnf clean all # buildkit
# Mon, 28 Dec 2026 21:56:10 GMT
COPY --chown=1000:0 /usr/share/kibana /usr/share/kibana # buildkit
# Mon, 28 Dec 2026 21:56:11 GMT
COPY --chown=0:0 /bin/tini /bin/tini # buildkit
# Mon, 28 Dec 2026 21:56:11 GMT
COPY --chown=0:0 /usr/share/fonts/local/NotoSansCJK-Regular.ttc /usr/share/fonts/local/NotoSansCJK-Regular.ttc # buildkit
# Mon, 28 Dec 2026 21:56:11 GMT
RUN fc-cache -v # buildkit
# Mon, 28 Dec 2026 21:56:11 GMT
WORKDIR /usr/share/kibana
# Mon, 28 Dec 2026 21:56:11 GMT
RUN ln -s /usr/share/kibana /opt/kibana # buildkit
# Mon, 28 Dec 2026 21:56:11 GMT
ENV ELASTIC_CONTAINER=true
# Mon, 28 Dec 2026 21:56:11 GMT
ENV PATH=/usr/share/kibana/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 21:56:11 GMT
COPY --chown=1000:0 config/kibana.yml /usr/share/kibana/config/kibana.yml # buildkit
# Mon, 28 Dec 2026 21:56:11 GMT
COPY bin/kibana-docker /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 21:56:12 GMT
RUN chmod g+ws /usr/share/kibana &&     find /usr/share/kibana -gid 0 -and -not -perm /g+w -exec chmod g+w {} \; # buildkit
# Mon, 28 Dec 2026 21:56:13 GMT
RUN find / -xdev -perm -4000 -exec chmod u-s {} + # buildkit
# Mon, 28 Dec 2026 21:56:13 GMT
RUN groupadd --gid 1000 kibana &&     useradd --uid 1000 --gid 1000 -G 0       --home-dir /usr/share/kibana --no-create-home       kibana # buildkit
# Mon, 28 Dec 2026 21:56:13 GMT
LABEL org.label-schema.build-date=2026-12-01T17:33:44.534Z org.label-schema.license=Elastic License org.label-schema.name=Kibana org.label-schema.schema-version=1.0 org.label-schema.url=https://www.elastic.co/products/kibana org.label-schema.usage=https://www.elastic.co/guide/en/kibana/reference/index.html org.label-schema.vcs-ref=7cd2c77d4e30b20bab895da66b523614d1df4931 org.label-schema.vcs-url=https://github.com/elastic/kibana org.label-schema.vendor=Elastic org.label-schema.version=9.6.0 org.opencontainers.image.created=2026-12-01T17:33:44.534Z org.opencontainers.image.documentation=https://www.elastic.co/guide/en/kibana/reference/index.html org.opencontainers.image.licenses=Elastic License org.opencontainers.image.revision=7cd2c77d4e30b20bab895da66b523614d1df4931 org.opencontainers.image.source=https://github.com/elastic/kibana org.opencontainers.image.title=Kibana org.opencontainers.image.url=https://www.elastic.co/products/kibana org.opencontainers.image.vendor=Elastic org.opencontainers.image.version=9.6.0
# Mon, 28 Dec 2026 21:56:13 GMT
LABEL name=Kibana maintainer=infra@elastic.co vendor=Elastic version=9.6.0 release=1 summary=Kibana description=Your window into the Elastic Stack.
# Mon, 28 Dec 2026 21:56:13 GMT
RUN mkdir /licenses && ln LICENSE.txt /licenses/LICENSE # buildkit
# Mon, 28 Dec 2026 21:56:13 GMT
ENTRYPOINT ["/bin/tini" "--"]
# Mon, 28 Dec 2026 21:56:13 GMT
CMD ["/usr/local/bin/kibana-docker"]
# Mon, 28 Dec 2026 21:56:13 GMT
USER 1000
```

-	Layers:
	-	`sha256:e3d9ba6a792b4462fb9f0d65c4fc53b5cb661afe686935a2a4297ad1be1970fd`  
		Last Modified: Wed, 23 Dec 2026 09:53:01 GMT  
		Size: 38.8 MB (38778551 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9833e4c33dbde0c1ad8f6ae23605da20ee94d4991375bd0a3aa51f55e48a519`  
		Last Modified: Mon, 28 Dec 2026 21:58:20 GMT  
		Size: 19.3 MB (19269551 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3a751d09e15688eae62d0ef6cc36b12cb2e3040683f79680acdd64973f88424`  
		Last Modified: Mon, 28 Dec 2026 21:58:29 GMT  
		Size: 492.5 MB (492493719 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ffcf747d906d7a982778a743c90aca8d584c4a991c15fc605995857b0d452ab`  
		Last Modified: Mon, 28 Dec 2026 21:58:19 GMT  
		Size: 9.1 KB (9100 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a89cc04d2cac6e9903f4c12703271d377adef36aae0fb31341d091e6c05bda8`  
		Last Modified: Mon, 28 Dec 2026 21:58:20 GMT  
		Size: 16.5 MB (16460484 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c504886d468b6a631fb9a40672f5b06f61edb29d22167652bc27ff9bd167a69c`  
		Last Modified: Mon, 28 Dec 2026 21:58:21 GMT  
		Size: 5.2 KB (5228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bef3c5b765a0ba0bbd88a92ce60201ea71977432e3a599f0343dce9ea2a426f1`  
		Last Modified: Mon, 28 Dec 2026 21:58:22 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79bdf24fca039c38aaef64438020d46b632559d15411ec29173c4850b8b8c066`  
		Last Modified: Mon, 28 Dec 2026 21:58:22 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27e5d6984f30e1226800ce8fbd80517aaf7f2dea2ec0c781b183f1e02d1cdd94`  
		Last Modified: Mon, 28 Dec 2026 21:58:22 GMT  
		Size: 5.1 KB (5136 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cded3fab6e47894345fcc644d946c2951ddac00320cc1653a6392f039815ce5`  
		Last Modified: Mon, 28 Dec 2026 21:58:23 GMT  
		Size: 398.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b25ce7bebf92a040427bdd592bbdb28b1dfb52cfc9755ecb02de8adefb1eac3b`  
		Last Modified: Mon, 28 Dec 2026 21:58:23 GMT  
		Size: 73.5 KB (73545 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb47e7b84fe322e318276506c11ba551def4cb86f701623b4b298db8608ed3ef`  
		Last Modified: Mon, 28 Dec 2026 21:58:23 GMT  
		Size: 1.0 KB (1044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f92164d0ac9ca7c6e5cef84496c22e615a429837d7ab2514f28b0ec3e27c6dd`  
		Last Modified: Mon, 28 Dec 2026 21:58:24 GMT  
		Size: 1.7 KB (1705 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kibana:9.6.0` - unknown; unknown

```console
$ docker pull kibana@sha256:4684b0e7551ca16002c33aa134ac95daf206d1ce3b47c87db5392a843f3e192f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.2 MB (6165341 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ebf89c0372b020488a9327465e8246ea7a321dcb902b5aa210a17f373e6648dc`

```dockerfile
```

-	Layers:
	-	`sha256:41d7796f2826007f7e809f3d3a2a7e0da8a1ee641de4e1fdebad03b870222616`  
		Last Modified: Mon, 28 Dec 2026 21:58:20 GMT  
		Size: 6.1 MB (6121858 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:de8ff65cae63a4f2ec8ec58e72db03783bc2578deae3ae6267c09c3d9e9c5b72`  
		Last Modified: Mon, 28 Dec 2026 21:58:19 GMT  
		Size: 43.5 KB (43483 bytes)  
		MIME: application/vnd.in-toto+json
