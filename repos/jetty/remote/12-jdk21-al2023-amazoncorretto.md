## `jetty:12-jdk21-al2023-amazoncorretto`

```console
$ docker pull jetty@sha256:35bec7e3ede1b5bf5239ce40d2504956669282a283464ed92244cd4e47ab249e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `jetty:12-jdk21-al2023-amazoncorretto` - linux; amd64

```console
$ docker pull jetty@sha256:be968bbef8cf7437a013fdbdbcc2df5242cb12f86a434f10cd6c94f3ab2e0f7c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **303.9 MB (303945128 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c18d022bdda1b40d2c4f2783cece330f05973ca110417c63d3c06e85e2513a8f`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["java","-jar","\/usr\/local\/jetty\/start.jar"]`

```dockerfile
# Fri, 11 Dec 2026 23:58:59 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:58:59 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:10:28 GMT
ARG version=21.0.13.1.2-1
# Sat, 12 Dec 2026 00:10:28 GMT
ARG resource_version=21.0.13.1.2
# Sat, 12 Dec 2026 00:10:28 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:10:28 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:10:28 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:10:28 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Sat, 12 Dec 2026 00:20:08 GMT
ENV JETTY_VERSION=12.1.16
# Sat, 12 Dec 2026 00:20:08 GMT
ENV JETTY_HOME=/usr/local/jetty
# Sat, 12 Dec 2026 00:20:08 GMT
ENV JETTY_BASE=/var/lib/jetty
# Sat, 12 Dec 2026 00:20:08 GMT
ENV TMPDIR=/tmp/jetty
# Sat, 12 Dec 2026 00:20:08 GMT
ENV PATH=/usr/local/jetty/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 12 Dec 2026 00:20:08 GMT
ENV JETTY_TGZ_URL=https://repo1.maven.org/maven2/org/eclipse/jetty/jetty-home/12.1.16/jetty-home-12.1.16.tar.gz
# Sat, 12 Dec 2026 00:20:08 GMT
ENV JETTY_GPG_KEYS=AED5EE6C45D0FE8D5D1B164F27DED4BF6216DB8F 	2A684B57436A81FA8706B53C61C3351A438A3B7D 	5989BAF76217B843D66BE55B2D0E1FB8FE4B68B4 	B59B67FD7904984367F931800818D9D68FB67BAC 	BFBB21C246D7776836287A48A04E0C74ABB35FEA 	8B096546B1A8F02656B15D3B1677D141BCF3584D 	F254B35617DC255D9344BCFA873A8E86B4372146 	716EE302674CDBB2E660E1B44DB5EA09F2E3C800 	CD38A1DADA3413BE96DF547F3D146A4A1C58367E 	75DE085F73C1223260663C245663FB7A8FF7E348
# Sat, 12 Dec 2026 00:20:08 GMT
RUN set -xe ; 	mkdir -p $TMPDIR ; 	yum install -y shadow-utils tar xz gzip which && yum clean all ; 	command -v dnf && dnf swap -y gnupg2-minimal gnupg2-full && dnf clean all ; 	export GNUPGHOME=/jetty-keys ; 	mkdir -p "$GNUPGHOME" ; 	for key in $JETTY_GPG_KEYS; do 		gpg --batch --keyserver "hkps://keyserver.ubuntu.com" --recv-keys "$key"; 	done ; 	mkdir -p "$JETTY_HOME" ; 	cd $JETTY_HOME ; 	curl -SL "$JETTY_TGZ_URL" -o jetty.tar.gz ; 	curl -SL "$JETTY_TGZ_URL.asc" -o jetty.tar.gz.asc ; 	gpg --batch --verify jetty.tar.gz.asc jetty.tar.gz ; 	tar -xvf jetty.tar.gz --strip-components=1 ; 	sed -i '/jetty-logging/d' etc/jetty.conf ; 	mkdir -p "$JETTY_BASE" ; 	cd $JETTY_BASE ; 	case "$JETTY_VERSION" in 		"12."*) START_MODULES="server,http,ext,resources" ;; 		*) START_MODULES="server,http,deploy,ext,resources,jsp,jstl,websocket" ;; 	esac ; 	java -jar "$JETTY_HOME/start.jar" --create-startd 		--add-to-start="$START_MODULES" ; 	groupadd -r jetty && useradd -r -g jetty jetty ; 	chown -R jetty:jetty "$JETTY_HOME" "$JETTY_BASE" "$TMPDIR" ; 	usermod -d $JETTY_BASE jetty ; 	rm -rf /tmp/hsperfdata_root ; 	rm -fr $JETTY_HOME/jetty.tar.gz* ; 	rm -fr /jetty-keys $GNUPGHOME ; 	rm -rf /tmp/hsperfdata_root ; 	java -jar "$JETTY_HOME/start.jar" --list-config ; # buildkit
# Sat, 12 Dec 2026 00:20:08 GMT
WORKDIR /var/lib/jetty
# Sat, 12 Dec 2026 00:20:08 GMT
COPY docker-entrypoint.sh generate-jetty-start.sh / # buildkit
# Sat, 12 Dec 2026 00:20:08 GMT
USER jetty
# Sat, 12 Dec 2026 00:20:08 GMT
EXPOSE map[8080/tcp:{}]
# Sat, 12 Dec 2026 00:20:08 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Sat, 12 Dec 2026 00:20:08 GMT
CMD ["java" "-jar" "/usr/local/jetty/start.jar"]
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e573f6e7e9a981948e19c58c4e5c2f44fc0af6c916390cc22ccdc9603c09d6b`  
		Last Modified: Sat, 12 Dec 2026 00:10:51 GMT  
		Size: 170.7 MB (170740696 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd237aeb7cba51f810ce990b0d8c7609272230e202ad586e8604528613e2aad3`  
		Last Modified: Sat, 12 Dec 2026 00:20:27 GMT  
		Size: 78.6 MB (78578665 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:684b1ec6207e81a6b0ac400d339d5ae760602d01f940982e3e1605c399a1ef37`  
		Last Modified: Sat, 12 Dec 2026 00:20:25 GMT  
		Size: 1.8 KB (1844 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `jetty:12-jdk21-al2023-amazoncorretto` - unknown; unknown

```console
$ docker pull jetty@sha256:8aec67f693d461929479f105c206f430a068383b32639c39bb63d7e5a09a8fff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 MB (8713330 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d654fab2c88c4bf17a036b1227429047d317f059bc4d4627bc34377efe1cb91c`

```dockerfile
```

-	Layers:
	-	`sha256:7fb4c2824e3c12af9fd136ac8540c25b89c34490c25ef766dbd467a403bf9dc7`  
		Last Modified: Sat, 12 Dec 2026 00:20:26 GMT  
		Size: 8.7 MB (8694630 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b4a1aaa55a62dc8c41678c0e828b88777c6991b8f07ad57a6553293c2ca8e9a5`  
		Last Modified: Sat, 12 Dec 2026 00:20:25 GMT  
		Size: 18.7 KB (18700 bytes)  
		MIME: application/vnd.in-toto+json

### `jetty:12-jdk21-al2023-amazoncorretto` - linux; arm64 variant v8

```console
$ docker pull jetty@sha256:c0ea2a3a1362a4d562e65cc728f1b710f80ed8e26e9eec1d3e16998b1c78f9cb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **301.0 MB (301033318 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9cdac69c3179f5dfe969e5a87d7d83c02fba91cd2ff1fd0a73167a4c1685555`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["java","-jar","\/usr\/local\/jetty\/start.jar"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:51 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:51 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:11:26 GMT
ARG version=21.0.13.1.2-1
# Sat, 12 Dec 2026 00:11:26 GMT
ARG resource_version=21.0.13.1.2
# Sat, 12 Dec 2026 00:11:26 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:11:26 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:11:26 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:11:26 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Sat, 12 Dec 2026 00:21:23 GMT
ENV JETTY_VERSION=12.1.16
# Sat, 12 Dec 2026 00:21:23 GMT
ENV JETTY_HOME=/usr/local/jetty
# Sat, 12 Dec 2026 00:21:23 GMT
ENV JETTY_BASE=/var/lib/jetty
# Sat, 12 Dec 2026 00:21:23 GMT
ENV TMPDIR=/tmp/jetty
# Sat, 12 Dec 2026 00:21:23 GMT
ENV PATH=/usr/local/jetty/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 12 Dec 2026 00:21:23 GMT
ENV JETTY_TGZ_URL=https://repo1.maven.org/maven2/org/eclipse/jetty/jetty-home/12.1.16/jetty-home-12.1.16.tar.gz
# Sat, 12 Dec 2026 00:21:23 GMT
ENV JETTY_GPG_KEYS=AED5EE6C45D0FE8D5D1B164F27DED4BF6216DB8F 	2A684B57436A81FA8706B53C61C3351A438A3B7D 	5989BAF76217B843D66BE55B2D0E1FB8FE4B68B4 	B59B67FD7904984367F931800818D9D68FB67BAC 	BFBB21C246D7776836287A48A04E0C74ABB35FEA 	8B096546B1A8F02656B15D3B1677D141BCF3584D 	F254B35617DC255D9344BCFA873A8E86B4372146 	716EE302674CDBB2E660E1B44DB5EA09F2E3C800 	CD38A1DADA3413BE96DF547F3D146A4A1C58367E 	75DE085F73C1223260663C245663FB7A8FF7E348
# Sat, 12 Dec 2026 00:21:23 GMT
RUN set -xe ; 	mkdir -p $TMPDIR ; 	yum install -y shadow-utils tar xz gzip which && yum clean all ; 	command -v dnf && dnf swap -y gnupg2-minimal gnupg2-full && dnf clean all ; 	export GNUPGHOME=/jetty-keys ; 	mkdir -p "$GNUPGHOME" ; 	for key in $JETTY_GPG_KEYS; do 		gpg --batch --keyserver "hkps://keyserver.ubuntu.com" --recv-keys "$key"; 	done ; 	mkdir -p "$JETTY_HOME" ; 	cd $JETTY_HOME ; 	curl -SL "$JETTY_TGZ_URL" -o jetty.tar.gz ; 	curl -SL "$JETTY_TGZ_URL.asc" -o jetty.tar.gz.asc ; 	gpg --batch --verify jetty.tar.gz.asc jetty.tar.gz ; 	tar -xvf jetty.tar.gz --strip-components=1 ; 	sed -i '/jetty-logging/d' etc/jetty.conf ; 	mkdir -p "$JETTY_BASE" ; 	cd $JETTY_BASE ; 	case "$JETTY_VERSION" in 		"12."*) START_MODULES="server,http,ext,resources" ;; 		*) START_MODULES="server,http,deploy,ext,resources,jsp,jstl,websocket" ;; 	esac ; 	java -jar "$JETTY_HOME/start.jar" --create-startd 		--add-to-start="$START_MODULES" ; 	groupadd -r jetty && useradd -r -g jetty jetty ; 	chown -R jetty:jetty "$JETTY_HOME" "$JETTY_BASE" "$TMPDIR" ; 	usermod -d $JETTY_BASE jetty ; 	rm -rf /tmp/hsperfdata_root ; 	rm -fr $JETTY_HOME/jetty.tar.gz* ; 	rm -fr /jetty-keys $GNUPGHOME ; 	rm -rf /tmp/hsperfdata_root ; 	java -jar "$JETTY_HOME/start.jar" --list-config ; # buildkit
# Sat, 12 Dec 2026 00:21:23 GMT
WORKDIR /var/lib/jetty
# Sat, 12 Dec 2026 00:21:23 GMT
COPY docker-entrypoint.sh generate-jetty-start.sh / # buildkit
# Sat, 12 Dec 2026 00:21:23 GMT
USER jetty
# Sat, 12 Dec 2026 00:21:23 GMT
EXPOSE map[8080/tcp:{}]
# Sat, 12 Dec 2026 00:21:23 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Sat, 12 Dec 2026 00:21:23 GMT
CMD ["java" "-jar" "/usr/local/jetty/start.jar"]
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e64d90be2ba9dcf05530142a57dc02a22e7d3715209d241a69b2a4c78c56372e`  
		Last Modified: Sat, 12 Dec 2026 00:11:49 GMT  
		Size: 169.0 MB (169032928 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74f5df7369877d0eb9edc6cc283913c561ef4a8735ff1383609fb58fcf985113`  
		Last Modified: Sat, 12 Dec 2026 00:21:45 GMT  
		Size: 78.5 MB (78510720 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93fff9ea73eaee3ae6a5c1a84e7733d2afdbdaf9a116efb7f74398ca82026c7d`  
		Last Modified: Sat, 12 Dec 2026 00:21:42 GMT  
		Size: 1.8 KB (1844 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `jetty:12-jdk21-al2023-amazoncorretto` - unknown; unknown

```console
$ docker pull jetty@sha256:589295e7e8faa90d09140fa5fa0860ec2ed3783160bd16e31f8d3f1b3d4a5f3c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 MB (8712429 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9c4a3ea789e41aa87aa876e048be44fb955ab09b4bbf92d6f245a9dc4f1b3817`

```dockerfile
```

-	Layers:
	-	`sha256:51acf18d6d22d943b3b69c4d3f7aa8fa5bd1e3aaac6792e2aa3af8dd4626d30c`  
		Last Modified: Sat, 12 Dec 2026 00:21:43 GMT  
		Size: 8.7 MB (8693600 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1cb1f5689d62fa2afba5176019171fb9fa711b46aa993a185e7883af4d26e68f`  
		Last Modified: Sat, 12 Dec 2026 00:21:42 GMT  
		Size: 18.8 KB (18829 bytes)  
		MIME: application/vnd.in-toto+json
