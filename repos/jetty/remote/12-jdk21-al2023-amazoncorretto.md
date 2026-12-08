## `jetty:12-jdk21-al2023-amazoncorretto`

```console
$ docker pull jetty@sha256:730aa9949c19d7071577e8b408336e78af32b1eacafb7cca8dc933e70e5ee425
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `jetty:12-jdk21-al2023-amazoncorretto` - linux; amd64

```console
$ docker pull jetty@sha256:34ab63a5ea43bfc26b0c783991ba773c8fe5e5ccff4c7ba22608999bce25d560
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **303.9 MB (303892564 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf6c3e29b9b3f507002cf354876dcf32e26b7d2cc7de3a47e8ea0da3d10a37dc`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["java","-jar","\/usr\/local\/jetty\/start.jar"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:38 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:38 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:11:09 GMT
ARG version=21.0.13.1.2-1
# Fri, 04 Dec 2026 03:11:09 GMT
ARG resource_version=21.0.13.1.2
# Fri, 04 Dec 2026 03:11:09 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:11:09 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:11:09 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:11:09 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Tue, 08 Dec 2026 19:24:38 GMT
ENV JETTY_VERSION=12.1.16
# Tue, 08 Dec 2026 19:24:38 GMT
ENV JETTY_HOME=/usr/local/jetty
# Tue, 08 Dec 2026 19:24:38 GMT
ENV JETTY_BASE=/var/lib/jetty
# Tue, 08 Dec 2026 19:24:38 GMT
ENV TMPDIR=/tmp/jetty
# Tue, 08 Dec 2026 19:24:38 GMT
ENV PATH=/usr/local/jetty/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 19:24:38 GMT
ENV JETTY_TGZ_URL=https://repo1.maven.org/maven2/org/eclipse/jetty/jetty-home/12.1.16/jetty-home-12.1.16.tar.gz
# Tue, 08 Dec 2026 19:24:38 GMT
ENV JETTY_GPG_KEYS=AED5EE6C45D0FE8D5D1B164F27DED4BF6216DB8F 	2A684B57436A81FA8706B53C61C3351A438A3B7D 	5989BAF76217B843D66BE55B2D0E1FB8FE4B68B4 	B59B67FD7904984367F931800818D9D68FB67BAC 	BFBB21C246D7776836287A48A04E0C74ABB35FEA 	8B096546B1A8F02656B15D3B1677D141BCF3584D 	F254B35617DC255D9344BCFA873A8E86B4372146 	716EE302674CDBB2E660E1B44DB5EA09F2E3C800 	CD38A1DADA3413BE96DF547F3D146A4A1C58367E 	75DE085F73C1223260663C245663FB7A8FF7E348
# Tue, 08 Dec 2026 19:24:38 GMT
RUN set -xe ; 	mkdir -p $TMPDIR ; 	yum install -y shadow-utils tar xz gzip which && yum clean all ; 	command -v dnf && dnf swap -y gnupg2-minimal gnupg2-full && dnf clean all ; 	export GNUPGHOME=/jetty-keys ; 	mkdir -p "$GNUPGHOME" ; 	for key in $JETTY_GPG_KEYS; do 		gpg --batch --keyserver "hkps://keyserver.ubuntu.com" --recv-keys "$key"; 	done ; 	mkdir -p "$JETTY_HOME" ; 	cd $JETTY_HOME ; 	curl -SL "$JETTY_TGZ_URL" -o jetty.tar.gz ; 	curl -SL "$JETTY_TGZ_URL.asc" -o jetty.tar.gz.asc ; 	gpg --batch --verify jetty.tar.gz.asc jetty.tar.gz ; 	tar -xvf jetty.tar.gz --strip-components=1 ; 	sed -i '/jetty-logging/d' etc/jetty.conf ; 	mkdir -p "$JETTY_BASE" ; 	cd $JETTY_BASE ; 	case "$JETTY_VERSION" in 		"12."*) START_MODULES="server,http,ext,resources" ;; 		*) START_MODULES="server,http,deploy,ext,resources,jsp,jstl,websocket" ;; 	esac ; 	java -jar "$JETTY_HOME/start.jar" --create-startd 		--add-to-start="$START_MODULES" ; 	groupadd -r jetty && useradd -r -g jetty jetty ; 	chown -R jetty:jetty "$JETTY_HOME" "$JETTY_BASE" "$TMPDIR" ; 	usermod -d $JETTY_BASE jetty ; 	rm -rf /tmp/hsperfdata_root ; 	rm -fr $JETTY_HOME/jetty.tar.gz* ; 	rm -fr /jetty-keys $GNUPGHOME ; 	rm -rf /tmp/hsperfdata_root ; 	java -jar "$JETTY_HOME/start.jar" --list-config ; # buildkit
# Tue, 08 Dec 2026 19:24:38 GMT
WORKDIR /var/lib/jetty
# Tue, 08 Dec 2026 19:24:38 GMT
COPY docker-entrypoint.sh generate-jetty-start.sh / # buildkit
# Tue, 08 Dec 2026 19:24:38 GMT
USER jetty
# Tue, 08 Dec 2026 19:24:38 GMT
EXPOSE map[8080/tcp:{}]
# Tue, 08 Dec 2026 19:24:38 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Tue, 08 Dec 2026 19:24:38 GMT
CMD ["java" "-jar" "/usr/local/jetty/start.jar"]
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:254fc51d3d43860ba0fe18a6093ce8652c8c86f1cbce8b5d97ce644ec33451c6`  
		Last Modified: Fri, 04 Dec 2026 03:11:30 GMT  
		Size: 170.7 MB (170740362 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18719a76a3ce02fda8f4911ae741d8daa486769e8574b965946c024c89d9ace0`  
		Last Modified: Tue, 08 Dec 2026 19:24:58 GMT  
		Size: 78.6 MB (78584492 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:def64ad435d860229074accc11e9140018d12a3dd0a2e5b08c10a58390107710`  
		Last Modified: Tue, 08 Dec 2026 19:24:04 GMT  
		Size: 1.8 KB (1844 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `jetty:12-jdk21-al2023-amazoncorretto` - unknown; unknown

```console
$ docker pull jetty@sha256:1be68a652a56ba94e5eb535436cf43b3fb3b6213d81cbc6c06726980bea80d22
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 MB (8713245 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1924a03fd539d6c17dc9e4a1ebe742bca7c247bf23e3e2c2e041e80a0724d088`

```dockerfile
```

-	Layers:
	-	`sha256:170d5a038cf88d058a3825de0ba2b58726be3601a386b2fbe611527b3d9bd91d`  
		Last Modified: Tue, 08 Dec 2026 19:24:57 GMT  
		Size: 8.7 MB (8694544 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a99d4c3a452912e4df92ebbad4bf0574d85f2ec5adc4d6b8ce38a2fbd01afcb8`  
		Last Modified: Tue, 08 Dec 2026 19:24:56 GMT  
		Size: 18.7 KB (18701 bytes)  
		MIME: application/vnd.in-toto+json

### `jetty:12-jdk21-al2023-amazoncorretto` - linux; arm64 variant v8

```console
$ docker pull jetty@sha256:b942f3f732edff2916f636d330a9cacf4620675e7d6c274c15d9012139d07cd6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **301.0 MB (300997695 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:70407dea87beb59e2aa793b3ef181581eb4c5c022ae74a4288045291b6f9b163`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["java","-jar","\/usr\/local\/jetty\/start.jar"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:12 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:12 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:11:15 GMT
ARG version=21.0.13.1.2-1
# Fri, 04 Dec 2026 03:11:15 GMT
ARG resource_version=21.0.13.1.2
# Fri, 04 Dec 2026 03:11:15 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:11:15 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:11:15 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:11:15 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Tue, 08 Dec 2026 19:24:25 GMT
ENV JETTY_VERSION=12.1.16
# Tue, 08 Dec 2026 19:24:25 GMT
ENV JETTY_HOME=/usr/local/jetty
# Tue, 08 Dec 2026 19:24:25 GMT
ENV JETTY_BASE=/var/lib/jetty
# Tue, 08 Dec 2026 19:24:25 GMT
ENV TMPDIR=/tmp/jetty
# Tue, 08 Dec 2026 19:24:25 GMT
ENV PATH=/usr/local/jetty/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 19:24:25 GMT
ENV JETTY_TGZ_URL=https://repo1.maven.org/maven2/org/eclipse/jetty/jetty-home/12.1.16/jetty-home-12.1.16.tar.gz
# Tue, 08 Dec 2026 19:24:25 GMT
ENV JETTY_GPG_KEYS=AED5EE6C45D0FE8D5D1B164F27DED4BF6216DB8F 	2A684B57436A81FA8706B53C61C3351A438A3B7D 	5989BAF76217B843D66BE55B2D0E1FB8FE4B68B4 	B59B67FD7904984367F931800818D9D68FB67BAC 	BFBB21C246D7776836287A48A04E0C74ABB35FEA 	8B096546B1A8F02656B15D3B1677D141BCF3584D 	F254B35617DC255D9344BCFA873A8E86B4372146 	716EE302674CDBB2E660E1B44DB5EA09F2E3C800 	CD38A1DADA3413BE96DF547F3D146A4A1C58367E 	75DE085F73C1223260663C245663FB7A8FF7E348
# Tue, 08 Dec 2026 19:24:25 GMT
RUN set -xe ; 	mkdir -p $TMPDIR ; 	yum install -y shadow-utils tar xz gzip which && yum clean all ; 	command -v dnf && dnf swap -y gnupg2-minimal gnupg2-full && dnf clean all ; 	export GNUPGHOME=/jetty-keys ; 	mkdir -p "$GNUPGHOME" ; 	for key in $JETTY_GPG_KEYS; do 		gpg --batch --keyserver "hkps://keyserver.ubuntu.com" --recv-keys "$key"; 	done ; 	mkdir -p "$JETTY_HOME" ; 	cd $JETTY_HOME ; 	curl -SL "$JETTY_TGZ_URL" -o jetty.tar.gz ; 	curl -SL "$JETTY_TGZ_URL.asc" -o jetty.tar.gz.asc ; 	gpg --batch --verify jetty.tar.gz.asc jetty.tar.gz ; 	tar -xvf jetty.tar.gz --strip-components=1 ; 	sed -i '/jetty-logging/d' etc/jetty.conf ; 	mkdir -p "$JETTY_BASE" ; 	cd $JETTY_BASE ; 	case "$JETTY_VERSION" in 		"12."*) START_MODULES="server,http,ext,resources" ;; 		*) START_MODULES="server,http,deploy,ext,resources,jsp,jstl,websocket" ;; 	esac ; 	java -jar "$JETTY_HOME/start.jar" --create-startd 		--add-to-start="$START_MODULES" ; 	groupadd -r jetty && useradd -r -g jetty jetty ; 	chown -R jetty:jetty "$JETTY_HOME" "$JETTY_BASE" "$TMPDIR" ; 	usermod -d $JETTY_BASE jetty ; 	rm -rf /tmp/hsperfdata_root ; 	rm -fr $JETTY_HOME/jetty.tar.gz* ; 	rm -fr /jetty-keys $GNUPGHOME ; 	rm -rf /tmp/hsperfdata_root ; 	java -jar "$JETTY_HOME/start.jar" --list-config ; # buildkit
# Tue, 08 Dec 2026 19:24:25 GMT
WORKDIR /var/lib/jetty
# Tue, 08 Dec 2026 19:24:25 GMT
COPY docker-entrypoint.sh generate-jetty-start.sh / # buildkit
# Tue, 08 Dec 2026 19:24:25 GMT
USER jetty
# Tue, 08 Dec 2026 19:24:25 GMT
EXPOSE map[8080/tcp:{}]
# Tue, 08 Dec 2026 19:24:25 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Tue, 08 Dec 2026 19:24:25 GMT
CMD ["java" "-jar" "/usr/local/jetty/start.jar"]
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:804fe1afe7dc591db4c9944817b35386a299c7f38cf7d7f9b4d4222de5a8d84b`  
		Last Modified: Fri, 04 Dec 2026 03:11:38 GMT  
		Size: 169.0 MB (169031789 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78bae2b0e3523c885d3a8e3efbc086c642536c766d8f699512158a142a919cce`  
		Last Modified: Tue, 08 Dec 2026 19:24:46 GMT  
		Size: 78.5 MB (78514660 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5260eacc388917818ff3b631ca7d195e0a2f385141cef98d2ccc994e5ce1b19c`  
		Last Modified: Tue, 08 Dec 2026 19:23:33 GMT  
		Size: 1.8 KB (1845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `jetty:12-jdk21-al2023-amazoncorretto` - unknown; unknown

```console
$ docker pull jetty@sha256:a045ddbf4a148ad409348c3deb932b734feddf1ec02df2af9ae92b87e5920a26
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 MB (8712343 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3922e805ca209d7a04622db658c133689c4f71ebfcf62696167065eb99047c18`

```dockerfile
```

-	Layers:
	-	`sha256:8d8a90375ff33075f1ee3b3547b8c8399d6e8bf78fcb530990ac73aa8b67655a`  
		Last Modified: Tue, 08 Dec 2026 19:24:45 GMT  
		Size: 8.7 MB (8693514 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:66f22b9e2f3705278a6827bfba34e158e55c6e02d355ff95890882281da3f057`  
		Last Modified: Tue, 08 Dec 2026 19:24:44 GMT  
		Size: 18.8 KB (18829 bytes)  
		MIME: application/vnd.in-toto+json
