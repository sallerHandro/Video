FROM debian:bookworm-slim

RUN apt-get update && apt-get install -y proftpd-basic proftpd-mod-crypto openssl && rm -rf /var/lib/apt/lists/*

RUN useradd -m -d /home/ftpuser -s /bin/false ftpuser && echo "ftpuser:ftppass" | chpasswd

RUN mkdir -p /var/run/proftpd /var/log/proftpd /etc/proftpd/ssl

RUN echo "LoadModule mod_tls.c" >> /etc/proftpd/modules.conf

COPY proftpd.conf /etc/proftpd/proftpd.conf

CMD ["proftpd", "-n", "-c", "/etc/proftpd/proftpd.conf"]