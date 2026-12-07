FROM amazonlinux@sha256:3d8551cc614021b91b8079a8924cc32b8e95c556da686740db2ac38dec438987

RUN yum install -y \
  zip \
  python3 \
  python-devel \
  python3-devel \
  openldap-devel \
  gcc \
  && yum clean all

WORKDIR /var/task
