FROM crpi-wl4a34mb2jmdfya1.cn-hangzhou.personal.cr.aliyuncs.com/chenyang-hellochina/openjdk:17.0.2-jdk-slim-bullseye

ADD ./target/ruoyi-auth.jar /data/

WORKDIR /data

EXPOSE 9200

CMD ["java", "-jar", "/data/ruoyi-auth.jar"]