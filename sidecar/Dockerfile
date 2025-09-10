# Dockerfile.sidecar
FROM ubuntu:22.04

# Устанавливаем зависимости
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        wget \
        ca-certificates \
        tar \
        gnupg \
        apt-transport-https \
        lsb-release \
        curl \
    && rm -rf /var/lib/apt/lists/*

# Версия Graylog Sidecar (проверьте актуальную на https://github.com/Graylog2/graylog2-server/releases)
ENV SIDECAR_VERSION=1.5.1
ENV SIDECAR_DEB_URL=https://github.com/Graylog2/collector-sidecar/releases/download/${SIDECAR_VERSION}/graylog-sidecar_${SIDECAR_VERSION}-1_amd64.deb

# Установка Sidecar
RUN wget -qO /tmp/graylog-sidecar.deb ${SIDECAR_DEB_URL} && \
    dpkg -i /tmp/graylog-sidecar.deb || (apt-get install -f -y && apt-get install -f -y) && \
    rm /tmp/graylog-sidecar.deb

#Установка fluent-bit
RUN curl https://packages.fluentbit.io/fluentbit.key | gpg --dearmor > /usr/share/keyrings/fluentbit-keyring.gpg
RUN echo "deb [signed-by=/usr/share/keyrings/fluentbit-keyring.gpg] https://packages.fluentbit.io/ubuntu/jammy jammy main" | tee /etc/apt/sources.list.d/fluent-bit.list
RUN apt-get update && apt-get install -y fluent-bit     

# Копируем конфигурации (будут добавлены при сборке)
COPY sidecar.yml /etc/graylog/sidecar/sidecar.yml

# Порт для веб-интерфейса Sidecar (опционально)
EXPOSE 9090

# Запуск Graylog Sidecar
CMD ["/usr/bin/graylog-sidecar", "-c", "/etc/graylog/sidecar/sidecar.yml"]