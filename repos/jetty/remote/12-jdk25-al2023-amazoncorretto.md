## `jetty:12-jdk25-al2023-amazoncorretto`

```console
$ docker pull jetty@sha256:a9de2bd2ba44cbf92190a02fcb84c202a19ccf6de03eeea22f4b8ab2127fa4a1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `jetty:12-jdk25-al2023-amazoncorretto` - linux; amd64

```console
$ docker pull jetty@sha256:0b8a8bdc9c772d7b9b41e50f9f92fc5e66827bb4e70572aa9984e1c9b2cb3ca2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.8 MB (322775999 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e20ba78f3d61efc109e530ac8fa978a486b9e204a8968ee0ddb65321079d711c`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["java","-jar","\/usr\/local\/jetty\/start.jar"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:38 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:38 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:11:42 GMT
ARG version=25.0.5.1.2-1
# Fri, 04 Dec 2026 03:11:42 GMT
ARG resource_version=25.0.5.1.2
# Fri, 04 Dec 2026 03:11:42 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:11:42 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:11:42 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:11:42 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Fri, 04 Dec 2026 04:10:55 GMT
ENV JETTY_VERSION=12.1.15
# Fri, 04 Dec 2026 04:10:55 GMT
ENV JETTY_HOME=/usr/local/jetty
# Fri, 04 Dec 2026 04:10:55 GMT
ENV JETTY_BASE=/var/lib/jetty
# Fri, 04 Dec 2026 04:10:55 GMT
ENV TMPDIR=/tmp/jetty
# Fri, 04 Dec 2026 04:10:55 GMT
ENV PATH=/usr/local/jetty/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 04 Dec 2026 04:10:55 GMT
ENV JETTY_TGZ_URL=https://repo1.maven.org/maven2/org/eclipse/jetty/jetty-home/12.1.15/jetty-home-12.1.15.tar.gz
# Fri, 04 Dec 2026 04:10:55 GMT
ENV JETTY_GPG_KEYS=AED5EE6C45D0FE8D5D1B164F27DED4BF6216DB8F 	2A684B57436A81FA8706B53C61C3351A438A3B7D 	5989BAF76217B843D66BE55B2D0E1FB8FE4B68B4 	B59B67FD7904984367F931800818D9D68FB67BAC 	BFBB21C246D7776836287A48A04E0C74ABB35FEA 	8B096546B1A8F02656B15D3B1677D141BCF3584D 	F254B35617DC255D9344BCFA873A8E86B4372146 	716EE302674CDBB2E660E1B44DB5EA09F2E3C800 	CD38A1DADA3413BE96DF547F3D146A4A1C58367E 	75DE085F73C1223260663C245663FB7A8FF7E348
# Fri, 04 Dec 2026 04:10:55 GMT
RUN set -xe ; 	mkdir -p $TMPDIR ; 	yum install -y shadow-utils tar xz gzip which && yum clean all ; 	command -v dnf && dnf swap -y gnupg2-minimal gnupg2-full && dnf clean all ; 	export GNUPGHOME=/jetty-keys ; 	mkdir -p "$GNUPGHOME" ; 	for key in $JETTY_GPG_KEYS; do 		gpg --batch --keyserver "hkps://keyserver.ubuntu.com" --recv-keys "$key"; 	done ; 	mkdir -p "$JETTY_HOME" ; 	cd $JETTY_HOME ; 	curl -SL "$JETTY_TGZ_URL" -o jetty.tar.gz ; 	curl -SL "$JETTY_TGZ_URL.asc" -o jetty.tar.gz.asc ; 	gpg --batch --verify jetty.tar.gz.asc jetty.tar.gz ; 	tar -xvf jetty.tar.gz --strip-components=1 ; 	sed -i '/jetty-logging/d' etc/jetty.conf ; 	mkdir -p "$JETTY_BASE" ; 	cd $JETTY_BASE ; 	case "$JETTY_VERSION" in 		"12."*) START_MODULES="server,http,ext,resources" ;; 		*) START_MODULES="server,http,deploy,ext,resources,jsp,jstl,websocket" ;; 	esac ; 	java -jar "$JETTY_HOME/start.jar" --create-startd 		--add-to-start="$START_MODULES" ; 	groupadd -r jetty && useradd -r -g jetty jetty ; 	chown -R jetty:jetty "$JETTY_HOME" "$JETTY_BASE" "$TMPDIR" ; 	usermod -d $JETTY_BASE jetty ; 	rm -rf /tmp/hsperfdata_root ; 	rm -fr $JETTY_HOME/jetty.tar.gz* ; 	rm -fr /jetty-keys $GNUPGHOME ; 	rm -rf /tmp/hsperfdata_root ; 	java -jar "$JETTY_HOME/start.jar" --list-config ; # buildkit
# Fri, 04 Dec 2026 04:10:55 GMT
WORKDIR /var/lib/jetty
# Fri, 04 Dec 2026 04:10:55 GMT
COPY docker-entrypoint.sh generate-jetty-start.sh / # buildkit
# Fri, 04 Dec 2026 04:10:55 GMT
USER jetty
# Fri, 04 Dec 2026 04:10:55 GMT
EXPOSE map[8080/tcp:{}]
# Fri, 04 Dec 2026 04:10:55 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Fri, 04 Dec 2026 04:10:55 GMT
CMD ["java" "-jar" "/usr/local/jetty/start.jar"]
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b378a50c339ecd6a22d903ca02f3bf37cf184f5ec5dea3e4452fe086ad8e9cfb`  
		Last Modified: Fri, 04 Dec 2026 03:12:06 GMT  
		Size: 189.6 MB (189647916 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4c5180089810729fef0a77cf147c3caa6857f2a3e7a8e34962734f223daa28c`  
		Last Modified: Fri, 04 Dec 2026 04:11:17 GMT  
		Size: 78.6 MB (78560373 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6184c34d35a4f7fb405a8e5fe5d959b0bdee02df769d9a231a37e5e51ed5e251`  
		Last Modified: Fri, 04 Dec 2026 04:10:50 GMT  
		Size: 1.8 KB (1844 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `jetty:12-jdk25-al2023-amazoncorretto` - unknown; unknown

```console
$ docker pull jetty@sha256:ed7059022408a366d08d2ff3e1a1d2d6ce787a63af2be1526b1c81bfda835eef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 MB (8735371 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:97d66f7da30b0a82b82bcd5136a5324a083867f80cafff46a801dab885f1c88d`

```dockerfile
```

-	Layers:
	-	`sha256:4c1b1596e357f93731b989e47736352d334d5455d5b0d0b20d05d8731f369219`  
		Last Modified: Fri, 04 Dec 2026 04:11:15 GMT  
		Size: 8.7 MB (8714692 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2ac80f7bc140fcbdcef310b0d2a9d174dee6e059d4e6e8af1a83c50fd6ccd353`  
		Last Modified: Fri, 04 Dec 2026 04:11:15 GMT  
		Size: 20.7 KB (20679 bytes)  
		MIME: application/vnd.in-toto+json

### `jetty:12-jdk25-al2023-amazoncorretto` - linux; arm64 variant v8

```console
$ docker pull jetty@sha256:77dd95f6f4e79a62b2bc861fbd1a9676d740390af411a97654302f2b8393309c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **319.5 MB (319484198 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:000104834a73b3816981d43eb20380f59ea11469bc97549b660ec93fa044e4b3`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["java","-jar","\/usr\/local\/jetty\/start.jar"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:12 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:12 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:11:35 GMT
ARG version=25.0.5.1.2-1
# Fri, 04 Dec 2026 03:11:35 GMT
ARG resource_version=25.0.5.1.2
# Fri, 04 Dec 2026 03:11:35 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:11:35 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:11:35 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:11:35 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Fri, 04 Dec 2026 04:10:37 GMT
ENV JETTY_VERSION=12.1.15
# Fri, 04 Dec 2026 04:10:37 GMT
ENV JETTY_HOME=/usr/local/jetty
# Fri, 04 Dec 2026 04:10:37 GMT
ENV JETTY_BASE=/var/lib/jetty
# Fri, 04 Dec 2026 04:10:37 GMT
ENV TMPDIR=/tmp/jetty
# Fri, 04 Dec 2026 04:10:37 GMT
ENV PATH=/usr/local/jetty/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 04 Dec 2026 04:10:37 GMT
ENV JETTY_TGZ_URL=https://repo1.maven.org/maven2/org/eclipse/jetty/jetty-home/12.1.15/jetty-home-12.1.15.tar.gz
# Fri, 04 Dec 2026 04:10:37 GMT
ENV JETTY_GPG_KEYS=AED5EE6C45D0FE8D5D1B164F27DED4BF6216DB8F 	2A684B57436A81FA8706B53C61C3351A438A3B7D 	5989BAF76217B843D66BE55B2D0E1FB8FE4B68B4 	B59B67FD7904984367F931800818D9D68FB67BAC 	BFBB21C246D7776836287A48A04E0C74ABB35FEA 	8B096546B1A8F02656B15D3B1677D141BCF3584D 	F254B35617DC255D9344BCFA873A8E86B4372146 	716EE302674CDBB2E660E1B44DB5EA09F2E3C800 	CD38A1DADA3413BE96DF547F3D146A4A1C58367E 	75DE085F73C1223260663C245663FB7A8FF7E348
# Fri, 04 Dec 2026 04:10:37 GMT
RUN set -xe ; 	mkdir -p $TMPDIR ; 	yum install -y shadow-utils tar xz gzip which && yum clean all ; 	command -v dnf && dnf swap -y gnupg2-minimal gnupg2-full && dnf clean all ; 	export GNUPGHOME=/jetty-keys ; 	mkdir -p "$GNUPGHOME" ; 	for key in $JETTY_GPG_KEYS; do 		gpg --batch --keyserver "hkps://keyserver.ubuntu.com" --recv-keys "$key"; 	done ; 	mkdir -p "$JETTY_HOME" ; 	cd $JETTY_HOME ; 	curl -SL "$JETTY_TGZ_URL" -o jetty.tar.gz ; 	curl -SL "$JETTY_TGZ_URL.asc" -o jetty.tar.gz.asc ; 	gpg --batch --verify jetty.tar.gz.asc jetty.tar.gz ; 	tar -xvf jetty.tar.gz --strip-components=1 ; 	sed -i '/jetty-logging/d' etc/jetty.conf ; 	mkdir -p "$JETTY_BASE" ; 	cd $JETTY_BASE ; 	case "$JETTY_VERSION" in 		"12."*) START_MODULES="server,http,ext,resources" ;; 		*) START_MODULES="server,http,deploy,ext,resources,jsp,jstl,websocket" ;; 	esac ; 	java -jar "$JETTY_HOME/start.jar" --create-startd 		--add-to-start="$START_MODULES" ; 	groupadd -r jetty && useradd -r -g jetty jetty ; 	chown -R jetty:jetty "$JETTY_HOME" "$JETTY_BASE" "$TMPDIR" ; 	usermod -d $JETTY_BASE jetty ; 	rm -rf /tmp/hsperfdata_root ; 	rm -fr $JETTY_HOME/jetty.tar.gz* ; 	rm -fr /jetty-keys $GNUPGHOME ; 	rm -rf /tmp/hsperfdata_root ; 	java -jar "$JETTY_HOME/start.jar" --list-config ; # buildkit
# Fri, 04 Dec 2026 04:10:37 GMT
WORKDIR /var/lib/jetty
# Fri, 04 Dec 2026 04:10:37 GMT
COPY docker-entrypoint.sh generate-jetty-start.sh / # buildkit
# Fri, 04 Dec 2026 04:10:37 GMT
USER jetty
# Fri, 04 Dec 2026 04:10:37 GMT
EXPOSE map[8080/tcp:{}]
# Fri, 04 Dec 2026 04:10:37 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Fri, 04 Dec 2026 04:10:37 GMT
CMD ["java" "-jar" "/usr/local/jetty/start.jar"]
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9decd77b08a84c56021003f17d362fe6278c1f39424afdcfa64754a9963c63c`  
		Last Modified: Fri, 04 Dec 2026 03:12:00 GMT  
		Size: 187.5 MB (187535173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51160cd472bfd3c2a7138f36f5947a33c5d1ea3667bff922c7290390c5cd6f3d`  
		Last Modified: Fri, 04 Dec 2026 04:10:59 GMT  
		Size: 78.5 MB (78497779 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c0c688b300746832c5509a0359cef9e31f75baf3c5f1b5a3dece12ca5ab6e2b`  
		Last Modified: Fri, 04 Dec 2026 04:10:57 GMT  
		Size: 1.8 KB (1845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `jetty:12-jdk25-al2023-amazoncorretto` - unknown; unknown

```console
$ docker pull jetty@sha256:00ff360992870adf9c26d16bd602470ee2db1794663dc747beec44a26b590c61
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 MB (8734624 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:39038b6d916540076d8fed7407655f2e74282e3fe464a6b840ebc80980f69b45`

```dockerfile
```

-	Layers:
	-	`sha256:9add2a18cc7c57c35c544fca11b7fe9c4cc7d2940abf3de98c511ff49a59b9b0`  
		Last Modified: Fri, 04 Dec 2026 04:10:57 GMT  
		Size: 8.7 MB (8713745 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bb7e1000a7dedea4dcdea8b482fdc733c12bb67475388554d694d85f2c492acd`  
		Last Modified: Fri, 04 Dec 2026 04:10:57 GMT  
		Size: 20.9 KB (20879 bytes)  
		MIME: application/vnd.in-toto+json
