FROM tomcat:9.0-jdk17-temurin

RUN rm -rf /usr/local/tomcat/webapps/ROOT \
    && mkdir -p /opt/geoserver_data

COPY webapp/ /usr/local/tomcat/webapps/geoserver/

EXPOSE 8080
