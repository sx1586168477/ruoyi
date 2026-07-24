FROM crpi-wl4a34mb2jmdfya1.cn-hangzhou.personal.cr.aliyuncs.com/chenyang-hellochina/openjdk:17-v2-centos7

ADD ./target/ruoyi-gateway.jar /data/

WORKDIR /data

EXPOSE 8080

CMD ["java", "-jar", "/data/ruoyi-gateway.jar"]