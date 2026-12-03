## `mysql:lts-oraclelinux9`

```console
$ docker pull mysql@sha256:c9a3824e69ce61f18b2573ec26639904bd83e772e922439523729983d0d12330
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:lts-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:c0e3e9c7d43368caad50001aceebf50270e991137143485861d0facefc5ade75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (262997419 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd90f30e9e0fd22695635e830f7dfff2b1b4108fa48f1cee0ca5dad43706f0c3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:30 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:10:32 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:10:32 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:11:16 GMT
ENV MYSQL_MAJOR=9.7
# Wed, 02 Dec 2026 20:11:16 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Wed, 02 Dec 2026 20:11:17 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:12:04 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Wed, 02 Dec 2026 20:13:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:13:02 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:13:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:13:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:13:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:13:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e9feb30c70df1c6fbb6e8e9e403c9e950922d30c058e1abac4c2ef883e66fe4`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5512db28f0e1be033518d204268ac0d4f2143aa326353a65bbc4ad6624af3b0`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 783.6 KB (783559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11379d169eb1e9366efa9e57e641dd4af2c4e090f7e04539cd60d51022c7bcaf`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 6.2 MB (6182819 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f13374f75a46e135d235e4b3c4c7b6a86806dcd041a2378bd0ff95bdedea64f2`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 2.6 KB (2605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76d4c3884ff387689c68d964106ac759108bd2f5136b3c1477590c88ea2ebc32`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7204b8c78906ad7380cf6e89e7f2976d0f8facf13a2b236419265b5225418b8f`  
		Last Modified: Wed, 02 Dec 2026 20:13:39 GMT  
		Size: 57.2 MB (57155594 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6c17ae06a201aac25af7cfecd0130435d7b4bf51d83cb44d78a65de8254cf59`  
		Last Modified: Wed, 02 Dec 2026 20:13:37 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bebdaa3a6d1b66be402d6389a1cc21a11fe777b78e754ef3b48d1247e3ac14fc`  
		Last Modified: Wed, 02 Dec 2026 20:13:41 GMT  
		Size: 158.9 MB (158912664 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f7e74a6f40d4d598ad5fb9049c53095ba077a909aa0630fd330dde8494e6495`  
		Last Modified: Wed, 02 Dec 2026 20:13:38 GMT  
		Size: 5.2 KB (5221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:lts-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:7198b6feda7f30aa741b2892eda05da55d8206f14cc441ec18febfb07ec24fa8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817564 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:566374c3fafc399d6eea401aee2ce9d227364492cabb289500f69c702fc44450`

```dockerfile
```

-	Layers:
	-	`sha256:98591a47f40938202dbdf8b1632614e1c8841ee778f247d750a4f2605ec7e711`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 16.8 MB (16782411 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a8bae2fba148e94e4195745b35cc75be4e112ddae9192162dd6a4c2db5e13287`  
		Last Modified: Wed, 02 Dec 2026 20:13:36 GMT  
		Size: 35.2 KB (35153 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:lts-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:7d3b052de405925836ee82ca52208459f4876de69c60cefc980a7dfd218d6450
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259396007 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86a0b4dc8f9a1cec879e2e5347feaf361dc80c610299953e8baeb0d96f8d9aec`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:08:58 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Wed, 02 Dec 2026 20:09:00 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 20:09:00 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:09:45 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_MAJOR=9.7
# Wed, 02 Dec 2026 20:09:46 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Wed, 02 Dec 2026 20:09:46 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Wed, 02 Dec 2026 20:10:36 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Wed, 02 Dec 2026 20:10:37 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Wed, 02 Dec 2026 20:10:37 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Wed, 02 Dec 2026 20:11:38 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Wed, 02 Dec 2026 20:11:38 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:11:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:11:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:11:38 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Wed, 02 Dec 2026 20:11:38 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:357f02951e4b9736fd3a7a194ab0522eb6bc1969c91271ba79cac48cfcd3cbd9`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f023a72a1eb61bfe9b912eae60637989708b5cc1185f272a7446e2a7eefde7f1`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c3b24e9d6d8a1f6cbcedbaf5abf6e5ff435c3e84abaa8c7e8347559e2df69ce`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 5.8 MB (5800984 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8272a9b262775dd1cea020bee1b6dae5d76b87b55fda91eee7bc3d630f5ed23e`  
		Last Modified: Wed, 02 Dec 2026 20:12:01 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38ef17c7e3623dc23be3564d6c27855c6d6da9850b801ff90f79824fbcee2cfe`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce5ac3a3cf4150c2210a0b51e4db314254aa4af1a4bf329b2329d446782e4c92`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 57.2 MB (57171066 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:811823a3729b8b225e76793ad8da8cd3d35e9bb69450b9bbd109be05b525c1b7`  
		Last Modified: Wed, 02 Dec 2026 20:12:14 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c836c359abe6c603a0d303b5f6127760fb62fd9f8b33d38522749ce5b3b04c37`  
		Last Modified: Wed, 02 Dec 2026 20:12:19 GMT  
		Size: 157.2 MB (157184460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba7a93f71ff0d3f50fa4c53f4bb77c1eff84c6ba70de654c4f1707a40dbe4d89`  
		Last Modified: Wed, 02 Dec 2026 20:12:16 GMT  
		Size: 5.2 KB (5223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:lts-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:7bbc83da96b04372d46c50a2c85cd4673ee99e1a54b65622a49fe175ebc01f7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816378 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7cba156a7e964b50da7da7b61eacabe3b44b609c9e0ed8c94d16f3cd2d2f1230`

```dockerfile
```

-	Layers:
	-	`sha256:75f3edb4fdfd7bba14fb584fa7cc50ee71cd31226e0f0f3a0334d5c4c25e13f0`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 16.8 MB (16780883 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8f9d437e99ed4c4ea6b085be9d80ae63d7ad2cdab626e0da4b5355e3f4c53969`  
		Last Modified: Wed, 02 Dec 2026 20:12:15 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json
